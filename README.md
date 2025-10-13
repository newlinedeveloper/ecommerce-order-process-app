# 🛒 Serverless E-commerce Order Processing system (Python)

This project demonstrates a **serverless E-commerce Order Processing System** built using **AWS CDK (Python)**.

---

## 📌 Features

* Accept orders via **API Gateway + Lambda**.
* Store order details in **DynamoDB** with status = `PENDING`.
* Orchestrate **payment processing** using **Step Functions**.
* Update order status in DynamoDB → `SUCCESS` or `FAILED`.
* Send confirmation/alerts using **SNS** (email).

---

## ⚙️ Prerequisites

Before starting, make sure you have:

* **Python 3.9+** installed (`python3 --version`).
* **AWS CLI** installed and configured (`aws configure`).
* **AWS CDK CLI** installed:

  ```bash
  npm install -g aws-cdk
  cdk --version
  ```

---

## 🏗 Create Project from Scratch

1. **Create a new directory and init CDK app**

   ```bash
   mkdir ecommerce-order-processing && cd ecommerce-order-processing
   cdk init app --language python
   ```

   This will create:

   ```
   app.py
   requirements.txt
   ecommerce_order_processing/
       __init__.py
       ecommerce_order_processing_stack.py
   ```

2. **Activate virtual environment**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   pip install aws-cdk-lib constructs boto3
   ```

4. **Edit `app.py`**

   ```python
   #!/usr/bin/env python3
   import aws_cdk as cdk
   from ecommerce_order_processing.ecommerce_order_processing_stack import EcommerceOrderProcessingStack

   app = cdk.App()
   EcommerceOrderProcessingStack(app, "EcommerceOrderProcessingStack",
       env=cdk.Environment(account="123456789012", region="us-west-2")
   )
   app.synth()
   ```

5. **Edit `ecommerce_order_processing_stack.py`**
   Add resources:

   * DynamoDB Table (`OrdersTable`)
   * SNS Topic for notifications
   * Lambda functions:

     * **Order Lambda** → Create order (`PENDING`) + trigger Step Functions
     * **Payment Lambda** → Simulate payment
     * **Update Lambda** → Update DynamoDB order status
   * API Gateway → `POST /orders`
   * Step Functions → orchestrates the workflow

   (See full code section below 👇)

---

## 📂 Project Structure

```
ecommerce-order-processing/
├── app.py
├── requirements.txt
└── ecommerce_order_processing/
    └── ecommerce_order_processing_stack.py
```

---

## 🐍 Example `ecommerce_order_processing_stack.py` (Highlights)

```python
from aws_cdk import (
    Stack,
    Duration,
    aws_lambda as _lambda,
    aws_apigateway as apigateway,
    aws_dynamodb as dynamodb,
    aws_sns as sns,
    aws_sns_subscriptions as subs,
    aws_stepfunctions as sfn,
    aws_stepfunctions_tasks as tasks,
)
from constructs import Construct

class EcommerceOrderProcessingStack(Stack):

    def __init__(self, scope: Construct, construct_id: str, **kwargs) -> None:
        super().__init__(scope, construct_id, **kwargs)

        # DynamoDB Table
        orders_table = dynamodb.Table(
            self, "OrdersTable",
            partition_key=dynamodb.Attribute(
                name="orderId", type=dynamodb.AttributeType.STRING
            )
        )

        # SNS Topic for Notifications
        notification_topic = sns.Topic(self, "OrderNotifications")
        notification_topic.add_subscription(
            subs.EmailSubscription("your-email@example.com")
        )

        # Lambdas + Step Functions definitions
        # (Order Lambda -> Payment Lambda -> Update Status Lambda -> SNS)
        # [Full code goes here...]
```

---

## 📌 What this does

1. **POST /orders** → Lambda saves new order in DynamoDB (`PENDING`).
2. **Step Functions** workflow starts automatically:

   * **Payment Lambda** randomly returns `SUCCESS` or `FAILED`.
   * **Update Lambda** updates order status in DynamoDB.
   * **SNS** sends notification email with final status.

---

## 🚀 Deploy & Run

### 1. Bootstrap CDK (first time only)

```bash
cdk bootstrap
```

### 2. Deploy Stack

```bash
cdk deploy
```

---

## 🧪 Test the Flow

Send a POST request to create a new order:

```bash
curl -X POST https://<api-id>.execute-api.<region>.amazonaws.com/prod/orders \
  -H "Content-Type: application/json" \
  -d '{"product": "Laptop", "amount": 1500}'
```

### Expected Flow

* DynamoDB → `PENDING` order created.
* Step Functions workflow runs.
* DynamoDB order updated to `SUCCESS` or `FAILED`.
* SNS sends email notification.

---

## ✅ Example DynamoDB Item

```json
{
  "orderId": "1234-5678",
  "product": "Laptop",
  "amount": 1500,
  "status": "SUCCESS"
}
```

---

⚡ This serverless architecture scales automatically (ideal for flash sales / Prime Day) and costs nothing when idle.

---
