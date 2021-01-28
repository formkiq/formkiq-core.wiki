FormKiQ is built to be extended and customized to be whatever you want it to be. Using FormKiQ's [document events](https://github.com/formkiq/formkiq-core/blob/master/README.md#%EF%B8%8F-document-events), it makes it really easy to automatically perform tasks when documents are created, updated or deleted.

For this plugin we are going to use [AWS Serverless Application Model](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html). The AWS Serverless Application Model (AWS SAM) is an open-source framework that you can use to build serverless applications on AWS. Using AWS SAM isn't a requirement for creating a plugin, you can use anything as long as it can subscribe to the document event [AWS SNS Topic](https://aws.amazon.com/sns).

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
