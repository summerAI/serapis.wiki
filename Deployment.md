These are the steps you need to deploy this package to AWS Lambda.


### Set up IAM

1. Create an identity on AWS IAM.
2 


### Create an EC2 t2.m instance.

Because our project uses libraries that are compiled (e.g. `Scikit-learn`), we need to compile them on the same environment as used by Lambda, in this case, Amazon Linux AMI version. It's sufficient to use the smallest possible instance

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

### Setting up AWS Lambda

```sh
aws lambda create-function \
--region us-east-1 \
--function-name WordTask \
--zip-file fileb://wordnik.lambda.zip \
--handler lambda_handler.handler \
--runtime python2.7 \
--timeout 600 \
--memory-size 512 \
--role arn:aws:iam::054978852993:role/lambda_basic_execution \
```