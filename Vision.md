# Agenda

In this document we would like to present vision of our project, uses cases and architecture as well as main goals of this project.

# Overview

We would like to create a fully distributed streaming data application. Our main goal is to provide users of our project prospect of using machine learning algorithms on data from big data repositories. In our project we would like to show how to compute TF-IDF statistic using [Twitter Streaming API](https://dev.twitter.com/streaming/overview). To achieve this goal we use following technologies:
* Scala
* Akka*
* Apache Kafka*
* Apache Spark
* Apache Cassandra
* Amazon Elastic Cloud 2
* Spray

\* - not integrated yes into the project

Project is inspired by Helena Edelson's [webinar](http://www.datastax.com/dev/blog/streaming-big-data-with-spark-spark-streaming-kafka-cassandra-and-akka).

Please note that this project has research and development nature and some parts of this project may not working properly if you use different version of some tools. Moreover, some parts may be not tested properly and not working with expected results. Those technologies are very young and there are not as many literature about that as about Java technologies so this use case may be interesting.

# Use cases

Main goal of this project is to compute TD-IDF statistic on Twitter's data using fully distributed approach and achievements of scala's streaming data tools.

We can consider two use cases from user perspective such as:
- counting TF-IDF statistic on full collected dataset and shared to users by REST services,
- counting TF-IDF statistic on note provided by user.

# Architecture

At this moment our architecture is similar to the one described by Helena Edelson in she's webinar.

![Diagram](https://raw.githubusercontent.com/IOSR-Streaming-data/IOSR2015-twitter-streaming-data/master/diagrams/diagram.png)

# Management

For improving project management purposes we use:
* Gitter.im - chat integrated with Github at https://gitter.im/IOSR-Streaming-data/IOSR2015-twitter-streaming-data
* Huboard.com - Kanban board at https://huboard.com/IOSR-Streaming-data/IOSR2015-twitter-streaming-data
* Travis - ![https://travis-ci.org/IOSR-Streaming-data/IOSR2015-twitter-streaming-data](https://travis-ci.org/IOSR-Streaming-data/IOSR2015-twitter-streaming-data.svg)