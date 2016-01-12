```yaml
{
    metadata: 
        {
        searchAPI: str  # e.g. "bing search", "diffbot"
        source: str  # eg. "Wall Street Journal"
        documentTitle: str
        crawlDate: datetime  # ISO8601
        documentId: str  # hash from URL
        }
    pub_date: datetime  # ISO8601
    author: str
    exampleType: str  # e.g. "frd", "exemplar", "opinionary"
    rating: float  # Quality of FRD
    url: str  # e.g. "http://www.gutenberg.org/ebooks/19031", 
    word: str  # Original search term, eg. "mustard"
    wordVariants: dict  # Includes all variants found across all documents and their frequencies, e.g. {"Mustard": 0.9, "Moustard": 0.1},
    text: str  # sentence containing the definition, e.g. "of mustard flour, and 1-1/2 lbs. of wheaten flour, made into a stiff paste, with the requisite quantity of water, in which the bay-salt is previously dissolved, forms the so-called _genuine Durham mustard_, sold in pots.",
    frd_rating: float  # Probability of an FRD (different from `rating`)
    exampleId: int  # hash of text
}
```