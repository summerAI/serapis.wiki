Thinking of this as an example for eventual storage of sentences in ES:

    {
        metadata: {
            searchAPI: [e.g. "bing search", "diffbot"],
            sourceTitle: [e.g. "Wall Street Journal"],
            crawlDate: Thu Dec 17 2015 09:39:49 GMT-0800 (PST),
            documentId: 18090397, (maybe? do we care about how many sentences from same document? probably can derive from url)
        },
        pub_date: Thu Dec 17 2015 09:39:49 GMT-0800 (PST),
        author: (this might be hard to get),
        exampleType: ["frd", "exemplar", "opinionary"],
        rating: 4680.776,
        url: "http://www.gutenberg.org/ebooks/19031", 
        word: "mustard",
        wordVariants: ["Mustard"],
        text: "of mustard flour, and 1-1/2 lbs. of wheaten flour, made into a stiff paste, with the requisite quantity of water, in which the bay-salt is previously dissolved, forms the so-called _genuine Durham mustard_, sold in pots.",
        frd_rating: 97.2,
        sentence_type: "FRD",
        exampleId: 1170314147,
        title: "A Treatise on Adulterations of Food, and Culinary Poisons Exhibiting the Fraudulent Sophistications of Bread, Beer, Wine, Spiritous Liquors, Tea, Coffee, Cream, Confectionery, Vinegar, Mustard, Pepper, Cheese, Olive Oil, Pickles, and Other Articles Employed in Domestic Economy"
    }