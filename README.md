# CloudFormation Nested Stack Template : API Gateway HTTP API Integration

<!-- Row 1: Status - Most Important -->
[![Release](https://img.shields.io/github/v/release/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-integration?label=Release)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-integration/releases)&nbsp;[![Release Workflow](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-integration/actions/workflows/ci.yaml/badge.svg)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-integration/actions/workflows/ci.yaml)&nbsp;[![Issues](https://img.shields.io/github/issues/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-integration)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-integration/issues)&nbsp;[![Last Commit](https://img.shields.io/github/last-commit/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-integration)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-integration/commits)

<!-- Row 2: Code Quality -->
[![Top Language](https://img.shields.io/badge/Languages-Python%20%7C%20YAML-blue)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-integration)&nbsp;[![Commits](https://img.shields.io/github/commit-activity/t/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-integration)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-integration/commits)

<!-- Row 3: Tech Stack -->
[![CloudFormation](https://img.shields.io/badge/CloudFormation-IaC-orange?logo=amazonaws&logoColor=white)](https://aws.amazon.com/cloudformation/)&nbsp;[![Built with Claude Code](https://img.shields.io/badge/Built_with-Claude_Code-D97757?logo=anthropic&logoColor=white)](https://claude.ai/)

<!-- Row 4: Repository Info -->
[![Files](https://img.shields.io/github/directory-file-count/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-integration)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-integration)&nbsp;[![Repo Size](https://img.shields.io/github/repo-size/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-integration)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-integration)&nbsp;[![Release Date](https://img.shields.io/github/release-date/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-integration)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-integration/releases)

<!-- Row 5: Custom Metrics -->
[![Custom Endpoint](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/bsubhamay/fca8e3e8e099e3ec661b4e143cd8b3dc/raw/cfn-nested-aws-api-gateway-http-api-integration.json)](https://gist.github.com/subhamay-bhattacharyya/fca8e3e8e099e3ec661b4e143cd8b3dc)

---

This repository contains a CloudFormation template that deploys an Amazon API Gateway HTTP API with a Lambda proxy integration, exposing a single route (default `GET /hello`). The template is designed to be used as a nested stack from a parent stack.

## Overview

The template in `cloudformation/template.yaml` runs in one of two modes, selected by the `CiSuffix` parameter:

| Mode | `CiSuffix` | What the stack creates | What you must supply |
| ----------- | ----------- | ------------- | ------------- |
| CI | Non-empty | Hello-world Lambda function and its IAM role, HTTP API (with CORS), auto-deploy stage, Lambda invoke permission, integration, route | Nothing else. `LambdaFunctionArn` and `HttpApiId` must be left empty. |
| Existing | Empty (default) | Integration and route only | `LambdaFunctionArn` (an existing Lambda function) and `HttpApiId` (an existing HTTP API that already has a stage named `StageName`) |

In Existing mode the template does not grant API Gateway permission to invoke your Lambda function. Add an `AWS::Lambda::Permission` for `apigateway.amazonaws.com` on that function in your own stack.

## Repository Layout

- `cloudformation/template.yaml`: the stack template
- `cloudformation/parameters.json`: parameter values
- `cloudformation/stack-config.json`: stack name and file paths used by CI

## Parameters

| Parameter | Type | Default | Constraints | Description |
| ----------- | ------ | --------- | ------------- | ------------- |
| `ProjectName` | String | `cfn-nstd` | 1–20 characters; lowercase letters, numbers, hyphens | Prefix for the HTTP API name |
| `Environment` | String | `devl` | Lowercase letters, numbers, hyphens | Included in the HTTP API name |
| `StageName` | String | `dev` | 1–128 characters; letters, numbers, hyphens, underscores | Stage name used in the invoke URL. Created by the template only in CI mode; otherwise it must already exist. |
| `RouteKey` | String | `GET /hello` | HTTP method (or `ANY`), a space, then a path starting with `/`; `$default` is not allowed | Route to create |
| `LambdaFunctionArn` | String | `""` | Empty or a Lambda function ARN | Function to integrate with. Required when `CiSuffix` is empty; must be empty for CI builds. |
| `HttpApiId` | String | `""` | Empty or a 10-character lowercase alphanumeric ID | Existing HTTP API to attach the route to. Required when `CiSuffix` is empty; must be empty for CI builds. |
| `CiSuffix` | String | `""` | None | Enables CI mode and is appended to the HTTP API name |
| `ApiDescription` | String | `Hello HTTP API created by CloudFormation` | Up to 1024 characters | Description for the HTTP API. Applied only in CI mode, because the template creates the API only then. |

When `CiSuffix` is empty, template rules require both `LambdaFunctionArn` and `HttpApiId`.

## Resources

| Logical ID | Type | Created when |
| ----------- | ------ | ------------- |
| `CiLambdaRole` | `AWS::IAM::Role` | CI mode |
| `CiLambdaFunction` | `AWS::Lambda::Function` (Python 3.12, returns `{"message": "Hello from Lambda!"}`) | CI mode |
| `HttpApi` | `AWS::ApiGatewayV2::Api` | CI mode |
| `CiApiStage` | `AWS::ApiGatewayV2::Stage` (auto-deploy) | CI mode |
| `InvokePermission` | `AWS::Lambda::Permission` | CI mode |
| `LambdaIntegration` | `AWS::ApiGatewayV2::Integration` (`AWS_PROXY`, payload format 2.0) | Always |
| `HttpApiRoute` | `AWS::ApiGatewayV2::Route` | Always |

## Outputs

- `HttpApiId`: ID of the HTTP API (created or supplied)
- `HttpApiEndpoint`: Default `execute-api` endpoint of the HTTP API
- `HelloUrl`: Invoke URL in the form `https://<api-id>.execute-api.<region>.<url-suffix>/<StageName><path from RouteKey>`, for example `https://abcd123456.execute-api.us-east-1.amazonaws.com/dev/hello`

The template does not define `Export` values. Read outputs from a parent stack with `!GetAtt <NestedStackLogicalId>.Outputs.<OutputName>`.

## Usage

### 1. Upload the Template to S3

```bash
aws s3 cp cloudformation/template.yaml s3://your-cfn-bucket/cloudformation/template.yaml
```

### 2. Reference from a Parent Stack

```yaml
HelloApiNestedStack:
  Type: AWS::CloudFormation::Stack
  Properties:
    TemplateURL: https://s3.amazonaws.com/your-cfn-bucket/cloudformation/template.yaml
    Parameters:
      ProjectName: !Ref ProjectName
      Environment: !Ref Environment
      StageName: dev
      RouteKey: GET /hello
      LambdaFunctionArn: arn:aws:lambda:us-east-1:123456789012:function:my-function
      HttpApiId: abcd123456
      CiSuffix: ""

Outputs:
  HelloUrl:
    Value: !GetAtt HelloApiNestedStack.Outputs.HelloUrl
```

### 3. Deploy with the AWS CLI

Validate the template first:

```bash
aws cloudformation validate-template \
  --template-body file://cloudformation/template.yaml
```

The template creates IAM resources, so pass `--capabilities CAPABILITY_IAM` to every deployment.

#### Option A: Existing HTTP API and Lambda Function

```bash
aws cloudformation deploy \
  --template-file cloudformation/template.yaml \
  --stack-name cfn-nested-aws-api-gateway-http-api-integration-stack \
  --parameter-overrides \
    LambdaFunctionArn=arn:aws:lambda:us-east-1:123456789012:function:my-function \
    HttpApiId=abcd123456 \
    StageName=dev \
  --capabilities CAPABILITY_IAM \
  --region us-east-1
```

#### Option B: CI Build (creates the Lambda function, HTTP API, and stage)

```bash
aws cloudformation deploy \
  --template-file cloudformation/template.yaml \
  --stack-name cfn-nested-aws-api-gateway-http-api-integration-ci \
  --parameter-overrides \
    ProjectName=myproject \
    Environment=devl \
    StageName=dev \
    CiSuffix=pipeline-12345 \
  --capabilities CAPABILITY_IAM \
  --region us-east-1
```

#### Read the Invoke URL and Test the Route

```bash
HELLO_URL=$(aws cloudformation describe-stacks \
  --stack-name cfn-nested-aws-api-gateway-http-api-integration-ci \
  --query 'Stacks[0].Outputs[?OutputKey==`HelloUrl`].OutputValue' \
  --output text \
  --region us-east-1)

curl "$HELLO_URL"
```

### 4. Continuous Integration

The CI workflow (`.github/workflows/ci.yaml`) runs when files under `cloudformation/` change. It reads `stackName`, `templateFile`, and `parameterFile` from `cloudformation/stack-config.json`.

## Best Practices Implemented

- ✅ Dual-mode design: throwaway CI stacks, or attachment to an existing HTTP API and Lambda function
- ✅ Input validation for the route key, Lambda ARN, HTTP API ID, project name, environment, and stage name
- ✅ Required-parameter rules that are enforced when CI mode is off
- ✅ Lambda proxy integration using payload format 2.0
- ✅ Auto-deploy stage for CI builds, so the invoke URL works immediately
- ✅ Least-privilege invoke permission scoped to the HTTP API
- ✅ Outputs for the HTTP API ID, endpoint, and invoke URL

## License

MIT
