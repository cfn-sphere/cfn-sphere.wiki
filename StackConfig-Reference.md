**Index**
* [General](#general)
* [Example stacks.yml file](#example-file)
* [Reference](#reference)

***

<a name="general"></a>
# General
Cfn-Sphere uses stack configuration files as single source of truth about stacks and their templates and parameters. You can use several stack configuration files depending on your needs.

Characteristics of stacks being configured in one stack-configuration file:
* create/update happens in one cfn-sphere transaction
* cfn-sphere respects dependencies and order of the stacks by tracking parameter references

# Example File
<a name="example-file"></a>
Example contents of stacks.yml file:
```YAML
region: eu-west-1
timeout: 300
stacks:
  myapp:
    template-url: templates/my-app.yml
    parameters:
      dockerImage: 'my-image'
      dockerImageVersion: 100
      databaseConnectionString: '|Ref|myapp-persistence|databaseConnectionString'
  myapp-persistence:
    template-url: templates/my-app-persistence.yml
    parameters:
      rdsInstanceType: 't2.micro'
      multiAzDeployment: false
```
<a name="reference"></a>
# Reference:
## Stacks.yml reference
|Key|Description|Required|Example|
| ------------- |:-------------:|:-------------:|-----:|
|region|The region Cfn-Sphere will use for API interactions. In fact the region your resources will live in.|Yes|eu-west-1|
|timeout|The time in seconds Cfn-Sphere will poll on CloudFormation stack events during create/update actions. Consider to increase this value if you have stacks needing long time to complete.|No|300|
|stacks|Stacks to be defined in format: name:properties|Yes|see below|

## Stack definition reference
|Key|Description|Required|Options|Example|
| ------------- |:-------------:|:-------------:|:-------------:| -----:|
|**template-url**|Url to the CloudFormation template file|Yes|a relative (to the stacks.yml file) or absolute file path or S3 Url|templates/my-template.yml or /var/templates/my-template.yml or s3://my-bucket/my-template.yml|
|**parameters**|Parameters for the stack as described in template|No|key:value pairs|myApiKey: superSecret123|