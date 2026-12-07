---
name: component-abstractions
description: "Design guidelines for Pulumi component providers and reusable component abstractions. Use when designing or reviewing component inputs, outputs, defaults, integrations, resource ownership, unknown values, sensitive inputs, or lifecycle behavior. Do not use for bridged provider schema mapping or upstream Terraform provider maintenance."
---

# Component Abstractions Design Guidelines

## 1. Abstractions represent user intent, not API intent

A good abstraction is able to capture the user's intent and do the work of mapping that to the underlying API. We have not done our job when we require the *user* to have to do this mapping themselves.

For example, the ECS TaskDefinition resource represents the mental model of the API and is low level. Each task definition containers 1+ ContainerDefinitions and one of the properties of a container definition is the `credentialSpec`. The `credentialSpec` allows the user to setup authentication to Active Directory. Authenticating to Active Directory is the users intent, and the user can either store their credentials in an S3 Bucket or an SSM Parameter and authenticate as an instance joined to the domain or not.

The low level resource API for this looks something like this:

```ts
interface CredentialSpec {
  location: pulumi.Input<string>;
}
```

The API accepts a `location` which is a string that matches a specific format. This requires the user to translate their intent to the low level API format.

**Intent:** I want to authenticate as a domain joined instance with credentials stored in SSM

**Translation:** - `location: credentialspec:arn:aws:ssm:us-west-2:123456789012:parameter/gmsa` - Add policy to execution role (not task role) so the task can access the parameter.

A good abstraction would look something like this:

```ts
interface S3BucketCredentialSpec {
  bucketArn: pulumi.Input<string>;
  key: pulumi.Input<string>;
}

enum CredentialSpecAuthenticationMode {
  DOMAIN_JOINED = 'DomainJoined',
  DOMAINLESS = 'Domainless',
}

interface CredentialSpec {
  authenticationMode: CredentialSpecAuthenticationMode;
  s3Bucket?: S3BucketCredentialSpec;
  ssmParameterArn?: pulumi.Input<string>;
}
```

The user selects a source and an authentication mode:

```ts
const bucketSpec: CredentialSpec = {
  authenticationMode: CredentialSpecAuthenticationMode.DOMAIN_JOINED,
  s3Bucket: {
    bucketArn: bucket.arn,
    key: 'credentials/gmsa.json',
  },
};

const parameterSpec: CredentialSpec = {
  authenticationMode: CredentialSpecAuthenticationMode.DOMAINLESS,
  ssmParameterArn: ssmParameter.arn,
};
```

The implementation owns the ECS encoding:

```ts
function renderCredentialSpec(spec: CredentialSpec): pulumi.Output<string> {
  if (spec.s3Bucket && spec.ssmParameterArn) {
    throw new Error('Only one credential specification source can be set');
  }

  if (!spec.s3Bucket && !spec.ssmParameterArn) {
    throw new Error('A credential specification source is required');
  }

  const prefix =
    spec.authenticationMode === CredentialSpecAuthenticationMode.DOMAIN_JOINED
      ? 'credentialspec'
      : 'credentialspecdomainless';

  if (spec.s3Bucket) {
    return pulumi.interpolate`${prefix}:${spec.s3Bucket.bucketArn}/${spec.s3Bucket.key}`;
  }

  return pulumi.interpolate`${prefix}:${spec.ssmParameterArn!}`;
}
```

### Sometimes User intent = API intent

There are some cases where the API intent is very straightforward and we don't need to change it. For example the ECS Service resource has an input property `desiredCount` that specifies the number of tasks to run as part of the service. There is not much we can do to improve on the property and it is an important input to allow the user to specify.

### Choose good input property names

You should prefer to use the terminology used by the official cloud documentation instead of creating new terminology specific to the component. This allows users to more easily map the mental model of the component to the underlying cloud service, documentation, and examples. For example, don't rename `lambdaLayers` to `lambdaDependencies` because that will make it harder for users to map that concept to AWS.

One specific way naming can be used to make configuration clearer for users is to indicate units of measurement in property names. Use “milli”, “sec”, “min”, “hr”, “Bytes”, “KiB”, “MiB”, “GiB” (KiB=1024 bytes, while KB=1000 bytes).

For example if you have a property named `timeout` the user doesn't immediately know what unit of measurement to provide. Depending on the service this could be seconds, minutes, milliseconds, etc. Instead you should provide `timeoutSeconds` for example.

## 2. Accept explicit resource identifiers instead of resource references

It is very tempting to accept resources as inputs to a component. On the surface it makes the API seem more user friendly.

```ts
import * as aws from '@pulumi/aws';
import * as mylib from '@mycompany/mylib';

const bucket = new aws.s3.Bucket('bucket');
new mylib.MyComponent('my-component', {
  bucket, // just pass in the bucket itself
});
```

**Pros**

- It prevents confusion around which specific property needs to be passed (do I need the bucket name, id, arn, etc?)
- The component can access many properties of the resource without requiring the user to specify each one individually.

**Cons**

- It locks the compatibility to that specific library. e.g. what if someone is using `aws-native.s3.Bucket` or `aws.s3.BucketV2`?
- It causes version compatibility issues (see [https://github.com/pulumi/pulumi/issues/3090](https://github.com/pulumi/pulumi/issues/3090))

Instead, components should accept the specific identifier that the component needs (preferably an output value). We can also address both of the "pros" of using resource references by:

- Using specific input names that tell the user which property to user. e.g. instead of `bucket` or `role` use `bucketArn` or `roleArn` so the user knows which property to provide.
- Use a data source function for when you only need to lookup something that the function returns.
- Use `.get()` methods if you need an actual reference to that resource or if the data source function doesn’t have the information.

**Bad: the input requires one resource implementation**

```ts
interface S3EnvironmentFile {
  bucket: aws.s3.Bucket;
  key: pulumi.Input<string>;
}
```

**Good: the input identifies the required property**

```ts
interface S3EnvironmentFile {
  bucketArn: pulumi.Input<string>;
  key: pulumi.Input<string>;
}

const environmentFile: S3EnvironmentFile = {
  bucketArn: bucket.arn,
  key: 'config/app.env',
};
```

### Prefer identifiers that remain unknown until creation

If you are going to use that identifier to perform a lookup of the resource (i.e. `Bucket.get()`) then you should make sure the identifier is an `output` such as the ARN or ID that remains unknown until the resource is created.

For example, a resource might need the `name` of a `aws.cloudwatch.LogGroup` resource, but we want to first perform a lookup on that resource to obtain other information (such as the `region`). If we accept the `logGroupName` as an input:

```ts
interface LogDriverOptions {
  logGroupName: pulumi.Input<string>;
}

const options: LogDriverOptions = {
  logGroupName: logGroup.name,
};
```

The `name` property is a Pulumi Output, but its value can already be known during preview. Pulumi can determine an auto-generated name before AWS creates the resource. A `.get()` call using that name can therefore try to read a log group that does not exist yet.

Instead we should accept the `logGroupArn` since that isn't know until the resource is created.

```ts
interface LogDriverOptions {
  logGroupArn: pulumi.Input<string>;
}

const options: LogDriverOptions = {
  logGroupArn: logGroup.arn,
};

const logGroupName = logGroupNameFromArn(options.logGroupArn);
// This will wait for the LogGroup to be created
const logGroup = aws.cloudwatch.LogGroup.get('loggroup', logGroupName);
```

The implementation can derive the name required by `.get()` from the ARN. When the ARN is unknown during preview, the derived name must remain unknown too. Pulumi can then defer the AWS read until the identifier is known.

### Read additional properties only when needed

If the component needs properties that are not in the identifier, use the resource's `.get()` method internally:

```ts
const secret = aws.secretsmanager.Secret.get(`${name}-secret`, args.secretArn, undefined, {
  parent: this,
});

const keyId = secret.kmsKeyId;
```

The implementation owns the lookup and can access the additional properties without requiring a resource object as input.

## 3. Use enums for a fixed set of choices

You should use enums instead of open-ended strings (or numbers) when the input property only accepts specific values. Users should not have to look up and validate for themselves the specific spelling and casing.

**Bad: the user must know the accepted strings**

```ts
interface CredentialSpec {
  authenticationMode: string;
}
```

**Good: the input exposes named choices**

```ts
export enum CredentialSpecAuthenticationMode {
  DOMAIN_JOINED = 'DomainJoined',
  DOMAINLESS = 'Domainless',
}

interface CredentialSpec {
  authenticationMode: CredentialSpecAuthenticationMode;
}

const mode = CredentialSpecAuthenticationMode.DOMAINLESS;
```

## 4. Use nested objects instead of unions

Union types would be very convenient for cases where you can specify one of several configuration options. A good example of this is the `deploymentConfiguration` property on the `aws.ecs.Service` resource.

```ts
interface ServiceDeploymentConfiguration {
  /**
   * Number of minutes to wait after a new deployment is fully provisioned before terminating the old deployment. Valid range: 0-1440 minutes. Used with `BLUE_GREEN`, `LINEAR`, and `CANARY` strategies.
   */
  bakeTimeInMinutes?: pulumi.Input<string | undefined>;
  /**
   * Configuration block for canary deployment strategy. Required when `strategy` is set to `CANARY`. See below.
   */
  canaryConfiguration?: pulumi.Input<
    inputs.ecs.ServiceDeploymentConfigurationCanaryConfiguration | undefined
  >;
  /**
   * Configuration block for lifecycle hooks that are invoked during deployments. See below.
   */
  lifecycleHooks?: pulumi.Input<
    pulumi.Input<inputs.ecs.ServiceDeploymentConfigurationLifecycleHook>[] | undefined
  >;
  /**
   * Configuration block for linear deployment strategy. Required when `strategy` is set to `LINEAR`. See below.
   */
  linearConfiguration?: pulumi.Input<
    inputs.ecs.ServiceDeploymentConfigurationLinearConfiguration | undefined
  >;
  /**
   * Type of deployment strategy. Valid values: `ROLLING`, `BLUE_GREEN`, `LINEAR`, `CANARY`. Default: `ROLLING`.
   */
  strategy?: pulumi.Input<string | undefined>;
}
```

This configuration revolves around the `strategy`. You can select one of `ROLLING`, `BLUE_GREEN`, `LINEAR`, or `CANARY` and based on your choice you have some configuration options. Ideally you would want to do something like:

```ts
interface ServiceArgs {
  deploymentStrategy: LinearStrategy | RollingStrategy | BlueGreenStrategy | CanaryStrategy;
}
```

But Pulumi does not have good support for union types, and source-based components do not support them at all. The best approach here then is to turn this into an object with specific sub properties for each option. At runtime we can validate that the user only provides one.

```ts
interface ServiceArgs {
  deploymentStrategy: {
    linear?: LinearStrategy;
    rolling?: RollingStrategy;
    blueGreen?: BlueGreenStrategy;
    canary?: CanaryStrategy;
  };
}
```

We've also combined the `strategy` with the configuration. Rather than having to specify the strategy *and* the configuration for that strategy separately, you just specify the configuration which implicitly selects the strategy.

## 5. Organize properties based on when you would use them (duplication is ok)

Using the above `ServiceDeploymentConfiguration` as an example, the property `bakeTimeMinutes` is only available for 3/4 strategies so instead of having that be a separate config side-by-side with the strategy configurations we can put it inside the strategy configs.

```ts
/**
 * Settings shared by blue/green, canary, and linear deployments.
 */
export interface ProgressiveDeploymentSettings {
  /**
   * Number of minutes to keep the previous service revision running after all production traffic
   * has shifted to the new revision. This is separate from the canary observation period or the
   * waits between linear traffic increments.
   *
   * Valid range: 0-1440 minutes.
   */
  readonly bakeTimeMinutes: number;
}

export interface LinearStrategy extends ProgressiveDeploymentSettings {...}
export interface BlueGreenStrategy extends ProgressiveDeploymentSettings {...}
```

## 6. Use defaults where possible

An input property should only be *required* if there is no sensible default value that could be calculated. Sensible defaults have a huge impact on the developer experience because they offer a quick an easy way to get started with minimal cognitive load while at the same time they don't prevent the user from customizing the behavior.

A good way to determine what is the right default is to refer to the AWS Console resource creation experience.

> **Note**: The above takes a very strong stance on *always* using defaults where needed. I think that is generally more useful than trying to provide a nuanced approach, but there will obviously always be edge cases where a default is not the best approach. e.g. an ECS service requires a VPC instead of creating one. In that case it is better for the user to maintain the VPC separately.

### Resource Defaults

One of the best way to set defaults is for properties that refer to other resources. A lot of resources require you to configure a separate resource and then pass that resource identifier in as an input property. A good example of this is IAM Roles. *A lot* of resources require you to create an IAM Role and then pass the name or ARN of the role in as an input. That role will have specific requirements for how it is configured and sometimes will have specific permissions based on the other configuration properties of the resource.

- *Always* allow the user to specify their own role
- *Always* create a role by default

```ts
// A default that _we_ set
export interface MyComponentArgs {
  /**
   * The ARN of the role to use
   *
   * Default - A role will be created for you
   */
  roleArn?: pulumi.Input<string>;
}
```

For example, if we have a component that creates a Lambda Function, that Function requires an IAM Role to be attached. The IAM role is what allows the Lambda Function to access other things within AWS. If this role is not created for me then I have to do the extra work of creating the role and knowing what the configuration of the role should be.

```ts
const role = new aws.iam.Role('role', {
  assumeRolePolicy: JSON.stringify({
    Version: '2012-10-17',
    Statement: [
      {
        Action: 'sts:AssumeRole',
        Effect: 'Allow',
        Principal: {
          Service: 'lambda.amazonaws.com',
        },
      },
    ],
  }),
});

new MyLambdaComponent('lambda', {
  roleArn: role.arn,
});
```

That role will have the exact same configuration for every Lambda Function so why not create that for the user so they don't have to look up how to do that.

### Keep defaults consistent

In general if the resource has a default value that matches the default that the component would set then you should leave that field unset and allow the resource (or the cloud service) control that default value. For example:

```ts
interface SomeResourceArgs {
  /**
   * Default is 5
   */
  valueWithDefault?: number
}
// DO
new SomeResource('resource', {
  valueWithDefault: undefined,
});

// DON'T
new SomeResource('resource', {
  valueWithDefault: 5,
});
```

Sometimes though a default value can depend on other things. For example the `aws.lb.TargetGroup` resource has a property `healthCheck` with nested arguments.

```ts
interface HealthCheckArgs {
  healthyThreshold?: number;
  unhealthyThreshold?: number;
  path?: string;
}

// When the entire block is omitted, the AWS defaults are used
// healthyThreshold: 5 / unhealthyThreshold: 2
healthCheck: undefined

// When you provide the block, the provider sets the defaults
// healthyThreshold: 3 / unhealthyThreshold: 3
healthCheck: { path: '/health' }
```

In these types of cases it is better to set a default ourselves consistently instead of allowing it to arbitrarily change based on other configuration choices. In this example we can provide the healthCheck block even when empty so that the provider applies it’s defaults consistently.

### Documenting default values

The input properties with defaults should always have documentation explaining the default values. *Every* optional property has a default value, even if it is a default that is set by the cloud and not the component. We should still document the default that *will be* set.

```ts
// A default that _we_ set
export interface MyComponentArgs {
  /**
   * The ARN of the role to use
   *
   * Default - A role will be created for you
   */
  roleArn?: pulumi.Input<string>;
}

// A default that the _cloud_ sets
export interface MyComponentArgs {
  /**
   * Initial percent of traffic to send
   *
   * Default - AWS default of 10 minutes
   */
  canaryPercent?: number;
}
```

### Consider the consequences of security related defaults

Some defaults can have much greater consequences than other. For example, a user might be surprised that `desiredCount` defaults to 1 instead of 2, but that is a different level of surprise from finding out that the component exposed their application to the public internet.

Even if most users want public access, that does not automatically make it a good default value. Consider what happens when the default does not match the use's intent. Defaults that grant access, expose data, or broaden permissions should require more deliberate consideration than ordinary configuration defaults.

For example, we can make opening a load balancer listener to the internet an explicit user choice.

```ts
listener: {
  open: true,
}
```

This still accomplishes the goal of a nice abstraction. A simple binary property hides the complexity of the configuration required to make that happen, while still making that security decision visible to the user. The property should also document exactly what access it enables.

## 7. Define component inputs independently of resource inputs

Individual fields may preserve the underlying API's name and meaning when they already express user intent. The component still owns which fields it exposes, their relationships, documentation and defaults.

This relates to [#1](#1-abstractions-represent-user-intent-not-api-intent). We should *never* expose the low level resource API in the component inputs.

**Bad**

```ts
import * as aws from '@pulumi/aws';

// This is from @pulumi/aws. Including it here to show it in the example
interface ServiceCapacityProviderStrategy {
  /**
   * Number of tasks, at a minimum, to run on the specified capacity provider.
   * Only one capacity provider in a capacity provider strategy can have a base defined.
   */
  base?: pulumi.Input<number | undefined>;
  /**
   * Short name of the capacity provider.
   */
  capacityProvider: pulumi.Input<string>;
  /**
   * Relative percentage of the total number of launched tasks that should use the specified capacity provider.
   */
  weight?: pulumi.Input<number | undefined>;
}

export interface FargateServiceComponentArgs {
  // BAD - Do not expose the `aws` types directly here
  capacityProviderStrategies?: aws.types.inputs.ecs.ServiceCapacityProviderStrategy[];
}
```

**Good**

```ts
export enum FargateCapacityProvider {
  FARGATE = 'FARGATE',
  FARGATE_SPOT = 'FARGATE_SPOT',
}

export interface FargateCapacityProviderStrategy {
  /**
   * The name of the capacity provider.
   */
  capacityProvider: FargateCapacityProvider;

  /**
   * The base value designates how many tasks, at a minimum, to run on the specified capacity
   * provider. Only one capacity provider in a capacity provider strategy can have a base defined.
   * If no value is specified, the default value of 0 is used.
   *
   * Default - AWS value of 0
   */
  base?: pulumi.Input<number>;

  /**
   * The weight value designates the relative percentage of the total number of tasks launched that
   * should use the specified capacity provider. The weight value is taken into consideration after
   * the base value, if defined, is satisfied.
   *
   * Default - 1
   */
  weight?: pulumi.Input<number>;
}

export interface FargateServiceComponentArgs {
  // Good - use our own types
  capacityProviderStrategies?: FargateCapacityProviderStrategy[];
}
```

Using our own types accomplishes a couple of things:

1. It forces us to think about the experience. The `aws.ecs.Service` resource has to support *all* types of services, Fargate and EC2. If our component is specifically for Fargate services we can be more restrictive. For example, Fargate only supports the `FARGATE` and `FARGATE_SPOT` capacity providers so we can use an enum.
2. We can change the documentation and the defaults. We can provide better documentation for our component and we can document the defaults, which we might change. For example, the `weight` is defaulted to 0 by `@pulumi/aws`, but the AWS Console defaults it to 1 so our component does as well (see [#6](#6-use-defaults-where-possible))

### Escape hatches

One of the tensions here is designing a good user facing API, while still allowing the user access to the entire API. This can come up in a couple of ways:

- **New feature**: The underlying resource adds some new functionality. To officially support this in the component somebody needs to design the interface and release it. There is some lag between those two points and we don’t want to prevent early adopters from accessing the new features.
- **New Components**: When developing new components you might not want to implement the *entire* API in the first release. Some features might not have very high usage so you de-prioritize the work, but you don’t want to block any users that *do* need those features.

To account for this we can use `transforms` which allow users an "escape hatch" to access the lower level API. We keep the Component interface clean and only include an intentional user oriented API. Users can access any missing low level feature through transforms. For example:

```ts
new awsxNext.FargateService('service', {...}, {
  transforms: [(args: pulumi.ResourceTransformArgs): pulumi.ResourceTransformResult => {
    if (args.type === 'aws:ecs/service:Service' && args.name === 'service') {
      return {
        opts: args.opts,
        props: {
          ...args.props,
          deploymentConfiguration: {... // escape hatch},
        },
      };
    }
  })],
});
```

## 8. Error messages

A good component will do a lot of validation for the user to make sure their configurations make sense.

- Defaults ([#6](#6-use-defaults-where-possible)) frequently depend on what other values the user selects
- Some inputs require you to also configure other inputs or require specific values from other inputs
- Some inputs only accept specific values or ranges

In these cases the component should contain it's own validation and return useful, descriptive error messages to the user using the `pulumi.InpuPropertiesError` class.

```ts
export interface CredentialSpec {
  /**
   * An S3 object that contains the credential specification file. Provide either s3Bucket or ssmParameterArn
   */
  readonly s3Bucket?: S3BucketCredentialSpec;

  /**
   * The ARN of an SSM parameter that contains the credential specification file. Provide either ssmParameterArn or s3Bucket
   */
  readonly ssmParameterArn?: pulumi.Input<string>;
}

// inside the component...

if (spec.s3Bucket && spec.ssmParameterArn) {
  throw new pulumi.InputPropertyError({
    propertyPath: 'credentialSpec',
    reason: 'Only one of s3Bucket or ssmParameter can be defined, got both',
  });
}
```

Some general guidelines:

- Describe what went wrong in a way that makes sense to the user (e.g. don't include internal component logic that the user is not aware of)
- The incorrect value provided (if applicable). This is especially useful if it is a derived value
- An example of correct values that could be provided
- The message should explain the most likely cause and the change the user can make to rectify the situation.

## 9. Integrations between components

It is very common for components to need to configure multiple resources. Sometimes this is straightforward like the example in [resource defaults](#resource-defaults), while other times it can be more complicated and require more upfront design.

A good example of this is designing an AWS ECS Service component that connects to an Application Load Balancer. In that case we have an ECS Service component that needs some configuration to connect it to a separate ALB resource. The ALB will not be something that we configure as part of the ECS Service component so it brings up the question of where should the configuration live that connects the two?

In this case it would involve:

- A target group attached to the Load Balancer that forwards traffic to a selected container and port
- A listener or listener rule attached to the Load Balancer that forwards traffic to the target group
- Configuration on the ECS Service that registers its tasks with that target group
- Security group rules that allow application and health check traffic

The user's intent is to expose their service through the load balancer. The component should do the work of translating that intent into the configuration needed by each resource.

### Configuration must be available when the resource is created

One of the first things that should influence our design is *where* the configuration lives. In the specific example of the ECS Service + Load Balancer we have:

1. Several separate individual resources that could live anywhere (target group, listener, etc)
2. Configuration that *must* live with the ECS Service because it is resource inputs

Because part of the configuration *must* live with the ECS Service then the ECS Service component must receive the attachment configuration. Owning the supporting routing resources lets it derive that configuration from the user's intent.

```ts
new awsxNext.FargateServiceV2('service', {
  ...,

  loadBalancer: {
    app: {
      application: {
        containerName: 'app',
        containerPort: 3000,
        targetHealthCheck: {
          path: '/health',
        },
        listener: {
          loadBalancerArn: alb.loadBalancer.arn,
        },
      },
    },
  },
});
```

#### Avoid separate connector component when it leaves the integration incomplete

It might be tempting to create a component that represents the *connection* between the two components. For example, we could create an `AlbServiceRoute` component that owns creating the target groups and listener routing.

- Keeps the configuration separate from both the load balancer and service
- Can be re-used with other components or low level resources

```ts
const route = new AlbServiceRoute('route', {
  loadBalancerArn: alb.loadBalancer.arn,
  containerPort: 3000,
  trafficShifting: true,
});

interface LoadBalancerRoute {
  targetGroupArn: pulumi.Input<string>;
  alternateTargetGroupArn?: pulumi.Input<string>;
  productionListenerRuleArn?: pulumi.Input<string>;
  testListenerRuleArn?: pulumi.Input<string>;
  trafficShiftRoleArn?: pulumi.Input<string>;
  containerName: pulumi.Input<string>;
  containerPort: pulumi.Input<number>;
}

new FargateServiceV2('service', {
  // ...
  loadBalancerRoute: route,
  deploymentStrategy: {
    blueGreen: {
      bakeTimeMinutes: 10,
    },
  },
});
```

The problem is that creating the routing resources does not complete the integration. The ECS Service still needs the target group, container, and deployment configuration when it is created. This means the `loadBalancerRoute` has to expose a contract containing the wiring that the service will consume. We are able to create a nice API for the `AlbServiceRoute` component, but that is completely negated by the terrible API we have to expose in the `FargateServiceV2` component.

1. **The public contract exposes implementation details:** Users that looks at the public API now see things like alternate target groups, listener rules, roles, etc when they don't really have to worry about those.
2. **One decision is configured in multiple places:** The `AlbServiceRoute` does the actual work of creating all the necessary resources and configuration, but the service still has to separately configure the blue/green, canary, or linear deployment and both sides have to agree.
3. **Neither component owns the complete behavior:** The `AlbServiceRoute` creates the resources, but the service still has to register its tasks and configure the deployment.

In this case the FargateService component is a better place to own the integration. If the Service resource worked differently and required the user to use a separate resource (e.g. `ServiceLoadBalancer`) then the separate configuration resource might be a better fit.

#### CDK Comparison

Coming from CDK, it is tempting to model this integration using methods that connect components after they have been created:

```ts
listener.addTargets('app', {
  port: 3000,
  targets: [
    service.loadBalancerTarget({
      containerName: 'app',
      containerPort: 3000,
    }),
  ],
});
```

CDK can use methods and deferred synthesis to incorporate this configuration into the final resource definitions. Pulumi works differently though. A Pulumi component registers its resources during construction and nothing can then modify those resource inputs afterwards. If an integration requires configuration on a resource, that configuration needs to be available as inputs to the component that creates it.

For ECS, the `loadBalancers` configuration is part of the ECS Service resource. This means the FargateService component needs these as inputs.

### Configure shared decisions once

Sometimes the way that you configure resources in the component depends on other decisions. For example, if I integrate my ECS Service with a load balancer then it will create target groups and listeners. If I want to setup blue/green, canary, or linear deployments then that also impact the load balancer setup since it requires additional target groups and listener rules.

A good component abstraction will make this happen automatically as part of the deployment strategy:

```ts
new awsxNext.FargateServiceV2('service', {
  ...,

  deploymentStrategy: {
    linear: {
      bakeTimeMinutes: 2,
      stepPercent: 50,
    },
  },
  loadBalancer: {
    app: {
      application: {
        containerName: 'app',
        containerPort: 3000,
        targetHealthCheck: {
          path: '/health',
        },
        listener: {
          loadBalancerArn: alb.loadBalancer.arn,
        },
      },
    },
  },
});
```

The component can then derive the supporting resources and permissions necessary. We should *not* do something like require a `loadBalancer: { trafficShifting: true }` configuration because that would mean we are indicating in *two* places that we want configure the load balancer with multiple target groups. Even though the resources being configured *relate* to the load balancer the configuration that has the *impact* is the `deploymentStrategy`.

### Keep independent architectural decisions separate

It can be hard to strike the balance between having the Component do *enough* so that the configuration is easy for the user and *too much* to where the component is too rigid and not customizable. In the ECS Service example above, the target groups, listener rules, and IAM permissions all support the same *user intent *of connecting the service to the load balancer. One way to think about this is whether we are implementing that *intent* or making additional architectural decisions for the user.

```ts
 new FargateService('service', {
     clusterArn: cluster.arn,
     taskDefinitionArn: taskDefinition.arn,
     loadBalancer: {
       app: {
         application: {
           containerName: 'app',
           containerPort: 3000,
           listener: {
             loadBalancerArn: alb.arn,
           },
         },
       },
     },
   });
```

In this case the component does not have any ownership over the cluster, task definition, or load balancer. It only owns the configuration needed to *connect* them. It would be a different decision for the component to also create a VPC, choose subnets, create an internet-facing load balancer, etc. Those decisions would make it much easier to deploy an application, but it would also make *a lot* of assumptions for how the user wants to operate their infrastructure.

For example, one team might use a dedicated public load balancer for each service, while another team shares an internal load balancer across several services. If our component chooses one of those architectures then we will eventually need configuration to support the other (along with every other variation users might ask for). These combinations are often better left to team-owned components:

```ts
 // A component owned by an application or platform team.
 // It applies that team's networking, DNS, and certificate choices.
 new CompanyWebService('service', {
   image: image.ref,
   hostname: 'app.example.com',
 });
```

> Note: I think there is still a place for these types of higher level components in a shared library, but it needs to be intentionally restrictive. Pick a use case and support that and allow users to “eject” out of it to the lower level components or resources if they outgrow it (e.g. using the component migration functionality).

## 10. Make ownership and modifications explicit

A component can create resources itself or accept identifiers for resources that the user manages separately. In both cases, the user should be able to understand which configuration the component manages and what changes it will make.

Accepting a resource identifier does not necessarily mean that the component should modify that resource. For example, passing an existing listener ARN to a Fargate Service component allows it to create a forwarding rule on that listener, but probably shouldn't also change the listener's certificates or default action.

### Document what the component manages

For each resource that a component creates or references we should document:

- What configuration the component creates or modifies
- What configuration the user remains responsible for
- What happens when the input is changed or removed

This is especially important for security groups, IAM roles and policies. For example, a task definition component might accept an execution role ARN and attach policies based on the configured containers:

```ts
export interface TaskDefinitionArgs {
  /**
   * The ARN of the execution role used by the task.
   *
   * The component attaches policies granting access required by the configured
   * containers, including image pulls, logging, and secret retrieval.
   *
   * Default - An execution role is created for you.
   */
  executionRoleArn?: pulumi.Input<string>;
}
```

A deployment hook might instead accept a role that the user configures completely:

```ts
export interface LambdaHookSettings {
  /**
   * The ARN of the role ECS assumes to invoke the function.
   *
   * The role must trust ecs.amazonaws.com and allow lambda:InvokeFunction on
   * functionArn. The component does not modify this role.
   *
   * Default - An invocation role and the required policy are created for you.
   */
  invocationRoleArn?: pulumi.Input<string>;
}
```

Both approaches can make sense. The important thing is that the behavior is explicit where the user supplies the resource.

### Be careful with resources that allow inline configuration *and* separate configuration resources

Certain resources like IAM roles and EC2 Security Groups allow you to either configure parts of the resource inline *or* configure them with separate resources.

```ts
// inline
const sg = new aws.ec2.SecurityGroup('group', {
  ingress: [{
    fromPort: 80,
    toPort: 80,
  }],
});

// separate
new aws.vpc.SecurityGroupIngressRule('rule', {
  securityGroupId: sg.id,
  fromPort: 80,
  toPort: 80,
});
```

In these cases you should prefer using the separate configuration resource over the inline configuration. Using the separate configuration resource allows the user to also add their own configuration. If your component *requires* inline configuration it is hard to prevent users from attempting to add their own configuration which leads to a case where both resources attempt to own the configuration.

### Support existing resources where it makes sense

You can allow users to supply existing resources when those resources are commonly operated independently. This will be a case by case basis and depend on the specific resources themselves. Shared load balancer listeners, security groups, and IAM roles are some examples.

At the same time, this does not mean that every internal resource needs a create-or-reuse option. Supporting an existing resource introduces additional code complexity and additional mental overhead for the user (hmm why does this input option exist? Should I create one myself?). A good rule of thumb is if you can anticipate that a good number of users would ask for the ability. This is also not something that can't be changed later. You can always start closed and add the additional input based on user requests.

## 11. Making decisions with unknown values

Sometimes a component needs to make a decision based on resource outputs that might not be know during preview. For example, we have a ECS Service component that allows multiple load balancer attachments:

1. We have to add ingress rules for each load balancer
2. There can only be a single rule per SecurityGroup/port combination

It is tempting to first resolve all the security group IDs, remove duplicates, and then create the rules:

```ts
 pulumi.all(sourceSecurityGroupIds).apply(ids => {
   const uniqueIds = [...new Set(ids)];

   for (const [index, id] of uniqueIds.entries()) {
     new aws.vpc.SecurityGroupIngressRule(`${name}-ingress-${index}`, {
       securityGroupId: taskSecurityGroup.id,
       referencedSecurityGroupId: id,
       ipProtocol: "tcp",
       fromPort: containerPort,
       toPort: containerPort,
     });
   }
 });
```

But this would create the SecurityGroupIngressRule inside of an `apply` which we should never do. The best we can do here is:

### 1. Use known configuration values to define the resource

In the above example we know the `port` values so we can create one rule per distinct `port` and then resolve the source security group for each rule later.

### 2. Validate inside an apply

In the above example we create one rule per port, but we still need to check that all attachments using that port have the same source security group. If they have different source groups, then one rule cannot allow all the required traffic. We can validate this when the IDs become known and provide an error message with instructions for configuring ingress manually.

```ts
for (const [port, sources] of ingressByPort) {
 const sourceGroupId = pulumi.all(sources.map(source => source.sourceGroupId)).apply(ids => {
   const uniqueIds = [...new Set(ids)];

   if (uniqueIds.length !== 1) {
     throw new pulumi.InputPropertyError({
       propertyPath: "loadBalancerAttachments",
       reason: `Automatic ingress requires one source security group for port ${port}. Set manageIngress to false and configure ingress manually.`,
     });
   }

   return uniqueIds[0]!;
 });

 // Declare the resource outside the apply. Only its source ID needs to resolve later.
 new aws.vpc.SecurityGroupIngressRule(`${name}-ingress-${port}`, {
   securityGroupId: taskSecurityGroup.id,
   referencedSecurityGroupId: sourceGroupId,
   ipProtocol: "tcp",
   fromPort: port,
   toPort: port,
 });
}
```

### 3. Make the tradeoff explicit

The above example illustrates that sometimes it is not possible to magically handle everything for the user. Sometimes we run up against hard limitations on what Pulumi can do which requires tradeoffs. In those cases we should make this clear to the user. The solution we took as to support a narrower automatic behavior with an explicit manual override.

If the user runs into this specific scenario then they can configure the rules themselves and avoid the error.

### Keep dependencies as narrow as the operation requires

When a component needs to perform an internal lookup or compute a derived value, be careful not to bundle unrelated inputs into the same `pulumi.all(...)` call. If an unrelated input is unknown during preview (for example, a container image reference coming from an image build), tying a lookup to that input forces Pulumi to defer the lookup even when everything the lookup actually needs is already known.

For example, say a container accepts both an `image` and an S3 `credentialSpec` pointing to an existing bucket and key. We might need to look up the bucket or object to read metadata or validate permissions:

**Bad: an unrelated unknown `image` blocks the bucket lookup**

```ts
const bucketRegion = pulumi
  .all([container.image, spec.bucketArn, spec.key])
  .apply(([, bucketArn]) => {
    const bucketName = bucketNameFromArn(bucketArn);
    return aws.s3.getBucketOutput({ bucket: bucketName }).bucketRegion;
  });
```

**Good: only the inputs the lookup actually needs gate it**

```ts
const bucketName = bucketNameFromArn(spec.bucketArn);
const bucket = aws.s3.getBucketOutput({ bucket: bucketName }, { parent: this });
```

This keeps preview behavior predictable and lets independent operations resolve as early as their own inputs are known.

## 12. Customization must work before the component is ready

If possible we should try to make sure users don’t get into a situation where they are able to customize/configure resources in a way that leads to a dependency cycle. For example, an ECS Service component might expose the `SecurityGroup` that it creates which then allows the user to do things like add ingress rules to that group:

```ts
const service = new FargateService("service", {
 // ...
 manageIngress: false,
});

new aws.vpc.SecurityGroupIngressRule("ingress", {
 securityGroupId: service.securityGroups.apply(groups => groups[0].id),
 referencedSecurityGroupId: albSecurityGroup.id,
 ipProtocol: "tcp",
 fromPort: 3000,
 toPort: 3000,
});
```

This can create a dependency problem though:

1. The service waits for its tasks to become healthy
2. The tasks need the ingress rule to receive health checks
3. The ingress rule waits for the component’s security group output
4. In this component, the security group output can wait for the service to finish creating (depends on #1)

In these cases when the user is managing ingress themselves we should *force* them to provide their own SecurityGroup so we can avoid this problem. A good guideline would be to ask whether a customization is required for the component’s *initial creation* or whether it can be added afterwards. If it is required for initial creation then we should make sure we are accounting for the case where the user could depend on the component output for customization.

## 13. Automatic configuration should produce a working setup

A component does not have to automatically support every possible configuration, but for those things it does support it should complete the configuration required for it to work.

Take the example in [11. Making decisions with unknown values](#11-making-decisions-with-unknown-values). One solution we could have chosen is to try and configure it as far as possible in the component and allow traffic from the first security group and then log a warning telling the user they needed to create the other rules manually. The problem with that approach is that it leaves the service partially configured. Some traffic might work, while other traffic would fail.

Instead we take the approach of recognizing when this situation occurs and throwing an error with instructions on how the user can configure things themselves to ensure they get a working deployment.

### Provide an explicit manual option

The ECS Service example is a good example of a case where the best option was the provide a manual option for the user to take responsibility for the configuration that the component cannot manage automatically. In this case, most users would probably never run into that scenario since it only affects a certain niche configuration case so we can automatically configure it for the majority of users and then provide instructions for users that *do* run into it.

The manual option should explain:

- What automatic configuration is disabled (e.g. adding ingress rules for port 123)
- What the user must do instead (create their own security group and ingress on port 123)
- Any dependencies required for the deployment to succeed (e.g. the security group must be created and passed in as an input to the component)

In addition to any error messages, the limitation should also be documented on the relevant input properties and examples.

### Wire operational prerequisites into the dependency graph

Passing a resource identifier (like an IAM role ARN, security group ID, or target group ARN) to a resource only tells Pulumi that the referenced resource exists, not that its supporting configuration is ready. If a component creates policies, listener rules, or security group rules as separate resources, the main consumer can start deploying before those prerequisites finish creating.

For example, an ECS service can start launching tasks as soon as the cluster, task definition, and target group exist, even if the listener rule or security group ingress/egress rules are still being created. That race can cause initial health checks or task startup to fail. Collect the supporting resources that must exist before the consumer becomes active and pass them in `dependsOn`:

```ts
const readyDependencies: pulumi.Resource[] = [];

if (rolePolicy) {
  readyDependencies.push(rolePolicy);
}
if (listenerRule) {
  readyDependencies.push(listenerRule);
}
if (egressRule) {
  readyDependencies.push(egressRule);
}
readyDependencies.push(...ingressRules);

const service = new aws.ecs.Service(
  name,
  {
    taskDefinition: taskDefinitionArn,
    // ...
  },
  { parent: this, dependsOn: readyDependencies },
);
```

## 14. Design outputs deliberately

Just like inputs, a component's outputs and exposed child properties are part of its public contract. It is tempting to expose every child resource you create "just in case" a user wants it later, but doing so locks you into your internal implementation and makes refactoring painful.

Prefer exposing intentional identifier outputs (such as `serviceArn`, `serviceName`, or `taskDefinitionArn`) that compose cleanly with other components (see [#2](#2-accept-explicit-resource-identifiers-instead-of-resource-references)). Only expose a child resource object when users have a concrete reason to need the resource itself (for example, attaching extra policies to a created IAM role or inspecting resource-specific properties), and keep internal wiring resources (like role policies, listener rules, or target group attachments) private.

Always assign your public properties before calling `this.registerOutputs(...)` so those outputs are published consistently across generated SDKs and stack state.

**Bad: exposing every internal helper and skipping `registerOutputs`**

```ts
export class FargateService extends pulumi.ComponentResource {
  public readonly service: aws.ecs.Service;
  public readonly ingressRules: aws.vpc.SecurityGroupIngressRule[];
  public readonly listenerRule: aws.lb.ListenerRule;

  constructor(name: string, args: FargateServiceArgs, opts?: pulumi.ComponentResourceOptions) {
    super('example:ecs:FargateService', name, args, opts);
    // ...
    // Missing registerOutputs means outputs are not published cleanly to SDKs.
  }
}
```

**Good: intentional outputs with internal wiring kept private**

```ts
export class FargateService extends pulumi.ComponentResource {
  public readonly serviceArn: pulumi.Output<string>;
  public readonly serviceName: pulumi.Output<string>;
  public readonly securityGroups: aws.ec2.SecurityGroup[];

  constructor(name: string, args: FargateServiceArgs, opts?: pulumi.ComponentResourceOptions) {
    super('example:ecs:FargateService', name, args, opts);
    // ...
    const service = new aws.ecs.Service(name, serviceArgs, { parent: this, dependsOn: readyDependencies });
    this.serviceArn = service.arn;
    this.serviceName = service.name;
    this.securityGroups = securityGroups;

    this.registerOutputs({
      serviceArn: this.serviceArn,
      serviceName: this.serviceName,
      securityGroups: this.securityGroups,
    });
  }
}
```

## 15. Treat sensitive inputs as part of the abstraction

When a user passes a Pulumi secret into a component, they expect it to stay secret in stack state, previews, and the underlying cloud service. If the component forwards that secret into a plaintext cloud API field (like an ECS container's `environment` array), it leaks the secret into the cloud provider's API and console even though the user marked it as secret in Pulumi.

If an abstraction accepts inputs that may be secrets, either route secret values to a secure backing mechanism automatically or reject secrets on fields that cannot store them safely with a clear `pulumi.InputPropertyError`. When routing dynamically based on whether an input is a secret, inspect secrecy metadata with `pulumi.isSecret(value)` instead of resolving the value inside an `apply`. That way the component still declares the right secret storage resources during preview even when the secret value itself is unknown.

For example, an ECS task definition can check each environment value with `pulumi.isSecret(value)` and store secret-marked entries in Secrets Manager while keeping plain values in `environment`:

```ts
const classified = pulumi.isSecret(value).then((isSecret) =>
  isSecret
    ? { secret: this.renderManagedEnvironmentSecret(containerName, name, value) }
    : { environment: { name, value } },
);
```

When an abstraction provisions managed secret storage on the user's behalf, it also owns the supporting pieces required for it to work (such as granting retrieval permissions to the execution role and referencing the secret cleanly). And in general, make sure any transformations you apply preserve secrecy (`pulumi.secret(...)` or `Output.apply` without stripping secrets) and never interpolate potentially secret values into resource names, tags, or error messages.

## 16. Design lifecycle behavior beyond the first deployment

Getting the first `pulumi up` to succeed is only part of the design. Components also live through updates, rollbacks, removing optional configuration, and `pulumi destroy`, so you need to design resource identity and cleanup with day-two changes in mind.

### Keep child logical names stable

A child resource's logical name is part of its Pulumi identity. Always derive child logical names from the component's `name` (for example, `${name}-role` or `${name}-ingress-${port}`) rather than hardcoding static names or tying them to values that change on normal updates. Once a component is released, changing a child's logical name forces Pulumi to replace that resource, which can fail or cause downtime (for example, replacing a security group or subnet while resources are still attached), unless you migrate it with `aliases`.

### Plan for updates, removals, and rollbacks

When a component creates generated artifacts or supporting resources that older consumers might still reference during a rolling update or rollback, mutating or deleting them in place can break running workloads.

For example, when an ECS task definition stores a secret environment variable in a component-managed Secrets Manager secret, pinning the container's `valueFrom` to a specific `SecretVersion` (`${arn}:::${versionId}`) prevents an in-place secret rotation from changing what running tasks see mid-rollout. Retaining the secret and its read policy on delete (`retainOnDelete: true`) ensures that if a variable is removed or a deployment rolls back to an older task definition revision, that older revision can still read the secret it expects.

> **Note**: Retaining resources on delete is a deliberate lifecycle tradeoff, not a universal rule. It leaves resources behind in the user's account and requires explicit cleanup when the stack is no longer needed. The important thing is to decide what should happen on update, removal, and destroy intentionally rather than discovering broken rollbacks later.

### Document removal and retention behavior

Whenever removing an input or destroying the component leaves resources behind, alters existing permissions, or requires manual cleanup, document that behavior clearly on the relevant input property so users aren't surprised later.

