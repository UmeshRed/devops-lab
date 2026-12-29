# YAML: AWS

This section teaches yaml for AWS. Use the [module guide](../README.md) for the larger system model.

## Configuration example

```yaml
Resources:
  ExampleBucket:
    Type: AWS::S3::Bucket
```

CloudFormation uses YAML or JSON; the CLI and SDKs call service APIs directly. Indentation groups values under their parent keys. Before applying a YAML file, check its schema, target scope, credentials, and whether it changes external state.
