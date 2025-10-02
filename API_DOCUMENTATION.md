# 🚀 **NestJS Microservices API Documentation**

## 📋 **Architecture Overview**

This microservice application consists of:

-   **API Gateway** (Port 3001) - Entry point for all client requests
-   **User Microservice** - Handles user management operations
-   **Payments Microservice** - Handles payment processing
-   **NATS Message Broker** (Port 4222) - Inter-service communication
-   **MySQL Database** (Port 3307) - Data persistence

---

## 🌐 **API Gateway Endpoints**

### **Base URL:** `http://localhost:3001`

## 👥 **User Management APIs**

### 1. **Create User**

**POST** `/users`

Creates a new user in the system.

**Request Body:**

```json
{
    "username": "john_doe",
    "displayName": "John Doe",
    "email": "john.doe@example.com"
}
```

**Field Validations:**

-   `username`: Required, string, max 32 characters
-   `displayName`: Optional, string, max 64 characters
-   `email`: Required, valid email format

**Example Request:**

```bash
curl -X POST http://localhost:3001/users \
  -H "Content-Type: application/json" \
  -d '{
    "username": "alice_smith",
    "displayName": "Alice Smith",
    "email": "alice.smith@example.com"
  }'
```

**Response:**

```json
{
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "username": "alice_smith",
    "displayName": "Alice Smith",
    "email": "alice.smith@example.com",
    "createdDate": "2025-10-03T10:15:30.000Z"
}
```

---

### 2. **Get User by ID**

**GET** `/users/:id`

Retrieves a specific user by their ID.

**Path Parameters:**

-   `id`: User UUID

**Example Request:**

```bash
curl -X GET http://localhost:3001/users/550e8400-e29b-41d4-a716-446655440000
```

**Response:**

```json
{
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "username": "alice_smith",
    "displayName": "Alice Smith",
    "email": "alice.smith@example.com",
    "createdDate": "2025-10-03T10:15:30.000Z",
    "payments": []
}
```

---

## 💳 **Payment APIs**

### 3. **Create Payment**

**POST** `/payments`

Creates a new payment for a user.

**Request Body:**

```json
{
    "amount": 99.99,
    "userId": "550e8400-e29b-41d4-a716-446655440000"
}
```

**Field Validations:**

-   `amount`: Required, number (float)
-   `userId`: Required, string (User UUID)

**Example Request:**

```bash
curl -X POST http://localhost:3001/payments \
  -H "Content-Type: application/json" \
  -d '{
    "amount": 149.50,
    "userId": "550e8400-e29b-41d4-a716-446655440000"
  }'
```

**Response:**

```json
{
    "message": "Payment created successfully"
}
```

---

## 🔄 **Microservice Communication Flow**

### **User Creation Flow:**

1. Client → API Gateway: `POST /users`
2. API Gateway → User Microservice: NATS message `{cmd: 'createUser'}`
3. User Microservice → Database: Save user data
4. User Microservice → API Gateway: Return created user
5. API Gateway → Client: Return response

### **Payment Creation Flow:**

1. Client → API Gateway: `POST /payments`
2. API Gateway → Payments Microservice: NATS event `'createPayment'`
3. Payments Microservice → Database: Save payment data
4. Payments Microservice → User Microservice: NATS event `'paymentCreated'`
5. User Microservice: Log payment created event

---

## 📊 **Database Schema**

### **Users Table:**

```sql
CREATE TABLE users (
  id VARCHAR(36) PRIMARY KEY,
  username VARCHAR(255) NOT NULL,
  email VARCHAR(255) NOT NULL,
  displayName VARCHAR(255),
  createdDate DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### **Payments Table:**

```sql
CREATE TABLE payments (
  id VARCHAR(36) PRIMARY KEY,
  amount FLOAT NOT NULL,
  userId VARCHAR(36),
  FOREIGN KEY (userId) REFERENCES users(id)
);
```

---

## 🧪 **Complete Testing Examples**

### **1. Complete User Workflow:**

```bash
# Create a user
curl -X POST http://localhost:3001/users \
  -H "Content-Type: application/json" \
  -d '{
    "username": "test_user",
    "displayName": "Test User",
    "email": "test@example.com"
  }'

# Get the user (replace ID with actual returned ID)
curl -X GET http://localhost:3001/users/YOUR_USER_ID_HERE
```

### **2. Complete Payment Workflow:**

```bash
# Create a payment (replace userId with actual user ID)
curl -X POST http://localhost:3001/payments \
  -H "Content-Type: application/json" \
  -d '{
    "amount": 299.99,
    "userId": "YOUR_USER_ID_HERE"
  }'
```

---

## 🛠 **Development Commands**

### **Service Management:**

```bash
# Start all services
docker-compose up -d

# View all running services
docker-compose ps

# View logs from specific service
docker-compose logs api_gateway
docker-compose logs users_microservice
docker-compose logs payments_microservice

# Stop all services
docker-compose down

# Rebuild and restart specific service
docker-compose up --build -d [service_name]
```

### **Database Access:**

```bash
# Connect to MySQL database
docker exec -it microservice-mysql_db-1 mysql -u testuser -ptestuser123 nestjs_db

# View tables
SHOW TABLES;

# View users
SELECT * FROM users;

# View payments
SELECT * FROM payments;
```

---

## 🌟 **Additional API Examples**

### **Multiple User Creation:**

```bash
# Create multiple users for testing
curl -X POST http://localhost:3001/users \
  -H "Content-Type: application/json" \
  -d '{"username": "user1", "email": "user1@test.com"}'

curl -X POST http://localhost:3001/users \
  -H "Content-Type: application/json" \
  -d '{"username": "user2", "email": "user2@test.com", "displayName": "User Two"}'

curl -X POST http://localhost:3001/users \
  -H "Content-Type: application/json" \
  -d '{"username": "user3", "email": "user3@test.com", "displayName": "User Three"}'
```

### **Multiple Payment Creation:**

```bash
# Create payments for different amounts
curl -X POST http://localhost:3001/payments \
  -H "Content-Type: application/json" \
  -d '{"amount": 19.99, "userId": "YOUR_USER_ID_1"}'

curl -X POST http://localhost:3001/payments \
  -H "Content-Type: application/json" \
  -d '{"amount": 149.99, "userId": "YOUR_USER_ID_1"}'

curl -X POST http://localhost:3001/payments \
  -H "Content-Type: application/json" \
  -d '{"amount": 999.99, "userId": "YOUR_USER_ID_2"}'
```

---

## ⚠️ **Important Notes**

1. **Port Configuration:**

    - API Gateway: `3001` (changed from 3000 to avoid conflicts)
    - Database External: `3307`
    - NATS: `4222`

2. **Authentication:** Currently no authentication is implemented

3. **Validation:** Request bodies are validated using class-validator decorators

4. **Error Handling:** Standard NestJS error handling is in place

5. **Logging:** Console logging is enabled for debugging

---

## 🚀 **Quick Start Testing**

Run this complete test sequence:

```bash
# 1. Create a user and save the ID
USER_RESPONSE=$(curl -s -X POST http://localhost:3001/users \
  -H "Content-Type: application/json" \
  -d '{"username": "testuser", "email": "test@example.com", "displayName": "Test User"}')

echo "User created: $USER_RESPONSE"

# 2. Extract user ID (you'll need to do this manually or use jq)
# USER_ID=$(echo $USER_RESPONSE | jq -r '.id')

# 3. Create a payment (replace YOUR_USER_ID with actual ID)
curl -X POST http://localhost:3001/payments \
  -H "Content-Type: application/json" \
  -d '{"amount": 99.99, "userId": "YOUR_USER_ID"}'

# 4. Get user details including payments
curl -X GET http://localhost:3001/users/YOUR_USER_ID
```

Your NestJS microservice application is now fully documented and ready for use! 🎉
