# HTTP Api of Twitter Streaming Data

## Goals
HTTP Api provides access to data stored in project database: TFiDF statistics of tweets.

## Api description
api consists two endpoints:

### getting statistics of word per each document from database
**/tfidf/$WORD/** 
returns json as below:
```js
[
    {
        "doc": 0,
        "term": "ala",
        "tfidf": 0.65287
    },
    {
        "doc": 5,
        "term": "ala",
        "tfidf": 0
    }
]
```

### getting statistics of word in concrete document
**/tfidf/$WORD/$DOCUMENTID**
returns json as below:
```js
{
    "doc": 5,
    "term": "ala",
    "tfidf": 0.349754
}
```

## repository
can be found [here](https://github.com/IOSR-Streaming-data/IOSR2015-twitter-streaming-data-client).