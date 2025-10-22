# Kubernetes ELK Stack on K3s

A comprehensive guide for deploying a production-ready ELK (Elasticsearch, Logstash, Kibana) stack on a lightweight Kubernetes cluster using K3s.

> This setup is optimized for development and testing environments.

## ✨ Features

- 🚀 Single-node K3s Kubernetes cluster
- 🔍 Full ELK Stack deployment (Elasticsearch, Logstash, Kibana)
- 📊 Filebeat and Metricbeat for log and metric collection
- 🔄 Helm-based deployment for easy management
- 🔒 Secure configuration with proper namespacing
- ⚡ Optimized for development environments

## 📋 Prerequisites

- Linux-based system (Ubuntu/Debian recommended)
- Minimum 8GB RAM (16GB recommended)
- Minimum 4 CPU cores
- At least 50GB free disk space
- Docker installed
- Sudo privileges

## 🚀 Quick Start

1. **Install K3s**

   ```bash
   curl -sfL https://get.k3s.io | sh -
   ```

2. **Set up kubectl**

   ```bash
   mkdir -p ~/.kube
   sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
   sudo chown $USER:$USER ~/.kube/config
   echo 'export KUBECONFIG="$HOME/.kube/config"' >> ~/.bashrc
   source ~/.bashrc
   ```

3. **Install Helm**

   ```bash
   curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
   ```

4. **Deploy ELK Stack**

   ```bash
   # Add Elastic Helm repository
   helm repo add elastic https://helm.elastic.co
   helm repo update
   
   # Install ECK Operator
   helm install elastic-operator elastic/eck-operator -n elastic-system --create-namespace
   
   # Create namespace
   kubectl create namespace elastic
   
   # Deploy components (see detailed sections below)
   ```

## 📚 Table of Contents

- [Installation](#installation)
- [Configuration](#configuration)
  - [Kubectl Setup](#kubectl-setup)
  - [Helm Setup](#helm-setup)
  - [Verification](#verification)
- [Proxy Configuration](#proxy-optional)
- [Testing with Nginx](#testing-with-nginx-optional)
- [Elastic Stack](#elastic-stack)
  - [Install](#install)
  - [Kibana UI](#kibana-ui)
- [Elastic Stack Deployment Step by Step](#-elastic-stack-deployment-step-by-step)
  - [1. Prerequisites](#1-prerequisites)
  - [2. Install ECK Operator](#2-install-eck-operator)
  - [3. Create Project Structure](#3-create-project-structure)
  - [4. Create Elastic Namespace](#4-create-elastic-namespace)
  - [5. Install Components](#5-install-components)
    - [1. Elasticsearch](#1-elasticsearch)
    - [2. Kibana](#2-kibana)
    - [3. Logstash](#3-logstash)
    - [4. Filebeat](#4-filebeat)
    - [5. Metricbeat](#5-metricbeat)
    - [Read Pod status](#read-pod-status)
    - [Kibana UI](#kibana-ui)
- [Dev Tools (Optional)](#dev-tools-optional)

## 🛠️ Installation

## Installation

Install K3s (a lightweight Kubernetes distribution):

```bash
curl -sfL https://get.k3s.io | sh -
```

## Configuration

### Kubectl Setup

Set up kubectl to interact with your K3s cluster:

```bash
# Create .kube directory if it doesn't exist
mkdir -p ~/.kube

# Copy K3s kubeconfig to user's home directory
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config

# Set proper permissions
sudo chown $USER:$USER ~/.kube/config

# Add KUBECONFIG to your shell profile (if not already present)
echo 'export KUBECONFIG="$HOME/.kube/config"' >> ~/.bashrc
source ~/.bashrc  # Apply changes to current session
```

### Verification

Verify your K3s installation:

```bash
# Check cluster nodes
kubectl get nodes

# Check system pods in all namespaces
kubectl get pods -A

# Check cluster information
kubectl cluster-info
```

### Helm Setup

Install Helm (Kubernetes package manager):

```bash
# Install Helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Verify installation
helm version
```

### Proxy (Optional)

#### K3S Proxy

```bash
sudo mkdir -p /etc/systemd/system/k3s.service.d

sudo tee /etc/systemd/system/k3s.service.d/proxy.conf <<EOF
[Service]
Environment="HTTP_PROXY=http://USERNAME:PASSWORD@PROXY-IP:PROXY-PORT"
Environment="HTTPS_PROXY=http://USERNAME:PASSWORD@PROXY-IP:PROXY-PORT"
Environment="NO_PROXY=localhost,127.0.0.1,10.0.0.0/8,192.168.0.0/16,.svc,.cluster.local"
EOF

sudo systemctl daemon-reexec
sudo systemctl daemon-reload
sudo systemctl restart k3s
```

## Testing with Nginx (Optional)

Deploy a test Nginx server using Helm:

```bash
# Add Bitnami Helm repository
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# Install Nginx chart
helm install test-nginx bitnami/nginx

# Monitor pod status
kubectl get pods -w

# Expose Nginx on NodePort
helm upgrade --install test-nginx bitnami/nginx \
  --set service.type=NodePort \
  --set service.nodePorts.http=30080

# Get service details
kubectl get svc test-nginx

# Access Nginx (replace IP with your node's IP)
# http://node-ip:30080/
```

## Elastic Stack

### Install

```bash
# Add Elastic Helm repository and install the ECK Operator:
helm repo add elastic https://helm.elastic.co
helm repo update
helm install elastic-operator elastic/eck-operator -n elastic-system --create-namespace

# Namespace creating
kubectl create namespace elastic

# Install Elasticsearch
helm upgrade --install elasticsearch elastic/elasticsearch -f ./elasticsearch/values.yaml -n elastic
# Wait util it will being ready
kubectl get pods --namespace=elastic -l app=elasticsearch-master -w

# Install Kibana
helm upgrade --install kibana elastic/kibana -f ./kibana/values.yaml -n elastic
# Wait util it will being ready
kubectl get pods --namespace=elastic -l release=kibana -w

# Install Logstash
helm upgrade --install logstash elastic/logstash -f ./logstash/values.yaml -n elastic
# Wait util it will being ready
kubectl get pods --namespace=elastic -l app=logstash-logstash -w

# Install Filebeat
helm upgrade --install filebeat elastic/filebeat -f ./filebeat/values.yaml -n elastic
# Wait util it will being ready
kubectl get pods --namespace=elastic -l app=filebeat-filebeat -w

# Install Metricbeat
helm upgrade --install metricbeat elastic/metricbeat -f ./metricbeat/values.yaml -n elastic
# Wait util it will being ready
kubectl get pods --namespace=elastic -l app=metricbeat-metricbeat -w

# Finished!
# Read Pod's status
kubectl get pods -n elastic
```

### Kibana-UI

- URL: <http://node-ip:30009>
- Username: "elastic"
- Retrieve password :

```bash
PASSWORD=$(kubectl get secret elk-es-elastic-user -o=jsonpath='{.data.elastic}' | base64 --decode)
echo "Elastic password: $PASSWORD"
```

## 🐘 Elastic Stack Deployment (Step by Step)

### 1. Prerequisites

Ensure you have completed the following:

- K3s cluster is running
- kubectl is configured
- Helm is installed
- Helm repositories are added and updated

### 2. Install ECK Operator

The Elastic Cloud on Kubernetes (ECK) Operator extends Kubernetes with orchestration capabilities for Elasticsearch, Kibana, APM Server, and more.

```bash
# Add Elastic Helm repository if not already added
helm repo add elastic https://helm.elastic.co
helm repo update

# Install ECK Operator
helm install elastic-operator elastic/eck-operator \
  -n elastic-system \
  --create-namespace \
  --set installCRDs=true
```

### 3. Create Project Structure

Organize your ELK configuration files with this structure:

```tree
kubernates-elk-setup/
├── elasticsearch/
│   └── values.yaml
├── kibana/
│   └── values.yaml
├── logstash/
│   └── values.yaml
├── filebeat/
│   └── values.yaml
└── metricbeat/
    └── values.yaml
```

Create the directory structure and download default values:

```bash
# Create project directory
mkdir -p kubernates-elk-setup && cd kubernates-elk-setup

# Create component directories
mkdir -p {elasticsearch,kibana,logstash,filebeat,metricbeat}

# Download default values
for component in elasticsearch kibana logstash filebeat metricbeat; do
  helm show values elastic/$component > $component/values.yaml
done
```

### 4. Create Elastic Namespace

Create a dedicated namespace for Elastic Stack components:

```bash
kubectl create namespace elastic
```

### 5. Install Components

#### 1. Elasticsearch

Edit `./elasticsearch/values.yaml`

```yaml
# This
replicas: 3
minimumMasterNodes: 2

# Change to
replicas: 1
minimumMasterNodes: 1
```

Deploy Elasticsearch

```bash
helm upgrade --install elasticsearch elastic/elasticsearch -f ./elasticsearch/values.yaml -n elastic

# 1. Watch all cluster members come up.
#   $ kubectl get pods --namespace=elastic -l app=elasticsearch-master -w
# 2. Retrieve elastic user's password.
#   $ kubectl get secrets --namespace=elastic elasticsearch-master-credentials -ojsonpath='{.data.password}' | base64 -d
# 3. Test cluster health using Helm test.
#   $ helm --namespace=elastic test elasticsearch
```

Wait until it getting ready

```bash
kubectl get pods --namespace=elastic -l app=elasticsearch-master -w
```

#### 2. Kibana

Edit `./kibana/values.yaml`

```yaml
# This
service:
  type: ClusterIP
  loadBalancerIP: ""
  port: 5601
  nodePort: ""

# Change to
service:
  type: NodePort
  loadBalancerIP: ""
  port: 5601
  nodePort: 30009
```

Deploy Kibana

```bash
helm upgrade --install kibana elastic/kibana -f ./kibana/values.yaml -n elastic

# 1. Watch all containers come up.
#   $ kubectl get pods --namespace=elastic -l release=kibana -w
# 2. Retrieve the elastic user's password.
#   $ kubectl get secrets --namespace=elastic elasticsearch-master-credentials -ojsonpath='{.data.password}' | base64 -d
# 3. Retrieve the kibana service account token.
#   $ kubectl get secrets --namespace=elastic kibana-kibana-es-token -ojsonpath='{.data.token}' | base64 -d
```

#### 3. Logstash

Edit `./logstash/values.yaml`

```yaml
# This
logstashConfig: {}

# Change to
logstashConfig:
  logstash.yml: |
    http.host: 0.0.0.0
    xpack.monitoring.enabled: false

# logstashConfig:
#   logstash.yml: |
#     xpack.monitoring.enabled: false
#     elasticsearch.hosts: ["https://elasticsearch-master:9200"]
#     elasticsearch.username: "${ELASTICSEARCH_USERNAME}"
#     elasticsearch.password: "${ELASTICSEARCH_PASSWORD}"
#     elasticsearch.ssl.enabled: true
#     elasticsearch.ssl.certificate_authority: "/usr/share/logstash/certs/ca.crt"
```

```yaml
# This
logstashPipeline: {}

# Change to
logstashPipeline:
  logstash.conf: |
    input {
      beats {
        port => 5044
        tags => ["from_beats"]
      }

      tcp {
        port => 50001
        tags => ["from_tcp", "need-to-be-json-parsed"]
      }

      udp {
        port => 50000
        tags => ["from_udp", "need-to-be-json-parsed"]
      }
    }

    filter {
      if "need-to-be-json-parsed" in [tags] {
        json {
          source => "message"
          target => "" # puts fields at root (like keys_under_root)
          skip_on_invalid_json => true
          add_field => {
            "[@metadata][json_parsed]" => "true"
          }
        }
      }
    }

    output {
      elasticsearch {
        hosts => ["https://elasticsearch-master:9200"]
        user => '${ELASTICSEARCH_USERNAME}'
        cacert => '/usr/share/logstash/config/certs/ca.crt'
        password => '${ELASTICSEARCH_PASSWORD}'
        index => "logstash-%{+YYYY.MM.dd}"
      }
    }
```

```yaml
# This
extraEnvs: []

# Change to
extraEnvs:
  - name: "ELASTICSEARCH_USERNAME"
    valueFrom:
      secretKeyRef:
        name: elasticsearch-master-credentials
        key: username
  - name: "ELASTICSEARCH_PASSWORD"
    valueFrom:
      secretKeyRef:
        name: elasticsearch-master-credentials
        key: password
```

```yaml
# This
secretMounts: []

# Change to
secretMounts:
  - name: elasticsearch-master-certs
    secretName: elasticsearch-master-certs
    path: /usr/share/logstash/config/certs
```

```yaml
# This
extraPorts:
  []

# Change to
extraPorts:
  - name: beats
    containerPort: 5044
    protocol: TCP
  - name: tcp-input
    containerPort: 50001
    protocol: TCP
  - name: udp-input
    containerPort: 50000
    protocol: UDP
```

```yaml
# This
service:
  {}

# Change to
service:
  annotations: {}
  type: NodePort
  loadBalancerIP: ""
  ports:
    - name: beats
      port: 5044
      protocol: TCP
      targetPort: 5044
      nodePort: 30012
    - name: tcp-input
      port: 50001
      protocol: TCP
      targetPort: 50001
      nodePort: 30011
    - name: udp-input
      port: 50000
      protocol: UDP
      targetPort: 50000
      nodePort: 30010
    - name: http
      port: 8080
      protocol: TCP
      targetPort: 8080
```

Deploy logstash

```bash
helm upgrade --install logstash elastic/logstash -f ./logstash/values.yaml -n elastic

# 1. Watch all cluster members come up.
#   $ kubectl get pods --namespace=elastic -l app=logstash-logstash -w
```

#### 4. Filebeat

Deploy File Beat

```bash
helm upgrade --install filebeat elastic/filebeat -f ./filebeat/values.yaml -n elastic

# 1. Watch all containers come up.
#   $ kubectl get pods --namespace=elastic -l app=filebeat-filebeat -w
```

#### 5. Metricbeat

Deploy Metric Beat

```bash
helm upgrade --install metricbeat elastic/metricbeat -f ./metricbeat/values.yaml -n elastic

# 1. Watch all containers come up.
#   $ kubectl get pods --namespace=elastic -l app=metricbeat-metricbeat -w
```

#### Read pod status

```bash
kubectl get pods -n elastic
```

#### Kibana UI

- URL: <http://node-ip:30009>
- Username: "elastic"
- Retrieve password :

```bash
PASSWORD=$(kubectl get secret elk-es-elastic-user -o=jsonpath='{.data.elastic}' | base64 --decode)
echo "Elastic password: $PASSWORD"
```

### Dev Tools (Optional)

<http://node-ip:30009/app/dev_tools#/console>

```bash
GET /_cat/indices

# yellow open logstash-2025.10.22                    bYEYVDzGSeafM-r9EcUbAw 1 1    78 0 137.4kb 137.4kb
# yellow open .ds-metricbeat-8.5.1-2025.10.22-000001 L_yAhKoBRZekHAHj6OGobw 1 1 48971 0  26.2mb  26.2mb
# yellow open .ds-filebeat-8.5.1-2025.10.22-000001   pvrzCbF6QWSrTqEsFqdn2A 1 1  6797 0   4.7mb   4.7mb
```
