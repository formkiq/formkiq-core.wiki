FormKiQ-Core was built using Java and JavaScript languages. In order to build from source you will need to install the development tools listed below.

## Required Development Tools

* [JDK 11+](https://openjdk.java.net)
* [Gradle 6.7+](https://gradle.org)
* [NodeJS 6+](https://nodejs.org)
* [Docker 3.0.0+](https://www.docker.com/products/docker-desktop)
* [AWS CLI 2.1+](https://aws.amazon.com/cli)
* [AWS SAM 1.15+](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-install.html)
* [JQ 1.6+](https://stedolan.github.io/jq)
* [Box 5.2+](https://commandbox.ortusbooks.com)
* [YQ 3.4+](https://github.com/mikefarah/yq)

## Running Build
FormKiQ-Core uses [Gradle](https://gradle.org) as the main build tool. Make sure you are in the `formkiq-core` root folder and run:
```
./gradlew clean build
```

## Build Artifacts
After a successful build all the artifacts will be placed in the build/distributions/formkiq-core. The build artifacts generated are:
|Parameter|Description|
|--------------|--------------------------|
| formkiq-core-${version}.zip | The zip file attached to all releases, contains all files in the `sam` directory |
| sam | Template files that can be used to create formkiq-core using [AWS SAM](https://docs.aws.amazon.com/serverless-application-model) |
| sar | Template files that can be used to create applications in the [AWS Serverless Application Repository](https://aws.amazon.com/serverless/serverlessrepo) |
