### Deploy the image builder stack:

`sam deploy --template-file sam-imagebuilder.yaml --stack-name spark-on-lambda-image-builder --capabilities CAPABILITY_IAM CAPABILITY_NAMED_IAM --resolve-s3`

This command deploys a AWS CloudFormation stack with the name "spark-on-lambda-image-builder" and creates a AWS CodeBuild project that builds and pushes the Docker image with the latest tag to ECR. The --resolve-s3 flag resolves S3 bucket and key placeholders in the SAM template to actual S3 object locations.

Copy the repository URI from the output of the image builder stack:
After the stack has been successfully deployed, copy the repository URI that is displayed in the output of the stack.

### Package and upload the AWS SAM application:

`sam package --resolve-s3  --template-file sam-template.yaml --output-template-file packaged-template.yaml --region <your region> --force-upload --image-repository <repo_uri>`

This command packages the AWS SAM application using the CloudFormation template file "sam-template.yaml" and uploads it to Amazon S3. The --resolve-s3 flag resolves S3 bucket and key placeholders in the SAM template to actual Amazon S3 object locations. The --force-upload flag forces SAM to upload the packaged template even if it already exists. The --image-repository flag specifies the ECR repository URI.

Replace <your region> with the AWS region where you want to deploy the application and <repo_uri> with the repository URI that you copied from the output of the image builder stack.

### Publish the SAM application:

`sam publish --template packaged-template.yaml`

This command publishes the SAM application to the AWS Serverless Application Repository. The **packaged-template.yaml** file is the output from the previous step.

### Alternative Solution
### To deploy directly use sam deploy
`sam deploy --template-file sam-template.yaml --stack-name spark-on-lambda-stack --capabilities CAPABILITY_IAM CAPABILITY_NAMED_IAM --resolve-s3 --image-repository 1111111.dkr.ecr.us-east-1.amazonaws.com/sparkonlambda-spark-on-lambda-image-builder --parameter-overrides  'ParameterKey=ScriptBucket,ParameterValue=abc ParameterKey=SparkScript,ParameterValue=opt/asda.py ParameterKey=ImageUri,ParameterValue=1111111.dkr.ecr.us-east-1.amazonaws.com/sparkonlambda-spark-on-lambda-image-builder:latest'`



