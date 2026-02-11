
# n8n Queue Mode Deployment

This repository contains a high-performance, scalable deployment of **n8n** using Docker Compose. This configuration utilizes **Queue Mode**, offloading heavy workflow executions from the main instance to dedicated workers via Redis.

## 🏗️ Architecture

- **n8n Main**: Handles the UI, workflow editing, and orchestration.
- **n8n Worker**: Executes the actual workflow tasks.
- **PostgreSQL 15**: Persistent storage for workflows and execution data.
- **Redis 6**: The message broker that manages the execution queue.

## 🚀 Getting Started

### 1. Prepare Environment
Create a `.env` file in the root directory and paste the following configuration:

```env
# Network Configuration
NETWORK_NAME=n8network
NETWORK_EXTERNAL=false

# Security & Database
POSTGRES_PASSWORD=123456789
N8N_ENCRYPTION_KEY=abcdefghijklmnopqrstuvyxz1234567890

# Access
WEBHOOK_URL=http://localhost
N8N_PORT=5678

```

### 2. Prepare Directories

Ensure the persistence directories exist for Docker to mount:

```bash
mkdir n8n_data postgres_data

```

### 3. Deploy

Run the stack using Docker Compose:

```bash
docker-compose up -d

```

---

## ⚙️ Configuration Details

### Required Variables

| Variable | Description |
| --- | --- |
| `N8N_ENCRYPTION_KEY` | Used to encrypt credentials. **Do not change this after setup.** |
| `POSTGRES_PASSWORD` | Password for the PostgreSQL database. |
| `WEBHOOK_URL` | The primary URL for n8n (used for webhook callbacks). |

### Optional Variables

| Variable | Default | Description |
| --- | --- | --- |
| `N8N_PORT` | `5678` | The host port for the n8n web interface. |
| `NETWORK_NAME` | `n8network` | Name of the internal Docker network. |
| `GENERIC_TIMEZONE` | `UTC` | The timezone for the n8n instance (e.g., `America/Sao_Paulo`). |
| `N8N_LOG_LEVEL` | `info` | Logging verbosity (`debug`, `info`, `warn`, `error`). |

---

## ⚖️ Scaling

To handle a higher volume of concurrent executions, you can scale the number of worker containers without downtime:

```bash
docker-compose up -d --scale n8n-worker=3

```

## 💾 Backup & Persistence

* **Workflows/Credentials:** Stored in the `postgres` volume (`./postgres_data`).
* **Binary Data/Files:** Stored in the `n8n` volume (`./n8n_data`).

Make sure to back up both local directories regularly.

## 📄 Official Docs 
For more details:
https://docs.n8n.io/hosting/