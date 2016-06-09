# Depoloyment instructions

These are the steps you need to follow to set up deployment of this package to AWS Lambda for the first time. Note that if you only want to run the code locally, you can safely ignore this page and head over to [[Configuration]].

## The Shortcut

If you only want to deploy the code on an existing setup, you can use the pre-packaged lambda template. 

1. Execute [[steps 4|Deployment#4-create-an-account-on-diffbot]] and [[5|Deployment#5-set-up-your-local-code]].
2. Download the [Lambda Bundle](https://s3.amazonaws.com/ai.summer.1mwords.test/serapis.lambda.zip) and place it in your Serapis folder. This is a zip file containing all pre-compiled dependencies you need to run Serapis on AWS Lambda, but not the code of Serapis itself.
3. Install fabric with `pip install fabric`
4. Commit changes to your code, and run `fab update deploy` as explained in [[step 10|Deployment#10-deploy]].

## The full Monty

### 1. Set up IAM

1. Create a user on [AWS IAM](https://console.aws.amazon.com/iam/home?region=us-east-1#users).
2. Create a [Role](https://console.aws.amazon.com/iam/home?region=us-east-1#roles) called `lambda_basic_execution` and grant it the `AWS Lambda - Basic Execution` permission. Note the **Role ARN** (something like `arn:aws:iam::012345678912:role/lambda_basic_execution`).

### 2. Set up your AWS command line tools.

The [AWS command line tools](https://aws.amazon.com/documentation/cli/) will be installed when you run `pip install -r requirements-dev.txt` in [[Step 3 of the configuration|Configuration]]. To configure them, run

```sh
aws configure --profile wordnik
```

and enter the access key and secret of the user you created in AWS IAM. As the default region, enter `us-east-1`.

### 3. Create an EC2 t2.m instance.

Because our project uses libraries that are compiled (e.g. `Scikit-learn`), we need to compile them on the same environment as used by Lambda, in this case, Amazon Linux AMI version. It's sufficient to use the smallest possible instance, currently `t2.micro` (it's free!). Launch it and note the IP address:

![EC2 Configuration](https://cloud.githubusercontent.com/assets/1047165/11353556/0fe447d4-91f9-11e5-8769-2bded855664b.png)

You need to upload your public key to the instance so you can log in. If you don't have a public key yet (If there's nothing in `~/.ssh/` or the folder doesn't exist, create one with

```sh
ssh-keygen -t rsa
```

and follow the instructions. This should create `~/.ssh/id_rsa` (your private key -- don't share this!) and `~/.ssh/id_rsa.pub` -- your public key which the server needs to know.

### 4. Set up your local code. 

Follow the steps in [[Configuration]] to clone and configure your local code base.

### 5. Set up your configuration file.

In `serapis/config/default.yaml`, change `ec2_ip` to to the IP of your EC2 instance. You can also chose the name of the lambda function in the `lambda_function_name` variable and the `bucket` to use for messaging. Save. 

### 6. Pack your code for deployment

Run `fab pack`. This will log in to the EC2 instance, install all dependencies and zip them. 

If you want to know what's happening behind the scenes, I recommend reading [Manuel's article on setting up Lambda for Machine Learning](https://medium.com/@maebert/machine-learning-on-aws-lambda-5dc57127aee1#.8283kavjl)

Finally it will download the zip file and add the code. This will create a file called `serapis.lambda.zip`. 

### 7. Set up an S3 bucket

Run `python serapis/setup.py` to create an S3 bucket called `ai.summer.1mwords.test` (or whatever is in `serapis/config/default.yaml`).

### 9. Setting up AWS Lambda

1. First, create the function:
  
  ```sh
aws lambda create-function \
--region us-east-1 \
--function-name WordTask \  # Change to the name of your task
--zip-file fileb://serapis.lambda.zip \
--handler lambda_handler.handler \   # This refers to the handler() method in lambda_handler.py, don't change.
--runtime python2.7 \
--timeout 600 \ 
--memory-size 512 \
--role arn:aws:iam::012345678912:role/lambda_basic_execution \  # Change to the Role ARN from the first step.
```

2. Open the [AWS Lambda Console](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/WordTask) and click `Event Sources`. Add the following source:

  ![Lambda Trigger](https://cloud.githubusercontent.com/assets/1047165/11353872/de0704b0-91fb-11e5-9b0b-35afdff55e66.png)

3. Now, allow the Bucket to access your Lambda function:

  ```sh
aws lambda add-permission 
--function-name WordTask  # Bucket name, change accordingly
--region us-east-1 
--statement-id "wordnik-s3-permission"  # Set that to anything
--action "lambda:InvokeFunction" 
--principal s3.amazonaws.com 
--source-arn arn:aws:s3:::ai.summer.1mwords.test  # Your bucket name here
--source-account 012345678912  # The account ID -- that's the 12-digit number in your role ARN.
```

### 10. Deploy

1. Commit your commits -- We will use the current HEAD of your working git branch, if you have any uncommited files, they will not be deployed!
2. If you didn't add or change anything in `requirements.txt`, run `fab update` to update the `serapis.lambda.zip` with your current code (otherwise, run `fab pack`).
2. Upload the last zip file with `fab deploy`.

You can of course do all of these steps in one with `fab pack deploy` or `fab update deploy`.