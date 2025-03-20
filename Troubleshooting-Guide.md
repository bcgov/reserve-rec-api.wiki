# CDK
## CDK Synth/Deploy actions encounter problems with existing AWS resources

**Problem**

In some cases, particularly when an AWS resource is moved, renamed, or deleted, the `cdk synth` and `cdk deploy` actions may fail due to a previously existing resource.

[Example](https://github.com/bcgov/reserve-rec-api/actions/runs/13978732902/job/39138891629): Api Gateway resource path variable was renamed, but the old one cannot be deleted.

**Solution**

1. Go into CloudFormation
2. Locate the resource causing the error
3. Delete the resource manually
4. Redeploy the stack - by re-running the GH Action, for example.

CDK should be smart enough to create a brand new resource with the correct settings.

## CDK Deploy fails halfway through creating an API Gateway resource

**Problem**

When deleting an API Gateway resource, stack deploy fails on occasion such that an API Gateway resource at a particular path will have been created as per the stack in CloudFormation, but no resource exists. Usually when this happens, CloudFormation will list the path for the resource name it is expecting, for example `/stage/resourcePath`.

**Solution**

1. Go into CloudFormation and collect the expected path for the resource, ie `/stage/resourcePath`.
2. Go into API Gateway and manually recreate the resource `/stage/resourcePath`.
3. Redeploy the stack - by re-running the GH Action, for example.
4. If redeploy successful, go back into API Gateway and manually delete the resource `/stage/resourcePath`.
