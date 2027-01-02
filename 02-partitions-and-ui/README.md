y 3 (Practical 2): Partitions, Message Keys, Consumer Groups & Kafka UI

### Hands-on lab running on the single-node **Apache Kafka 4.4.0 (KRaft)** EC2 instance from Day 2.

**What this lab proves:**
1. How a topic splits messages across multiple partitions.
2. How **message keys** guarantee ordering within a partition.
3. How **consumer groups** divide partitions, handle idle consumers, and rebalance automatically when a consumer crashes.
4. How independent consumer groups read the same events and how **consumer lag** behaves.
5. How to inspect all of this visually using **Kafbat Kafka UI** over an SSH tunnel.

---

## Prerequisites

Connect to your `kafka-lab` EC2 instance with **local port forwarding** for port `8080` (for Kafka UI):

```bash
ssh -i kafka-key.pem -L 8080:localhost:8080 ubuntu@<EC2_PUBLIC_IP>
```

Verify Kafka is running:

```bash
sudo systemctl status kafka --no-pager
```

---

## 1. Set Up Kafbat Kafka UI (Visual Dashboard)

Install Docker (if not already installed on the EC2 instance) and run **Kafbat Kafka UI** connected to your local broker:

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo usermod -aG docker ubuntu
newgrp docker

docker run -d \
  --name kafka-ui \
  --network host \
  -e DYNAMIC_CONFIG_ENABLED=true \
  -e KAFKA_CLUSTERS_0_NAME=ec2-kraft-lab \
  -e KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS=localhost:9092 \
  ghcr.io/kafbat/kafka-ui:latest
```

Open **`http://localhost:8080`** in your local browser. You should see the `ec2-kraft-lab` cluster online with 1 broker.

> 🔒 **Security note:** Because we used `ssh -L 8080:localhost:8080`, port `8080` stays closed in your AWS Security Group—only your SSH session can reach the UI.

---

## 2. Create a 3-Partition Topic

```bash
cd /opt/kafka

bin/kafka-topics.sh --bootstrap-server localhost:9092 \
  --create --topic orders-v2 \
  --partitions 3 \
  --replication-factor 1

bin/kafka-topics.sh --bootstrap-server localhost:9092 \
  --describe --topic orders-v2
```

You should see `Partition: 0`, `Partition: 1`, and `Partition: 2` listed (and visible under **Topics → orders-v2** in Kafka UI).

---

## 3. Produce Keyed Messages (Deterministic Partition Routing)

Start a producer that accepts `key:value` pairs:

```bash
bin/kafka-console-producer.sh --bootstrap-server localhost:9092 \
  --topic orders-v2 \
  --property parse.key=true \
  --property key.separator=:
```

Paste these messages one by one (then press `Ctrl+C` when done):

```text
cust-1:order-101-placed
cust-2:order-102-placed
cust-3:order-103-placed
cust-1:order-101-paid
cust-2:order-102-paid
cust-1:order-101-shipped
cust-3:order-103-paid
```

Read them back with partition, offset, and key printed:

```bash
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic orders-v2 \
  --from-beginning \
  --property print.partition=true \
  --property print.offset=true \
  --property print.key=true \
  --property key.separator=" | "
```

**What to observe:** Every message with key `cust-1` landed in the **exact same partition** in order (`placed → paid → shipped`), even though the topic has 3 partitions. Check **Topics → orders-v2 → Messages** in Kafka UI to see the same breakdown visually.

---

## 4. Consumer Groups & Live Rebalancing

Open **4 split terminal panes** (SSH into the same EC2 instance in each).

- **Pane 1, Pane 2, and Pane 3** — start 3 consumers in the same group (`payment-group`):
  ```bash
  /opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 \
    --topic orders-v2 \
    --group payment-group \
    --property print.partition=true \
    --property print.key=true
  ```
- **Pane 4** — start a keyed producer:
  ```bash
  /opt/kafka/bin/kafka-console-producer.sh --bootstrap-server localhost:9092 \
    --topic orders-v2 \
    --property parse.key=true \
    --property key.separator=:
  ```

### Experiments to Run

1. **1-to-1 Partition Split:** Send `cust-1:msg1`, `cust-2:msg2`, `cust-3:msg3`, `cust-4:msg4` from Pane 4. Notice each consumer pane only receives messages for its assigned partition.
2. **Idle 4th Consumer:** Open one more terminal and join `payment-group`. Since `orders-v2` only has **3 partitions**, the 4th consumer receives **zero messages** (it sits idle as a standby).
3. **Live Failover / Rebalance:** Press `Ctrl+C` in Pane 1 to kill one active consumer. Send more messages for that partition's key—Kafka automatically reassigns the dropped partition to one of the surviving consumers within seconds.

---

## 5. Independent Groups & Consumer Lag

Now create a second, completely independent consumer group (`analytics-group`):

```bash
/opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic orders-v2 \
  --group analytics-group \
  --from-beginning \
  --property print.partition=true \
  --property print.offset=true \
  --property print.key=true
```

1. Notice `analytics-group` reads **all historical messages** from offset `0`, even though `payment-group` already consumed them.
2. Press `Ctrl+C` to **stop** `analytics-group`.
3. Produce **5 new messages** from your producer pane.
4. Inspect the consumer group offsets and **LAG**:
   ```bash
   /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
     --describe --group analytics-group
   ```
   Look at the `CURRENT-OFFSET`, `LOG-END-OFFSET`, and `LAG` columns (and open **Consumers → analytics-group** in Kafka UI to see the live lag counter).
5. Restart `analytics-group` **without** `--from-beginning`. It resumes right where it left off, processes only the 5 missed messages, and `LAG` drops back to `0`.

---

## Cleanup

When you finish Day 3:

```bash
docker rm -f kafka-ui
```

Stop or terminate your EC2 instance in the AWS Console if you aren't moving straight into Day 4.

---

[← Previous: Day 2 — Install Kafka on AWS EC2](../01-installation/README.md) | [Back to Main README](../README.md)
