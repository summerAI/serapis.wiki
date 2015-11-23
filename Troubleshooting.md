## Initialisation

### Errors during `pip install`

* If you see

  > OSError: [Errno 13] Permission denied: '/lib/...'

  when installing packages inside your virtual environment, simply change your working directory (e.g. `cd ..`) and run `pip` again. 

## AWS

### Deploying Lambda functions

* Generally make sure everything always uses the US Standard Region (that's North Virginia, or `us-east-1`). 
* If you see an error that says 
  
  > Function not found: arn:aws:lambda:us-east-1:717477695429:function:WordTask
  
  you might have the wrong credentials. Check your `~/.aws/credentials` file and see if the default credentials are the ones of the IAM user you created. If not, add them with a different section key, ie.
   
   ```ini
   [wordnik]
   aws_access_key_id = AKIA...
   aws_secret_access_key = ...
   ```

   and then use `--profile wordnik` in the command. If this looks all good, make sure you actually [[created the function|Deployment#setting-up-aws-lambda]].

