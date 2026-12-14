
# Node.js Todo Application with MySQL using Docker Compose

## Project Overview

This project demonstrates how to containerize and deploy a Node.js Todo application with a MySQL database using Docker Compose.

Docker Compose manages multiple containers through a single `compose.yaml` file, making it easier to configure, start, and manage the application and database services.

## Architecture

```text
             User / Web Browser
                     |
                     |
                  Port 3000
                     |
                     v
             +------------------+
             |    Node.js App   |
             |    Container     |
             |      con1        |
             +------------------+
                     |
                     |
               Docker Network
                     |
                     v
             +------------------+
             |     MySQL 8.0    |
             |    Container     |
             |      con2        |
             +------------------+
                     |
                     v
             +------------------+
             |   Docker Volume  |
             | todo-mysql-data  |
             +------------------+
```

## Technologies Used

- AWS EC2
- Ubuntu Linux
- Docker
- Docker Compose
- Node.js 24 Alpine
- MySQL 8.0
- JavaScript
- Git and GitHub

## Project Structure

```text
getting-started/
│
├── compose.yaml
│
├── src/
│   ├── index.js
│   └── persistence/
│       ├── index.js
│       └── mysql.js
│
├── package.json
│
└── Other application files
```

## Docker Compose Implementation

The project uses two services:

### 1. App Service (Node.js)

- Uses the `node:24-alpine` image.
- Runs the Node.js Todo application.
- Installs dependencies using `npm install`.
- Starts the application using `npm run dev`.
- Maps host port `3000` to container port `3000`.
- Uses `/app` as the working directory.
- Mounts the project directory into the container.
- Connects to MySQL using environment variables.

### 2. MySQL Service

- Uses the `mysql:8.0` image.
- Creates the `todos` database.
- Configures MySQL root credentials.
- Uses a named Docker volume for persistent storage.
- Includes a health check to monitor database availability.

## Key Docker Concepts Implemented

### 1. Multi-Container Architecture

Used Docker Compose to manage the Node.js application and MySQL database as separate containers.

### 2. Docker Networking

Docker Compose automatically creates a default network for the project.

The Node.js application connects to MySQL using its service name:

```yaml
MYSQL_HOST: mysql
```

Docker's internal DNS resolves the service name `mysql` to the MySQL container's IP address.

### 3. Environment Variables

Configured database connection details using environment variables:

```yaml
environment:
  MYSQL_HOST: mysql
  MYSQL_USER: root
  MYSQL_PASSWORD: secret
  MYSQL_DB: todos
```

### 4. Persistent Storage

Implemented a named Docker volume:

```yaml
volumes:
  - todo-mysql-data:/var/lib/mysql
```

This allows database files to persist even after containers are removed and recreated.

### 5. Health Checks

Configured a MySQL health check using `mysqladmin ping` to verify database availability.

```yaml
healthcheck:
  test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-uroot", "-psecret"]
  interval: 5s
  timeout: 5s
  retries: 10
  start_period: 30s
```

### 6. Service Dependencies

Used `depends_on` with `condition: service_healthy` to make the application wait for MySQL to pass its health check before starting.

## Deployment Steps

### Step 1: Clone the Repository

```bash
git clone <YOUR-GITHUB-REPOSITORY-URL>
cd getting-started
```

### Step 2: Start Containers

```bash
docker compose up -d
```

To recreate containers:

```bash
docker compose up -d --force-recreate
```

### Step 3: Verify Containers

```bash
docker compose ps
```

### Step 4: Check Application Logs

```bash
docker compose logs -f app
```

### Step 5: Check MySQL Logs

```bash
docker compose logs -f mysql
```

### Step 6: Access the Application

Open the following URL in your browser:

```text
http://<EC2-PUBLIC-IP>:3000
```

**Note:** Allow inbound TCP port `3000` in the EC2 Security Group.

## MySQL Database Management

Enter the MySQL container:

```bash
docker exec -it con2 bash
```

Connect to MySQL:

```bash
mysql -u root -p
```

Select the database:

```sql
USE todos;
```

Display tables:

```sql
SHOW TABLES;
```

## Useful Docker Compose Commands

| Command | Description |
|---|---|
| `docker compose up -d` | Start services in background |
| `docker compose down` | Stop and remove containers and network |
| `docker compose ps` | Check container status |
| `docker compose logs -f` | View live logs |
| `docker compose restart` | Restart services |
| `docker compose pull` | Pull updated images |
| `docker compose down -v` | Remove containers, network, and volumes |

**Important:** `docker compose down -v` deletes the named volume and its stored database data.

## Troubleshooting

### MySQL Authentication Error

Encountered a MySQL authentication issue related to `caching_sha2_password` and RSA public-key retrieval.

Resolved the lab connection issue by adding the following option to the MySQL connection pool configuration:

```javascript
allowPublicKeyRetrieval: true
```

For production environments, TLS or a trusted server public key is recommended instead.

### Application Connectivity

Verified application availability locally using:

```bash
curl -I http://localhost:3000
```

Received:

```text
HTTP/1.1 200 OK
X-Powered-By: Express
```

This confirmed that the Express application was responding successfully on the EC2 instance.

## Key Learnings

- Containerizing Node.js and MySQL applications.
- Managing multiple containers using Docker Compose.
- Understanding Docker networking and service-name DNS.
- Configuring environment variables.
- Implementing persistent storage using Docker named volumes.
- Configuring MySQL health checks.
- Managing service dependencies and startup order.
- Troubleshooting MySQL authentication errors.
- Deploying containerized applications on AWS EC2.

## Future Improvements

- Configure Nginx as a reverse proxy.
- Implement HTTPS using SSL/TLS.
- Use Docker secrets for sensitive credentials.
- Implement CI/CD using GitHub Actions.
- Deploy the application using AWS ECS.

---

## Author

**Shubham Dixit**

GitHub: [shubhamdixit765](https://github.com/shubhamdixit765)
