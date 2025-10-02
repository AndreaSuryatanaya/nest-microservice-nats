# View all running services

docker-compose ps

# View logs from all services

docker-compose logs

# View logs from specific service

docker-compose logs api_gateway
docker-compose logs users_microservice
docker-compose logs payments_microservice

# Stop all services

docker-compose down

# Start all services

docker-compose up -d

# Rebuild and restart a specific service

docker-compose up --build -d [service_name]
