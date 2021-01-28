FormKiQ is built to be extended and customized to be whatever you want it to be. Using FormKiQ's [document events](https://github.com/formkiq/formkiq-core/blob/master/README.md#%EF%B8%8F-document-events), it makes it really easy to automatically perform tasks when documents are created, updated or deleted.

For this plugin we are going to use [AWS Serverless Application Model](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html). The AWS Serverless Application Model (AWS SAM) is an open-source framework that you can use to build serverless applications on AWS. Using AWS SAM isn't a requirement for creating a plugin, you can use anything as long as it can subscribe to the document event [AWS SNS Topic](https://aws.amazon.com/sns).

## Requirements

- Download and install [AWS CLI](https://aws.amazon.com/cli)
- Download and install [AWS SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-install.html)