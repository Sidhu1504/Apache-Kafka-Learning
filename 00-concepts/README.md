y 1: Apache Kafka — The Basics

*Sidhant Bote | My Learning Notes*

> 📄 **Visual Guide:** Looking for the diagram walkthrough? View or download [`kafka Basics.pdf`](./Kafka%20Basics.pdf) in this folder.

---

## Why I Looked at Kafka

Imagine a shopping app. A customer places one order, and several services need to know about it: **payment**, **inventory**, **email**, and **analytics**. The simplest approach is for the order service to call each one directly. That works with two services, but becomes hard to manage as more are added.

### The Problem with Direct Connections

With 3 senders and 3 receivers, direct links mean $3 \times 3 = 9$ connections. Each one needs its own data format, retries, and error handling:

- If the **email** service is down, the sender has to wait, retry, or risk losing the message.
- If **analytics** is slow, it can slow down checkout.
- Adding a new receiver can mean changing every sender.

---

## What is Apache Kafka?

Apache Kafka is a **distributed event streaming platform**. An event is a record that something happened, such as *"order 101 was placed"*. Kafka lets applications:

- **Publish and subscribe:** Write events and read the ones they need.
- **Store:** Keep events on disk for a set retention period.
- **Process:** Transform streams of events as they arrive.

Kafka was created at LinkedIn, open-sourced in 2011, and became a top-level Apache project in 2012.

### How Kafka Helps

Producers write to Kafka and consumers read from it, so 9 connections become $3 + 3 = 6$. The order service publishes once and moves on. A consumer that was offline can catch up later, as long as the events are still within retention.

-l Guide:** Looking for the diagram walkthrough? View or download [`kafka Basics.pdf`](./kafka%20Basics.pdf) in this folder.--

## The Building Blocks

| Term | Meaning |
| :--- | :--- |
| **Producer** | Application that writes events |
| **Consumer** | Application that reads events |
| **Broker** | A Kafka server |
| **Cluster** | A group of brokers working together |
| **Topic** | A named stream of events, such as `orders` |
| **Partition** | An ordered log; a topic has one or more |
| **Offset** | A message’s position within a partition |
| **Consumer group** | Consumers that share the work of reading a topic |
| **Replication factor** | Number of copies kept of each partition |
| **KRaft** | Kafka’s built-in way of managing cluster metadata; replaced ZooKeeper from Kafka 4.0 |

---

## Partitions and Consumer Groups

Suppose the `orders` topic has **2 partitions**:
- A **payment** group with 2 consumers gets one partition each. A third consumer in that group would sit idle.
- An **analytics** group with 1 consumer reads both partitions, and receives the same events independently of the payment group.

**Two things to remember:**
- Order is guaranteed **only within a partition**, not across the whole topic.
- Messages with the **same key** go to the same partition, as long as the partition count does not change.

---

## Reading Does Not Delete

Kafka keeps a message after it has been read. It is removed or compacted according to the topic’s settings. This means a group can **re-read (replay)** events—for example, after fixing a bug.

---

## Event-Driven Architecture

Instead of telling each service what to do, the order service announces that an order was placed. Each interested service decides how to react. Services become more independent, though results arrive asynchronously and tracing a request takes more effort.

---

## When to Use Kafka

- **Good fit:** Many services need the same events, traffic is high, or you need to replay data.
- **Probably not needed:** Two small services with little traffic, or when the caller needs an immediate synchronous reply.

---

[← Back to Main README](../README.md) | [Next: Day 2 — Install Kafka 4.4.0 on AWS EC2 →](../01-installation/README.md)
