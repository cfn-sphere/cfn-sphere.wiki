# Simplifications for CloudFormation builtin functions
## References
#### CloudFormation Syntax
```JSON
{
    "Key": {
        "Ref": "myResource"
    }
}
```
#### Cfn-Sphere Yaml Syntax
```YAML
Key: "|Ref|myResource"
```
#### Cfn-Sphere Json Syntax
```JSON
{
    "Key": "|Ref|myResource"
}
```
## Attribute References
#### CloudFormation Syntax
```JSON
{
    "Key": {
        "Fn::GetAtt": ["myResource", "attribute"]
    }
}
```
#### Cfn-Sphere Yaml Syntax
```YAML
Key: "|GetAtt|myResource|attribute"
```
#### Cfn-Sphere Json Syntax
```JSON
{
    "Key": "|GetAtt|myResource|attribute"
}
```
## String Joins
#### CloudFormation Syntax
```JSON
{
    "Key": {
        "Fn: : Join": [
            "-",
            [
                "a",
                "b"
            ]
        ]
    }
}
```
#### Cfn-Sphere Yaml Syntax
```YAML
Key: 
  "|Join|-":
  - "a"
  - "b"
```
#### Cfn-Sphere Json Syntax
```JSON
{
    "Key": {
        "|Join|-": [
            "a",
            "b"
        ]
    }
}
```
# Simplifications for EC2 UserData definition
## Taupage UserData
#### Cloudformation JSON Syntax
```JSON
{
  "UserData": {
    "Fn: : Base64": {
      "Fn: : Join": [
        "\n",
        [
          "#taupage-ami-config",
          "healthcheck: ",
          {
            "Fn: : Join": [
              ": ",
              [
                "type",
                "elb"
              ]
            ]
          },
          {
            "Fn: : Join": [
              ": ",
              [
                "loadbalancer_name",
                {
                  "Ref": "elb"
                }
              ]
            ]
          },
          {
            "Fn: : Join": [
              ": ",
              [
                "source",
                {
                  "Fn: : Join": [
                    "",
                    [
                      "my-registry/my-app: ",
                      {
                        "Ref": "dockerImageVersion"
                      }
                    ]
                  ]
                }
              ]
            ]
          },
          "environment: ",
          {
            "Fn: : Join": [
              ": ",
              [
                "QUEUE_URL",
                {
                  "Ref": "Queue"
                }
              ]
            ]
          },
          {
            "Fn: : Join": [
              ": ",
              [
                "REST_API_KEY",
                {
                  "Ref": "restAPIKey"
                }
              ]
            ]
          }
        ]
      ]
    }
  }
}
```

#### Rendered EC2 UserData
```YAML
#taupage-ami-config
healthcheck:
  type: elb
  loadbalancer_name: myapp-elb-BAD4RMBGPQIG
source: my-source/my-app:660
environment:
  QUEUE_URL: https://sqs.eu-west-1.amazonaws.com/12345678912/myQueue
  REST_API_KEY: mySuperSecretKey
```