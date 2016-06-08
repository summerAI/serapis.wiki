# Submitting words via the API

You can add new words to the pipeline by making a `POST` request to `https://e4h0w58fde.execute-api.us-east-1.amazonaws.com/prod/detect`. You need to authenticate yourself with your API key, which should be present in the header as `x-api-key`.

## Searching for words

To crawl the web for definitions, provide a `term` parameter with the request. The term will then get queued up and run through the remaining stages of the pipeline. 

## Skipping the search stage

If you already have a sentence containing the word, you can skip the search page by adding a `sentence` parameter to the request, and optionally, an `url` parameter to indicate the source.

## Example


```python
import requests
r = requests.post(
    url = "https://e4h0w58fde.execute-api.us-east-1.amazonaws.com/prod/detect", 
    headers = {'x-api-key': 'your_api_key'},
    json = {
        "term": "vichy republican",
        "sentence": "So when Geo, Will uses the term 'Vichy Republican' he is referring to those conservatives that are collaborating with the GOP 'establishment'.",
        "url": "https://lobotero.com/2016/03/22/vichy-republican/"
    }
)
```

The result will be a JSON object containing, amongst others, the `frd_likelihood`:


```json
{
  "hashslug": "vichy-republican:de33b7", 
  "word": "vichy republican", 
  "urls": [
    {
      "url": "https://lobotero.com/2016/03/22/vichy-republican/", 
      "source": "Lobotero", 
      "variants": [
        "Vichy Republican"
      ], 
      "sentences": [
        {
          "model_creation_date": "20160229231338", 
          "frd": 1, 
          "s": "So when Geo, Will uses the term 'Vichy Republican' he is referring to those conservatives that are collaborating with the GOP 'establishment'.", 
          "pos_tags": "So/RB when/WRB Geo/NNP ,/, Will/NNP uses/VBZ the/DT term/NN '_TERM_/POS '/POS he/PRP is/VBZ referring/VBG to/TO those/DT conservatives/NNS that/WDT are/VBP collaborating/VBG with/IN the/DT GOP/NNP 'establishment/NNP '/POS ./.", 
          "patterns": [
            "KO11", 
            "KO25"
          ], 
          "s_clean": "So when Geo, Will uses the term '_TERM_' he is referring to those conservatives that are collaborating with the GOP 'establishment'.", 
          "frd_likelihood": 0.9933
        }
      ], 
      "readability_score": null
    }
  ]
}
```

Apart from the returning the immediate result, the sentence will also be indexed on ElasticSearch and stored on S3 as usual.