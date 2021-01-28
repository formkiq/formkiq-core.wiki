FormKiQ is built to be extended and customized to be whatever you want it to be. Using FormKiQ's [document events](https://github.com/formkiq/formkiq-core/blob/master/README.md#%EF%B8%8F-document-events), it makes it really easy to automatically perform tasks when documents are created, updated or deleted.

For this plugin we are going to build it using the [AWS Serverless Application Model](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html). The AWS Serverless Application Model (AWS SAM) is an open-source framework that you can use to build serverless applications on AWS. Using AWS SAM isn't a requirement for creating a plugin, you can use anything as long as it can subscribe to the document event [AWS SNS Topic](https://docs.aws.amazon.com/sns/). AWS provides a ton of [developer documentation](https://docs.aws.amazon.com/sns/latest/dg/index.html) and it's really easy to integrate this into your existing application.

All code can be found in [GitHub repository](https://github.com/formkiq/formkiq-core-sam-app).

## Requirements

- Download and install [AWS CLI](https://aws.amazon.com/cli)
- Download and install [AWS SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-install.html)

## Create New Project

Creating a SAM project is really easy using the `sam` cli. In any directory run the sam project initialization.
```
sam init
```

This will initialize your sam project. The `sam` cli will ask you a number of question on how to configure your project. Sam provides a number of templates for different types of projects as well. This will help you to get up and running really quickly. You should pick all the options shown below except for **Which runtime would you like to use?**. This tutorial will be done in NodeJS, but this tutorial will work for any language, so you can select the language you are most familiar with. Because we are connecting this project to FormKiQ's document event sns topic, it's really important to use the **Quick Start: SNS** template.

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

The `sam-app` project has now been created. It is a basic project as it only contains a single [AWS Lambda](https://aws.amazon.com/lambda/) based on the **Quick Start: SNS** template. This lambda function will execute when it receives a message from an sns topic and print out the sns message.

## Building and Deploying

Now that a SAM Project has been created, let's try deploy it to AWS. This step assumes you have configured your `aws` cli has been configured with an `Access key ID` and `Secret access key`, instructions for configuring can be found [here](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html). It also assumes you have access to deploy sam projects as well.

Before you can deploy a sam project to AWS, you need to first build the project by running the following command in the project directory.
```
sam build
```

Building the sam project will generate the following output:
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

Now that the project has been built successfully The project can then be deployed using the command:
```
sam deploy --guided 
```

Running the deploy command will ask a number of deployment questions. Use the answers below as a guided response.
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
...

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

Now that the `sam-app` has been successfully deployed, let's add FormKiQ to the project.

## Add FormKiQ to Project

Now that we've been able to deploy our sam project. The next step is to add FormKiQ to the project.

- Download latest version of formkiq-core-X.X.X.zip from https://github.com/formkiq/formkiq-core/releases
- unzip formkiq-core-X.X.X.zip into a formkiq-core directory under sam-app project folder.

Inside the sam-app project folder you'll find the template.yml file. This file is used by sam to deploy resources to your aws account. If you look inside the template.yml file you'll see there are 2 resources currently deployed, a lambda function and a sns topic. We are going to add FormKiQ and a resource and change the sns topic used to the document event sns topic in FormKiQ.

First edit the `template.yml` file and delete the `SimpleTopic` resources which is the following block.

```
  SimpleTopic:
    Type: AWS::SNS::Topic
```

Now insert the FormKiQ resource block (shown below), in the same place in the `SimpleTopic` resource was (keeping the same indentation and replacing <YOUR_EMAIL_ADDRESS> with your email address). This block will import the template.yaml file that comes with FormKiQ that was added to the sam-app project when you unzipped the formkiq-core zip file.
```
  FormKiQ:
    Type: AWS::Serverless::Application
    Properties:
      Location: formkiq-core/template.yaml
      Parameters:
        AdminEmail: <YOUR_EMAIL_ADDRESS>
```

Next change the lambda function to use FormKiQ's document event SNS topic, instead of the SimpleTopic.

Change
```
  Topic: !Ref SimpleTopic
```
to
```
  Topic: !GetAtt FormKiQ.Outputs.SnsDocumentEventArn
```

The next change is that we need to make sure that the FormKiQ resource is created before our lambda, otherwise sam will try and attach the lambda function to the SNS topic, before the topic has been created. In order to do that, we need to add a `DependsOn` block to the lambda function as shown below.
```
  SNSPayloadLogger:
    Type: AWS::Serverless::Function
    DependsOn: FormKiQ
```

Lastly, to test the plugin we'll need the FormKiQ API url. The easiest way to get the url is by adding an `Outputs` at the bottom of the template.yml file, add:
```
Outputs:
  HttpApiUrl:
    Description: "The URL for the API endpoint that uses Cognito authorization"
    Value: !GetAtt FormKiQ.Outputs.HttpApiUrl
```

Now that the template.yml has been updated, the project needs to be build again by running:
```
sam build
```

Once the build has completed successfully, deploy the changes to AWS.

```
sam deploy --capabilities CAPABILITY_IAM CAPABILITY_AUTO_EXPAND CAPABILITY_NAMED_IAM
```

Now FormKiQ has been added to the project and the lambda has been connected to receive all document events. The next step is to test it.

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