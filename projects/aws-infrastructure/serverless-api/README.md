# ⚡ AWS Serverless REST API

## Overview
Fully serverless CRUD REST API built with AWS Lambda, API Gateway, DynamoDB, and Cognito authentication. Zero server management, automatic scaling, and pay-per-request pricing. Deployed entirely via Terraform.

## Architecture
```
Client
  │
  ▼
[API Gateway] ── REST API + Rate Limiting + WAF
  │
  ├── /auth     → [Cognito] ── JWT tokens
  │
  ├── GET    /items     → [Lambda: list-items]    → [DynamoDB]
  ├── POST   /items     → [Lambda: create-item]   → [DynamoDB]
  ├── GET    /items/{id}→ [Lambda: get-item]      → [DynamoDB]
  ├── PUT    /items/{id}→ [Lambda: update-item]   → [DynamoDB]
  └── DELETE /items/{id}→ [Lambda: delete-item]   → [DynamoDB]
                                                        │
                                                   [DynamoDB Streams]
                                                        │
                                                   [Lambda: event-processor]
                                                        │
                                                   [SNS → SQS → EventBridge]
```

## Project Structure
```
serverless-api/
├── terraform/
│   ├── main.tf
│   ├── lambda.tf
│   ├── api_gateway.tf
│   ├── dynamodb.tf
│   └── cognito.tf
├── src/
│   ├── handlers/
│   │   ├── list_items.py
│   │   ├── create_item.py
│   │   ├── get_item.py
│   │   ├── update_item.py
│   │   └── delete_item.py
│   └── utils/
│       ├── response.py
│       └── validator.py
└── tests/
    └── test_handlers.py
```

## Lambda Handler Code

### Create Item
```python
# src/handlers/create_item.py
import json
import boto3
import uuid
from datetime import datetime, timezone
from utils.response import success, error
from utils.validator import validate_item

dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('items')

def handler(event, context):
    try:
        # Parse and validate request body
        body = json.loads(event.get('body', '{}'))
        validation_error = validate_item(body)
        if validation_error:
            return error(400, validation_error)

        # Get authenticated user from Cognito JWT
        user_id = event['requestContext']['authorizer']['claims']['sub']

        # Create item
        item = {
            'id': str(uuid.uuid4()),
            'user_id': user_id,
            'name': body['name'],
            'description': body.get('description', ''),
            'status': 'active',
            'created_at': datetime.now(timezone.utc).isoformat(),
            'updated_at': datetime.now(timezone.utc).isoformat()
        }

        table.put_item(Item=item)
        return success(201, item)

    except Exception as e:
        print(f"Error creating item: {str(e)}")
        return error(500, "Internal server error")
```

### List Items with Pagination
```python
# src/handlers/list_items.py
import boto3
import json
from utils.response import success, error

dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('items')

def handler(event, context):
    try:
        user_id = event['requestContext']['authorizer']['claims']['sub']
        params = event.get('queryStringParameters') or {}
        limit = int(params.get('limit', 20))
        last_key = params.get('last_key')

        # Query by user_id using GSI
        query_kwargs = {
            'IndexName': 'user_id-index',
            'KeyConditionExpression': 'user_id = :uid',
            'ExpressionAttributeValues': {':uid': user_id},
            'Limit': limit,
            'ScanIndexForward': False  # newest first
        }

        if last_key:
            query_kwargs['ExclusiveStartKey'] = json.loads(last_key)

        response = table.query(**query_kwargs)

        return success(200, {
            'items': response['Items'],
            'count': response['Count'],
            'last_key': json.dumps(response.get('LastEvaluatedKey')) if response.get('LastEvaluatedKey') else None
        })

    except Exception as e:
        print(f"Error listing items: {str(e)}")
        return error(500, "Internal server error")
```

### Utility — Response Helper
```python
# src/utils/response.py
import json

CORS_HEADERS = {
    'Access-Control-Allow-Origin': '*',
    'Access-Control-Allow-Headers': 'Content-Type,Authorization',
    'Access-Control-Allow-Methods': 'GET,POST,PUT,DELETE,OPTIONS',
    'Content-Type': 'application/json'
}

def success(status_code, data):
    return {
        'statusCode': status_code,
        'headers': CORS_HEADERS,
        'body': json.dumps(data, default=str)
    }

def error(status_code, message):
    return {
        'statusCode': status_code,
        'headers': CORS_HEADERS,
        'body': json.dumps({'error': message})
    }
```

## Terraform — Lambda + API Gateway

```hcl
# terraform/lambda.tf
data "archive_file" "lambda" {
  type        = "zip"
  source_dir  = "${path.module}/../src"
  output_path = "${path.module}/lambda.zip"
}

resource "aws_lambda_function" "create_item" {
  filename         = data.archive_file.lambda.output_path
  function_name    = "${var.project}-create-item"
  role             = aws_iam_role.lambda.arn
  handler          = "handlers.create_item.handler"
  runtime          = "python3.11"
  source_code_hash = data.archive_file.lambda.output_base64sha256
  timeout          = 30
  memory_size      = 256

  environment {
    variables = {
      TABLE_NAME  = aws_dynamodb_table.items.name
      ENVIRONMENT = var.environment
    }
  }

  tracing_config {
    mode = "Active"  # X-Ray tracing
  }

  tags = var.common_tags
}

# terraform/dynamodb.tf
resource "aws_dynamodb_table" "items" {
  name           = "${var.project}-items"
  billing_mode   = "PAY_PER_REQUEST"
  hash_key       = "id"

  attribute {
    name = "id"
    type = "S"
  }

  attribute {
    name = "user_id"
    type = "S"
  }

  global_secondary_index {
    name            = "user_id-index"
    hash_key        = "user_id"
    projection_type = "ALL"
  }

  point_in_time_recovery {
    enabled = true
  }

  server_side_encryption {
    enabled = true
  }

  stream_enabled   = true
  stream_view_type = "NEW_AND_OLD_IMAGES"

  tags = var.common_tags
}
```

## API Testing

```bash
# Get auth token from Cognito
TOKEN=$(aws cognito-idp initiate-auth \
  --auth-flow USER_PASSWORD_AUTH \
  --client-id YOUR_CLIENT_ID \
  --auth-parameters USERNAME=test@example.com,PASSWORD=TestPass123! \
  --query 'AuthenticationResult.IdToken' \
  --output text)

# Create item
curl -X POST https://YOUR_API_ID.execute-api.us-west-2.amazonaws.com/prod/items \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Test Item", "description": "My first item"}'

# List items
curl https://YOUR_API_ID.execute-api.us-west-2.amazonaws.com/prod/items \
  -H "Authorization: Bearer $TOKEN"

# Get item by ID
curl https://YOUR_API_ID.execute-api.us-west-2.amazonaws.com/prod/items/ITEM_ID \
  -H "Authorization: Bearer $TOKEN"
```

## Cost Estimate (Low Traffic)
| Service | Monthly Cost |
|---------|-------------|
| Lambda (1M requests) | ~$0.20 |
| API Gateway (1M requests) | ~$3.50 |
| DynamoDB (on-demand) | ~$1.25 |
| Cognito (50K MAU free) | $0.00 |
| **Total** | **~$5/month** |

## Author
**Odis Huff III** | Cloud Engineer | Oakland, CA
