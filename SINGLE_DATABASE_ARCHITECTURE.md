# 🏗️ **Single Service Architecture (No NATS)**

## **Refactored Structure:**

```
single-service/
├── src/
│   ├── users/
│   │   ├── users.controller.ts
│   │   ├── users.service.ts
│   │   ├── users.module.ts
│   │   └── dto/CreateUser.dto.ts
│   ├── payments/
│   │   ├── payments.controller.ts
│   │   ├── payments.service.ts
│   │   ├── payments.module.ts
│   │   └── dto/CreatePayment.dto.ts
│   ├── entities/
│   │   ├── User.entity.ts
│   │   └── Payment.entity.ts
│   ├── app.module.ts
│   └── main.ts
├── package.json
└── Dockerfile
```

## **Implementation Changes:**

### **1. Users Controller (Direct Service Call)**

```typescript
// users.controller.ts
import { Controller, Get, Post, Body, Param } from "@nestjs/common";
import { UsersService } from "./users.service";
import { CreateUserDto } from "./dto/CreateUser.dto";

@Controller("users")
export class UsersController {
    constructor(private readonly usersService: UsersService) {}

    @Post()
    async createUser(@Body() createUserDto: CreateUserDto) {
        return await this.usersService.createUser(createUserDto);
    }

    @Get(":id")
    async getUserById(@Param("id") id: string) {
        return await this.usersService.getUserById(id);
    }
}
```

### **2. Payments Controller (Direct Service Call)**

```typescript
// payments.controller.ts
import { Controller, Post, Body } from "@nestjs/common";
import { PaymentsService } from "./payments.service";
import { CreatePaymentDto } from "./dto/CreatePayment.dto";

@Controller("payments")
export class PaymentsController {
    constructor(private readonly paymentsService: PaymentsService) {}

    @Post()
    async createPayment(@Body() createPaymentDto: CreatePaymentDto) {
        return await this.paymentsService.createPayment(createPaymentDto);
    }
}
```

### **3. Payments Service (Direct Database + Service Call)**

```typescript
// payments.service.ts
import { Injectable } from "@nestjs/common";
import { InjectRepository } from "@nestjs/typeorm";
import { Repository } from "typeorm";
import { Payment } from "../entities/Payment.entity";
import { UsersService } from "../users/users.service";
import { CreatePaymentDto } from "./dto/CreatePayment.dto";

@Injectable()
export class PaymentsService {
    constructor(
        @InjectRepository(Payment)
        private paymentsRepository: Repository<Payment>,
        private usersService: UsersService // Direct service injection
    ) {}

    async createPayment(createPaymentDto: CreatePaymentDto) {
        // Direct service call instead of NATS message
        const user = await this.usersService.getUserById(createPaymentDto.userId);

        if (!user) {
            throw new Error("User not found");
        }

        const payment = this.paymentsRepository.create({
            amount: createPaymentDto.amount,
            user: user,
        });

        const savedPayment = await this.paymentsRepository.save(payment);

        // Could trigger other actions directly here
        console.log("Payment created:", savedPayment);

        return savedPayment;
    }
}
```

### **4. App Module (Single Module)**

```typescript
// app.module.ts
import { Module } from "@nestjs/common";
import { TypeOrmModule } from "@nestjs/typeorm";
import { UsersModule } from "./users/users.module";
import { PaymentsModule } from "./payments/payments.module";
import { User } from "./entities/User.entity";
import { Payment } from "./entities/Payment.entity";

@Module({
    imports: [
        TypeOrmModule.forRoot({
            type: "mysql",
            host: "localhost", // or mysql_db if using Docker
            port: 3307,
            database: "nestjs_db",
            entities: [User, Payment],
            synchronize: true,
            username: "testuser",
            password: "testuser123",
        }),
        UsersModule,
        PaymentsModule,
    ],
})
export class AppModule {}
```

### **5. Docker Compose (Simplified)**

```yaml
# docker-compose.yml
services:
    app:
        build: .
        ports:
            - "3001:3000"
        depends_on:
            - mysql_db
        environment:
            - DATABASE_HOST=mysql_db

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
