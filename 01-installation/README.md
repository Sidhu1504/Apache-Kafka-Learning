y 2 (Practical 1): Install Apache Kafka 4.4.0 (KRaft) on AWS EC2

Single-node setup for learning. **No ZooKeeper, no TLS, and no authentication**, so Kafka listens on `localhost` only.

---

## 1. Launch the EC2 Instance

Go to **AWS Console → EC2 → Launch instance** and configure the following:

| Setting | Value |
| :--- | :--- |
| **Name** | `kafka-lab` |
| **AMI** | Ubuntu Server 24.04 LTS (`x86_64`) |
| **Instance type** | `t3.medium` (2 vCPU, 4 GB RAM) — *Note: This costs money* |
| **Key pair** | Create `kafka-key` (`.pem`) and download it |
| **Security group** | Inbound SSH (`22`) from **My IP** only. **Do not open `9092`** |
| **Storage** | 20 GB `gp3` |

---

## 2. Connect to the Instance

Run from your local machine:

```bash
chmod 400 kafka-key.pem
ssh -i kafka-key.pem ubuntu@<EC2_PUBLIC_IP>
```

---

## 3. Install Java

```bash
sudo apt update
sudo apt install -y openjdk-21-jdk-headless wget
java -version
```

---

## 4. Download & Verify Kafka 4.4.0

```bash
cd /tmp
wget [https://downloads.apache.org/kafka/4.4.0/kafka_2.13-4.4.0.tgz](https://downloads.apache.org/kafka/4.4.0/kafka_2.13-4.4.0.tgz)
wget [https://downloads.apache.org/kafka/4.4.0/kafka_2.13-4.4.0.tgz.sha512](https://downloads.apache.org/kafka/4.4.0/kafka_2.13-4.4.0.tgz.sha512)

sha512sum kafka_2.13-4.4.0.tgz
cat kafka_2.13-4.4.0.tgz.sha512     # both hashes must match

sudo mkdir -p /opt/kafka /var/lib/kafka
sudo tar -xzf kafka_2.13-4.4.0.tgz -C /opt/kafka --strip-components=1
sudo useradd --system --home-dir /opt/kafka --shell /usr/sbin/nologin kafka
```

---

## 5. Configure KRaft (`server.properties`)

```bash
sudo tee /opt/kafka/config/server.properties > /dev/null <<'EOF'
process.roles=broker,controller
node.id=1
controller.quorum.bootstrap.servers=localhost:9093

listeners=PLAINTEXT://localhost:9092,CONTROLLER://localhost:9093
advertised.listeners=PLAINTEXT://localhost:9092,CONTROLLER://localhost:9093
inter.broker.listener.name=PLAINTEXT
controller.listener.names=CONTROLLER
listener.security.protocol.map=CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT

log.dirs=/var/lib/kafka
num.partitions=1
log.retention.hours=168

offsets.topic.replication.factor=1
transaction.state.log.replication.factor=1
transaction.state.log.min.isr=1
share.coordinator.state.topic.replication.factor=1
share.coordinator.state.topic.min.isr=1
EOF

sudo chown -R kafka:kafka /opt/kafka /var/lib/kafka
```

---

## 6. Format Storage (Run Once)

```bash
CLUSTER_ID=$(/opt/kafka/bin/kafka-storage.sh random-uuid)
sudo -u kafka /opt/kafka/bin/kafka-storage.sh format --standalone \
  -t "$CLUSTER_ID" -c /opt/kafka/config/server.properties
```

---

## 7. Run Kafka as a `systemd` Service

```bash
sudo tee /etc/systemd/system/kafka.service > /dev/null <<'EOF'
[Unit]
Description=Apache Kafka (KRaft)
After=network-online.target
Wants=network-online.target

[Service]
User=kafka
Group=kafka
Environment="KAFKA_HEAP_OPTS=-Xms1G -Xmx1G"
ExecStart=/opt/kafka/bin/kafka-server-start.sh /opt/kafka/config/server.properties
ExecStop=/opt/kafka/bin/kafka-server-stop.sh
Restart=on-failure
SuccessExitStatus=143
LimitNOFILE=100000

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now kafka
sudo systemctl status kafka --no-pager
```

---

## 8. Test Producer & Consumer

```bash
cd /opt/kafka

# Create and describe the topic
bin/kafka-topics.sh --bootstrap-server localhost:9092 --create --topic orders
bin/kafka-topics.sh --bootstrap-server localhost:9092 --describe --topic orders

# Produce messages (type a few lines, then press Ctrl+C)
bin/kafka-console-producer.sh --bootstrap-server localhost:9092 --topic orders

# Consume messages from the beginning (press Ctrl+C to stop)
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic orders --from-beginning
```

---

## Troubleshooting

Check the latest 50 log lines from the Kafka service:

```bash
sudo journalctl -u kafka -n 50 --no-pager
```

---

## When You Finish

> ⚠️ **Billing & Security Reminder:**
> - **Stop or terminate** the instance in the EC2 console when you're done. The 20 GB EBS disk is still billed until you **terminate** it.
> - **Never commit `kafka-key.pem`** to GitHub.

---

[← Previous: Day 1 — Core Concepts](../00-concepts/README.md) | [Back to Main README](../README.md)
