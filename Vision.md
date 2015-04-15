# Agenda

In this document we would like to present vision of our project, uses cases and architecture as well as main goals of this project.

# Overview

We would like to create a fully distributed streaming data application. Our main goal is to provide users of our project prospect of using machine learning algorithms on data from big data repositories. In our project we would like to show how to compute TF-IDF statistic using [Twitter Streaming API](https://dev.twitter.com/streaming/overview). To achieve this goal we use following technologies:
* Scala
* Akka
* Apache Kafka
* Apache Spark
* Apache Cassandra
* Amazon Elastic Cloud 2

Project is inspired by Helena Edelson [webinar](http://www.datastax.com/dev/blog/streaming-big-data-with-spark-spark-streaming-kafka-cassandra-and-akka).

# Use cases

Main goal of this project is to compute TD-IDF statistic on Twitter's data using fully distributed approach and achievements of scala's streaming data tools.

# Architecture

At this moment our architecture is similar to the one described by Helena Edelson in she's webinar.

![Diagram](https://raw.githubusercontent.com/killrweather/killrweather/master/diagrams/Asynchronous_Fault_Tolerant_Data_Pipeline.png)
