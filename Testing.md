To run tests locally, use the `local_handler`. This will simulate a lambda function watching a bucket, but instead it watches a folder in which messages will be written. Be sure to use the `--conf def` argument to disable writing to S3 and write to the local folder `local_bucket` instead.

```sh
python lambda_simulator.py --config dev
```

Now, open a new terminal window and add a new word to the pipeline:

```sh
python add.py brainfart --config dev
```

You can see in the first window how the task gets processed. Results will be saved into `local_result_bucket`. You can also use `add.py` to add a word to the actual pipeline.