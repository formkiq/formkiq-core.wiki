FormKiQ is built to be extended and customized to be whatever you want it to be. Using FormKiQ's [document events](https://github.com/formkiq/formkiq-core/blob/master/README.md#%EF%B8%8F-document-events), it makes it really easy to automatically perform tasks when documents are created, updated or deleted.

For this plugin we are going to use [AWS Serverless Application Model](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html). The AWS Serverless Application Model (AWS SAM) is an open-source framework that you can use to build serverless applications on AWS. Using AWS SAM isn't a requirement for creating a plugin, you can use anything as long as it can subscribe to the document event [AWS SNS Topic](https://aws.amazon.com/sns).

All code can be found in this [GitHub repository](https://github.com/formkiq/formkiq-core-sam-app).

## Requirements

- Download and install [AWS CLI](https://aws.amazon.com/cli)
- Download and install [AWS SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-install.html)

## Create New Project

In any directory run:
```
sam init
```

The `sam` cli will ask you for a number of different options. You should pick all the options shown below except for **Which runtime would you like to use?**, you can select the language you are most familiar with.

```
Which template source would you like to use?
	1 - AWS Quick Start Templates
	2 - Custom Template Location
Choice: 1
What package type would you like to use?
	1 - Zip (artifact is a zip uploaded to S3)
	2 - Image (artifact is an image uploaded to an ECR image repository)
Package type: 1

Which runtime would you like to use?
	1 - nodejs12.x
	2 - python3.8
	3 - ruby2.7
	4 - go1.x
	5 - java11
	6 - dotnetcore3.1
	7 - nodejs10.x
	8 - python3.7
	9 - python3.6
	10 - python2.7
	11 - ruby2.5
	12 - java8.al2
	13 - java8
	14 - dotnetcore2.1
Runtime: 1

Project name [sam-app]: sam-app

Cloning app templates from https://github.com/aws/aws-sam-cli-app-templates

AWS quick start application templates:
	1 - Hello World Example
	2 - Step Functions Sample App (Stock Trader)
	3 - Quick Start: From Scratch
	4 - Quick Start: Scheduled Events
	5 - Quick Start: S3
	6 - Quick Start: SNS
	7 - Quick Start: SQS
	8 - Quick Start: Web Backend
Template selection: 6

    -----------------------
    Generating application:
    -----------------------
    Name: sam-app
    Runtime: nodejs12.x
    Dependency Manager: npm
    Application Template: quick-start-sns
    Output Directory: .

    Next steps can be found in the README file at ./sam-app/README.md
```

A `sam-app` project has been created. It is a basic project as it only contains a single [AWS Lambda](https://aws.amazon.com/lambda/). By selecting **Quick Start: SNS**, the lambda function will execute when it receives a message from an SNS Topic.

## Building and Deploying

Now that a SAM Project has been created, let's deploy it to AWS.

Running:
```
sam build
```

Will build the project and generate the following output
```
Building codeuri: . runtime: nodejs12.x metadata: {} functions: ['SNSPayloadLogger']
...

Build Succeeded

Built Artifacts  : .aws-sam/build
Built Template   : .aws-sam/build/template.yaml

Commands you can use next
=========================
[*] Invoke Function: sam local invoke
[*] Deploy: sam deploy --guided
```

The project can then be deployed using:
```
sam deploy --guided 
```

Select the following options:
```
Configuring SAM deploy
======================

	Looking for config file [samconfig.toml] :  Not found

	Setting default arguments for 'sam deploy'
	=========================================
	Stack Name [sam-app]: sam-app
	AWS Region [us-east-1]:
	#Shows you resources changes to be deployed and require a 'Y' to initiate deploy
	Confirm changes before deploy [y/N]:
	#SAM needs permission to be able to create roles to connect to the resources in your template
	Allow SAM CLI IAM role creation [Y/n]:
	Save arguments to configuration file [Y/n]:
	SAM configuration file [samconfig.toml]:
	SAM configuration environment [default]:

	Looking for resources needed for deployment: Found!

		Managed S3 bucket: aws-sam-cli-managed-default-samclisourcebucket-1bskr8g39amsn
		A different default S3 bucket can be set in samconfig.toml

	Saved arguments to config file
	Running 'sam deploy' for future deployments will use the parameters saved above.
	The above parameters can be changed by modifying samconfig.toml
	Learn more about samconfig.toml syntax at
	https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-config.html

Uploading to sam-app2/6f21042ca6c0c6260c7cba7403387aa8  8724 / 8724.0  (100.00%)

	Deploying with following values
	===============================
	Stack name                   : sam-app
	Region                       : us-east-1
	Confirm changeset            : False
	Deployment s3 bucket         : aws-sam-cli-managed-default-samclisourcebucket-1bskr8g39amsn
	Capabilities                 : ["CAPABILITY_IAM"]
	Parameter overrides          : {}
	Signing Profiles             : {}

Initiating deployment
=====================
Uploading to sam-app/f3c7bde934e1fda1e3d9741bd61541d6.template  777 / 777.0  (100.00%)

Waiting for changeset to be created..

CloudFormation stack changeset

2021-01-27 18:31:23 - Waiting for stack create/update to complete

CloudFormation events from changeset
-----------------------------------------------------------------------------------------------------------------
ResourceStatus               ResourceType                 LogicalResourceId            ResourceStatusReason
-----------------------------------------------------------------------------------------------------------------
CREATE_IN_PROGRESS           AWS::SNS::Topic              SimpleTopic                  -
...
CREATE_COMPLETE              AWS::CloudFormation::Stack   sam-app                      -
-----------------------------------------------------------------------------------------------------------------

Successfully created/updated stack - sam-app in us-east-1
```

Now that the `sam-app` has been successfully deployed, FormKiQ can now be added to the application.

## Add FormKiQ to Project

We will not add FormKiQ to our application.

- Download latest version of formkiq-core-X.X.X.zip from https://github.com/formkiq/formkiq-core/releases
- unzip formkiq-core-X.X.X.zip into the a formkiq-core directory under sam-app.

Edit `template.yml`

Replace
```
  SimpleTopic:
    Type: AWS::SNS::Topic
```

With (replacing <YOUR_EMAIL_ADDRESS> with your email address)
```
  FormKiQ:
    Type: AWS::Serverless::Application
    Properties:
      Location: formkiq-core/template.yaml
      Parameters:
        AdminEmail: <YOUR_EMAIL_ADDRESS>
```

Next Replace change the lambda SNS topic to FormKiQ's Document Event SNS Topic.
```
  Topic: !Ref SimpleTopic
```

With
```
  Topic: !GetAtt FormKiQ.Outputs.SnsDocumentEventArn
```

Change resource to depend on FormKiQ.
```
  SNSPayloadLogger:
    Type: AWS::Serverless::Function
```

With
```
  SNSPayloadLogger:
    Type: AWS::Serverless::Function
    DependsOn: FormKiQ
```

At the end add:
```
Outputs:
  HttpApiUrl:
    Description: "The URL for the API endpoint that uses Cognito authorization"
    Value: !GetAtt FormKiQ.Outputs.HttpApiUrl
```

Rebuild the project running:
```
sam build
```

Once the build has completed successfully, deploy the project to AWS.

```
sam deploy --capabilities CAPABILITY_IAM CAPABILITY_AUTO_EXPAND CAPABILITY_NAMED_IAM
```

## Test Plugin

Find the FormKiQ Http Api Url...... explain more
```
aws cloudformation describe-stacks --stack-name sam-app2 --region us-east-1
```

```
{
    "Stacks": [
        {
            "StackName": "sam-app",
            ...
            "Outputs": [
                {
                    "OutputKey": "HttpApiUrl",
                    "OutputValue": "https://XXXXXXXXXX.execute-api.us-east-1.amazonaws.com",
                    "Description": "The URL for the API endpoint that uses Cognito authorization"
                }
            ]
        }
    ]
}
```

```
curl -X POST -H "Content-Type: application/json" -d '{ "content":"{\"name\":\"John Smith\"}"}' "https://XXXXXXXXXX.execute-api.us-east-1.amazonaws.com/public/documents"
```

```
sam logs -n SNSPayloadLogger --stack-name sam-app2 --region us-east-1
```