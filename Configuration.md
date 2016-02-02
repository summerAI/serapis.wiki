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
   pip install -r requirements-dev.txt
   ```

4. Create a file called `serapis/config/credentials.yaml` and add your [Diffbot](http://www.diffbot.com) API key to this file:
   
   ```yaml
   diffbot: ...
   ```
   
  If you want to deploy things or test things live, you also need these two lines:

   ```yaml
   aws_access_key: AKIA...
   aws_access_secret: ...
   ```

  Set up buckets on s3:

  ```
  s3.create_bucket(Bucket='wordnik.1m.frd_models')  # for packaged models
  s3.create_bucket(Bucket='ai.summer.1mwords')  # for word json objects
  ```

  Add those bucket names to `default.yaml`:
  ```
  model_s3_bucket: wordnik.1m.frd_models
  bucket: ai.summer.1mwords
  ```

5. Install corpora required by [NLTK](www.nltk.org)
   
   ```sh
   fab install_corpora
   ```

   This will  install them into a folder called `nltk_data/`. You can see in `serapis/config/default.yaml` which corpora will be installed.


6. You can also set the `WORDNIK_CONFIG` environment variable to `dev`:

   ```sh
   export WORDNIK_CONFIG=dev
   ```

   this way you can omit the `--config dev` parameter when [[testing locally|Testing]].

Excellent! You can now [[run a test|Testing]].