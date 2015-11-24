These are the steps you need to follow to set up deployment of this package to AWS Lambda for the first time. Note that if you only want to run the code locally, you can safely ignore this page and head over to [[Configuration]].


### Set up IAM

1. Create a user on [AWS IAM](https://console.aws.amazon.com/iam/home?region=us-east-1#users).
2. Create a [Role](https://console.aws.amazon.com/iam/home?region=us-east-1#roles) called `lambda_basic_execution` and grant it the `AWS Lambda - Basic Execution` permission. Note the **Role ARN** (something like `arn:aws:iam::012345678912:role/lambda_basic_execution`).


### Set up your AWS command line tools.

### Create an EC2 t2.m instance.

Because our project uses libraries that are compiled (e.g. `Scikit-learn`), we need to compile them on the same environment as used by Lambda, in this case, Amazon Linux AMI version. It's sufficient to use the smallest possible instance, currently `t2.micro` (it's free!). Launch it and note the IP address:

![EC2 Configuration](https://cloud.githubusercontent.com/assets/1047165/11353556/0fe447d4-91f9-11e5-8769-2bded855664b.png)

You need to upload your public key to the instance so you can log in. If you don't have a public key yet (If there's nothing in `~/.ssh/` or the folder doesn't exist, create one with

```sh
ssh-keygen -t rsa
```

and follow the instructions. This should create `~/.ssh/id_rsa` (your private key -- don't share this!) and `~/.ssh/id_rsa.pub` -- your public key which the server needs to know.

### Create an account on [Diffbot](http://diffbot.com) 

Note the API Key, you'll need it in the next step.

### Set up your local code. 

1. First, clone the repository
   
   ```sh
   git clone https://github.com/summerAI/wordnik.git
   ```

2. Set up a virtual environment:
   
   ```sh
   pip install -U virtualenvwrapper
   source virtualenvwrapper.sh  # Put that into your ~/.bash_profile
   mkvirtualenv wordnik
   workon wordnik
   ```
   
3. Set up your environment and download corpora if needed - see the [[Troubleshooting Guide|Troubleshooting#errors-during-pip-install]] if this fails.
   
   ```sh
   pip install -r requirements.txt
   python -m textblob.download_corpora
   ```

4. Create a file called `wordnik/config/credentials.yaml` and add the AWS and Diffbot keys to this file:
   
   ```yaml
   aws_access_key: AKIA...
   aws_access_secret: ...
   diffbot: ...
   ```
   
   This file will not be checked into the repository, but needs to be uploaded to the lambda instance.

### Set up your `fabfile.py`

Open `fabfile.py` and change the IP in `env.hosts` to the IP of your EC2 instance. You can also chose the name of the lambda function in the `lambdafunction` variable. Save.

### Pack your code for deployment

Run `fab pack`. This will log in to the EC2 instance, install all dependencies and zip them. Finally it will download the zip file and add the code. This will create a file called `wordnik.lambda.zip`. 

### Set up an S3 bucket

Run `python wording/setup.py` to create an S3 bucket called `ai.summer.1mwords.test` (or whatever is in `wordnik/config/default.yaml`).

### Setting up AWS Lambda

1. First, create the function:
  
  ```sh
aws lambda create-function \
--region us-east-1 \
--function-name WordTask \  # Change to the name of your task
--zip-file fileb://wordnik.lambda.zip \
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

### Deploy

1. Commit your commits -- We will use the current HEAD of your working git branch, if you have any uncommited files, they will not be deployed!
2. If you didn't add or change anything in `requirements.txt`, run `fab update` to update the `wordnik.lambda.zip` with your current code (otherwise, run `fab pack`).
2. Upload the last zip file with `fab deploy`.

You can of course do all of these steps in one with `fab pack deploy` or `fab update deploy`.
