# Submitting words via the API

You can add new words to the pipeline by making a `POST` request to `https://e4h0w58fde.execute-api.us-east-1.amazonaws.com/prod/detect`. 

### Authentication

You need to authenticate yourself with your API key, which should be present in the header as `x-api-key`.

### API Parameters

| Parameter | Type | Note |
|-----------|------|------|
| `word`        | string         | Word to search for |
| `sentence`    | string         | Full sentence that contains the word |
| `url`         | URL            | Source for the sentence, required if `sentence` is present |
| `user`        | string         | _Optional_, indicate user name|
| `title`       | string         | _Optional_, title of document|
| `author`      | string         | _Optional_, author of document|
| `pub_date`    | ISO8601 date   | _Optional_, publication date of document|
| `crawl_date`  | ISO8601 date   | _Optional_, date the document was retrieved|

## Searching for words

To crawl the web for definitions, provide a `term` parameter with the request. The term will then get queued up and run through the remaining stages of the pipeline. 

## Skipping the search stage

If you already have a sentence containing the word, you can skip the search page by adding a `sentence` and `url` parameter to the request:


ISO8601 strings are of the form `2016-05-20` or `2016-05-20T15:30:15`.

## Example


```python
import requests
r = requests.post(
    url = "https://e4h0w58fde.execute-api.us-east-1.amazonaws.com/prod/detect", 
    headers = {'x-api-key': 'your_api_key'},
    json = {
        "term": "vichy republican",
        "sentence": "So when Geo, Will uses the term 'Vichy Republican' he is referring to those conservatives that are collaborating with the GOP 'establishment'.",
        "url": "https://lobotero.com/2016/03/22/vichy-republican/",
        # Optional parameters:
        "pub_date": "2016-03-22",
        "author": "Lobotero",
        "title": "“Vichy” Republican?",
        "user": "maebert",
        "crawl_date": "2016-06-02T21:59:34"
    }
)
```

The result will be a JSON object containing, amongst others, the `frd_likelihood`:


```json
{
  "word": "vichy republican", 
  "author": "Lobotero", 
  "url": "https://lobotero.com/2016/03/22/vichy-republican/", 
  "text": "So when Geo, Will uses the term 'Vichy Republican' he is referring to those conservatives that are collaborating with the GOP 'establishment'.", 
  "exampleType": "frd", 
  "score": 1, 
  "wordVariants": [], 
  "exampleId": 2778632621, 
  "pub_date": "2016-03-22", 
  "frd_rating": 1, 
  "metadata": {
    "searchAPI": null, 
    "user": "maebert",
    "documentTitle": "“Vichy” Republican?", 
    "source": "Lobotero", 
    "crawlDate": "2016-06-02T21:59:34", 
    "readability": null, 
    "documentId": 3624324872
  }
}
```

Apart from the returning the immediate result, the sentence will also be indexed on ElasticSearch and stored on S3 as usual.