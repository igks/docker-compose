# Multi-Database Docker Setup

This setup provides Docker containers for MongoDB, MySQL, Microsoft SQL Server, and PostgreSQL with convenient management scripts.

## Quick Start

### 1. Initial Setup
```bash
# Clone or create the directory with the compose file
# Make the script executable (Linux/Mac)
chmod +x db-manager.sh

# Initialize directories (optional)
./db-manager.sh init
```

### 2. Start All Databases
```bash
# Linux/Mac
docker-compose up -d

# Or using the management script
./db-manager.sh start all
```

```powershell
# Windows PowerShell
docker-compose up -d

# Or using the management script
.\db-manager.ps1 start all
```

## Database Configuration

| Database | Port | Username | Password | Database Name |
|----------|------|----------|----------|---------------|
| MongoDB | 27017 | admin | password123 | mydb |
| MySQL | 3306 | dbuser | userpassword123 | mydb |
| MSSQL | 1433 | sa | YourStrong@Passw0rd | master |
| PostgreSQL | 5432 | dbuser | userpassword123 | mydb |

## Management Scripts

### Linux/Mac (Bash)
```bash
# Start specific databases
./db-manager.sh start mongodb mysql

# Stop specific databases
./db-manager.sh stop postgres mssql

# Restart databases
./db-manager.sh restart mongodb

# Check status
./db-manager.sh status all

# View logs
./db-manager.sh logs mysql

# Show help
./db-manager.sh
```

### Windows (PowerShell)
```powershell
# Start specific databases
.\db-manager.ps1 start mongodb mysql

# Stop specific databases
.\db-manager.ps1 stop postgres mssql

# Restart databases
.\db-manager.ps1 restart mongodb

# Check status
.\db-manager.ps1 status all

# View logs
.\db-manager.ps1 logs mysql

# Show help
.\db-manager.ps1 -Action help
```

## Connection Examples

### MongoDB
```bash
# MongoDB Shell
mongosh "mongodb://admin:password123@localhost:27017/mydb?authSource=admin"
```

### MySQL
```bash
# MySQL Client
mysql -h localhost -P 3306 -u dbuser -p mydb
# Password: userpassword123
```

### PostgreSQL
```bash
# PostgreSQL Client
psql -h localhost -p 5432 -U dbuser -d mydb
# Password: userpassword123
```

### Microsoft SQL Server
```bash
# Using sqlcmd
sqlcmd -S localhost,1433 -U sa -P "YourStrong@Passw0rd"
```

## Initialization Scripts

You can place initialization scripts in the respective directories:

- `mongo-init/` - JavaScript files for MongoDB
- `mysql-init/` - SQL files for MySQL
- `postgres-init/` - SQL files for PostgreSQL
- `mssql-init/` - SQL files for SQL Server

### Example MySQL initialization script
Create `mysql-init/01-init.sql`:
```sql
USE mydb;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO users (username, email) VALUES 
('john_doe', 'john@example.com'),
('jane_smith', 'jane@example.com');
```

### Example MongoDB initialization script
Create `mongo-init/01-init.js`:
```javascript
db = db.getSiblingDB('mydb');

db.users.insertMany([
    {
        username: "john_doe",
        email: "john@example.com",
        createdAt: new Date()
    },
    {
        username: "jane_smith",
        email: "jane@example.com",
        createdAt: new Date()
    }
]);
```

## Data Persistence

All database data is persisted in Docker volumes:
- `mongodb_data`
- `mysql_data`
- `mssql_data`
- `postgres_data`

## Stopping and Cleanup

### Stop all containers
```bash
docker-compose down
```

### Stop and remove volumes (WARNING: This will delete all data)
```bash
docker-compose down -v
```

### Remove containers and images
```bash
docker-compose down --rmi all -v
```

## Network

All databases are connected to a custom bridge network called `db_network`, allowing them to communicate with each other using their service names.

## Security Notes

⚠️ **Important**: This setup uses default passwords for development purposes. For production use:

1. Change all default passwords
2. Use environment variables or Docker secrets for credentials
3. Implement proper network security
4. Enable SSL/TLS encryption
5. Configure proper firewall rules

## Troubleshooting

### Container won't start
```bash
# Check logs
docker-compose logs [service-name]

# Check container status
docker ps -a
```

### Port conflicts
If you get port binding errors, modify the ports in `docker-compose.yml`:
```yaml
ports:
  - "27018:27017"  # Changed from 27017 to 27018
```

### Memory issues
SQL Server requires at least 2GB of RAM. If you're on a resource-constrained system, consider stopping other databases when running SQL Server.

## Requirements

- Docker
- Docker Compose
- At least 4GB RAM (recommended 8GB for all databases)
- Available ports: 27017, 3306, 1433, 5432