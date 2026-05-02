# AWS Serverless TODO API — Re-Architecture

> A portfolio project demonstrating AWS cost optimization and modernization of a serverless REST API.

## 📋 Overview

Re-architected an open-source serverless TODO API to improve performance and reduce costs using AWS best practices and the Well-Architected Framework.

## 🏗️ Architecture

### Before
User → API Gateway → Lambda (x86, nodejs10.x) → DynamoDB

### After
User → API Gateway → Lambda (ARM64, nodejs20.x) → DynamoDB
↑
Lambda Layer
(shared dependencies)
## ⚡ Changes Made

| Change | Benefit |
|--------|---------|
| `nodejs10.x` → `nodejs20.x` | Supported runtime, better performance |
| x86 → ARM64 (Graviton2) | ~20% cost reduction on Lambda |
| Added Lambda Layer | Smaller function size, faster cold starts |
| Updated framework version | Compatible with modern Serverless Framework |

## 💰 Cost Impact

| Resource | Before | After |
|----------|--------|-------|
| Lambda compute | x86 pricing | ARM64 (~20% cheaper) |
| Function size | ~6.7 KB each (with deps) | ~6.7 KB (deps in Layer) |
| Runtime | nodejs10.x (EOL) | nodejs20.x (supported) |

## 🚀 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/todos` | Create a todo |
| GET | `/todos` | List all todos |
| GET | `/todos/{id}` | Get a todo |
| PUT | `/todos/{id}` | Update a todo |
| DELETE | `/todos/{id}` | Delete a todo |

## 🛠️ Tech Stack

- **AWS Lambda** (ARM64/Graviton2)
- **Amazon API Gateway**
- **Amazon DynamoDB**
- **Serverless Framework v3**
- **Node.js 20.x**

## 📦 Deploy

```bash
npm install
serverless deploy
```

## 🧪 Test

```bash
# Create
curl -X POST <API_URL>/todos \
  -H "Content-Type: application/json" \
  -d '{"text": "Learn AWS Architecture"}'

# List
curl <API_URL>/todos
```

## 📚 Original Project

Based on: [serverless/examples](https://github.com/serverless/examples/tree/master/aws-node-rest-api-with-dynamodb)

## 👤 Author

Ahmed — Cloud & DevOps Engineer  
[GitHub](https://github.com/Binmamoun)
