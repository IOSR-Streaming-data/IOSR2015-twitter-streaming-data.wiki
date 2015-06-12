# HTTP Api of Twitter Streaming Data

## 1. Goals
HTTP Api provides access to data stored in project database: TFiDF statistics of tweets.

## 2. Api description
as mentioned in project vision [look](https://github.com/IOSR-Streaming-data/IOSR2015-twitter-streaming-data/wiki/Vision#use-cases) project has two use cases:

1. counting TF-IDF statistic on full collected dataset and shared to users by REST services
2. counting TF-IDF statistic on note provided by user.

so api tries to expose edpoints for those use cases:

### 2.1. Getting statistics of word per each document from database
**/tfidf/$WORD/** 
returns data in json format as below:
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

### 2.2. Getting statistics of word in concrete document
**/tfidf/$WORD/$DOCUMENTID**
returns data in json format as below:
```js
{
    "doc": 5,
    "term": "ala",
    "tfidf": 0.349754
}
```

## 3. Repository
can be found [here](https://github.com/IOSR-Streaming-data/IOSR2015-twitter-streaming-data-client).


## 4. Compiling/Running
Project is managed by SBT (project management tool analoguous to maven). 
So all dependencies and tasks are described in build.sbt which is project definition file.

### 4.1. Compiling
Simple install sbt, go to project folder and execute `sbt compile` command.
### 4.2. Running
Go to project folder and execute `sbt run` command to start application.