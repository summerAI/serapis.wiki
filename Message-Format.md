All messages should be a subset of the following object:

```yaml
{
  word: str
  urls: [ # list of URL objects
    {
      url: str
      title: str
      author: str
      date: str # ISO8601-formatted
      doc: str # contains the cleaned body of the URL
      features: {
        italic: bool # Does the term occur in emphasis in the document?
        bold: bool
        quotes: bool
        readability: float # Reading score
      }
      sentences: [ # List of sentences mentioning the term
        {
        s: str
        frd: float # likelihood of this sentence being an FRD
        pos_tags: str # Penn Treebank tagged sentence in format 'A/DT _TERM_/JJ culture/NN is/VBZ'
        rating: float
        }
      ]
    }
  ]
}
```

Where `rating` is the ultimate FRD rating.

### String encoding

All strings are expected to be `UTF-8` encoded when the message is saved to S3 or to database, and Unicode strings when within the application. If the application requires strings to be `UTF-8` encoded for some operation, it will be clearly marked in the code, and strings should be decoded back into Unicode as soon as possible.