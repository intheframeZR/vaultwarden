# Vaultwarden Example Configuration
---
This Repo shows a Docker Compose configuration for Vaultwarden.

For security purposes I encrypted all secrets with SOPS using age keys.

## Getting Started

### Prerequisites
- A server with Docker and Docker Compose
- Reverse-Proxy
- TLS/SSL Certificate (Vaultwarden requires HTTPS)

### Setup
1. **Folder Structure**
I personally like to use the /srv/ folder on Linux systems so I deployed vaultwarden under: /srv/vaultwarden.
Clone the git repo or create the necessary folder structure and files.


2. **Create Admin Token and DB Secrets**
Vaultwarden wants passwords to be hashed. You can put the admin token in raw text put it is recommended to use argon2 for hashing
```bash
echo -n "password" | argon2 "$(openssl rand -base64 32)" -id -e -k 65540 -t 3 -p 4
```
In the .env file deploy your secrets.


3. **Start Vaultwarden**
```bash
   docker compose up -d
```

6. **Access the dashboard** at `https://your-domain.example/#/dashboard/` or the **Admin-Page** at `https://your-domain.example/admin`



## Env Vars

```bash
# Global Vars
DOMAIN="https://vaultwarden.it-azforplay.dev"
DOMAIN_TRAEFIK=vaultwarden.it-azforplay.dev

## Authentication
MYSQL_ROOT_PASSWORD=XXX
MYSQL_DATABASE=XXX
MYSQL_USER=XXX
MYSQL_PASSWORD=XXX

# Vars Database

VW_DB_IMAGE=mariadb:12.3.2-ubi10
VW_DB_NAME=vaultwarden-db


# Vaultwarden Vars
VW_IMAGE=vaultwarden/server:1.36.0
VW_NAME=vaultwarden-01

ADMIN_TOKEN="XXX"

```


