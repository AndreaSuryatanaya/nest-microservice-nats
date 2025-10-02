# 🔗 **HTTP-Based Microservices (No NATS)**

## **Architecture:**

```
API Gateway (:3001)
    ↓ HTTP calls
User Service (:3002) ←→ MySQL Database
Payment Service (:3003) ←→ MySQL Database
```

## **Implementation:**

### **1. API Gateway with HTTP Client**

```typescript
// api-gateway/payments.controller.ts
import { Controller, Post, Body, HttpService } from "@nestjs/common";
import { CreatePaymentDto } from "./dto/CreatePayment.dto";

@Controller("payments")
export class PaymentsController {
    constructor(private readonly httpService: HttpService) {}

    @Post()
    async createPayment(@Body() createPaymentDto: CreatePaymentDto) {
        try {
            const response = await this.httpService
                .post("http://payment-service:3003/payments", createPaymentDto)
                .toPromise();

            return response.data;
        } catch (error) {
            throw new Error("Payment service unavailable");
        }
    }
}
```

### **2. Payment Service HTTP Controller**

```typescript
// payment-service/payments.controller.ts
import { Controller, Post, Body, HttpService } from "@nestjs/common";
import { PaymentsService } from "./payments.service";

@Controller("payments")
export class PaymentsController {
    constructor(private readonly paymentsService: PaymentsService, private readonly httpService: HttpService) {}

    @Post()
    async createPayment(@Body() createPaymentDto: CreatePaymentDto) {
        // HTTP call to user service
        const userResponse = await this.httpService
            .get(`http://user-service:3002/users/${createPaymentDto.userId}`)
            .toPromise();

        if (!userResponse.data) {
            throw new Error("User not found");
        }

        return await this.paymentsService.createPayment(createPaymentDto, userResponse.data);
    }
}
```

### **3. Docker Compose for HTTP Services**

```yaml
services:
    api-gateway:
        build: ./api-gateway
        ports:
            - "3001:3000"
        depends_on:
            - user-service
            - payment-service

    user-service:
        build: ./user-service
        ports:
            - "3002:3000"
        depends_on:
            - mysql_db

    payment-service:
        build: ./payment-service
        ports:
            - "3003:3000"
        depends_on:
            - mysql_db

    mysql_db:
        image: mysql
        ports:
            - "3307:3306"
        environment:
            - MYSQL_ROOT_PASSWORD=root_password_123
            - MYSQL_DATABASE=nestjs_db
            - MYSQL_USER=testuser
            - MYSQL_PASSWORD=testuser123
```
