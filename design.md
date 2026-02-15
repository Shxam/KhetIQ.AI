# KhetIQ.AI - System Design Document

**Version:** 1.0  
**Last Updated:** February 15, 2026  
**Owner:** KhetIQ.AI Architecture Team  
**Status:** Approved for Implementation

---

## 1. EXECUTIVE SUMMARY

### 1.1 Architecture Overview
KhetIQ.AI is built on AWS cloud-native architecture leveraging serverless computing, AI/ML services, and event-driven design patterns. The system prioritizes scalability, cost-efficiency, and accessibility for rural users with limited connectivity.

### 1.2 Key Design Principles
- **Voice-First:** Natural language interaction using Amazon Bedrock, Polly, and Transcribe
- **Serverless:** Lambda-based compute for automatic scaling and cost optimization
- **Offline-First:** Local data persistence with background sync
- **AI-Powered:** Bedrock Agents for intelligent decision-making
- **Multi-Channel:** Mobile app, WhatsApp, IVR, and web access
- **Event-Driven:** Asynchronous processing using EventBridge and SQS

### 1.3 Technology Stack
- **Frontend:** React Native (mobile), React (web)
- **Backend:** AWS Lambda (Node.js/Python)
- **Database:** Amazon DynamoDB
- **Storage:** Amazon S3
- **AI/ML:** Amazon Bedrock, SageMaker, Rekognition
- **Voice:** Amazon Polly, Transcribe
- **API:** Amazon API Gateway
- **Auth:** Amazon Cognito
- **Messaging:** Amazon SNS, SQS, EventBridge
- **CDN:** Amazon CloudFront
- **Monitoring:** Amazon CloudWatch

---

## 2. SYSTEM ARCHITECTURE

### 2.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                              │
├─────────────────────────────────────────────────────────────────┤
│  Mobile App    │   Web Portal   │  WhatsApp Bot  │  IVR System  │
│ (React Native) │    (React)     │  (Twilio/Meta) │   (Connect)  │
└────────┬───────────────┬───────────────┬──────────────┬─────────┘
         │               │               │              │
         └───────────────┴───────────────┴──────────────┘
                         │
         ┌───────────────▼────────────────────┐
         │      Amazon CloudFront (CDN)       │
         │      AWS WAF (Security)            │
         └───────────────┬────────────────────┘
                         │
         ┌───────────────▼────────────────────┐
         │      Amazon API Gateway            │
         │      (REST + WebSocket)            │
         └───────────────┬────────────────────┘
                         │
┌────────────────────────┴────────────────────────────────────────┐
│                     APPLICATION LAYER                            │
├─────────────────────────────────────────────────────────────────┤
│                    AWS Lambda Functions                          │
│  ┌──────────┬──────────┬──────────┬──────────┬──────────┐      │
│  │   User   │Marketplace│  Price   │ Disease  │Financial │      │
│  │  Service │  Service  │ Service  │ Service  │ Service  │      │
│  └──────────┴──────────┴──────────┴──────────┴──────────┘      │
└─────────────────────────┬───────────────────────────────────────┘
                          │
┌─────────────────────────┴───────────────────────────────────────┐
│                      AI/ML LAYER                                 │
├─────────────────────────────────────────────────────────────────┤
│  ┌────────────────┬──────────────┬─────────────┬─────────────┐ │
│  │ Amazon Bedrock │   SageMaker  │ Rekognition │ Personalize │ │
│  │ (Claude Agent) │  (ML Models) │  (Vision)   │    (Recs)   │ │
│  └────────────────┴──────────────┴─────────────┴─────────────┘ │
│  ┌────────────────┬──────────────┐                              │
│  │ Amazon Polly   │  Transcribe  │                              │
│  │ (Text-to-Speech│(Speech-to-Text│                             │
│  └────────────────┴──────────────┘                              │
└─────────────────────────┬───────────────────────────────────────┘
                          │
┌─────────────────────────┴───────────────────────────────────────┐
│                      DATA LAYER                                  │
├─────────────────────────────────────────────────────────────────┤
│  ┌────────────────┬──────────────┬─────────────┬─────────────┐ │
│  │   DynamoDB     │   Amazon S3  │ OpenSearch  │     DAX     │ │
│  │  (NoSQL DB)    │   (Storage)  │ Serverless  │   (Cache)   │ │
│  └────────────────┴──────────────┴─────────────┴─────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────┴───────────────────────────────────────┐
│                   INTEGRATION LAYER                              │
├─────────────────────────────────────────────────────────────────┤
│  ┌────────────────┬──────────────┬─────────────┬─────────────┐ │
│  │  EventBridge   │   SNS/SQS    │  Step Fns   │   Secrets   │ │
│  │   (Events)     │  (Messaging) │ (Workflow)  │   Manager   │ │
│  └────────────────┴──────────────┴─────────────┴─────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 AWS Service Architecture Map

#### 2.2.1 Compute & API Layer
- **Amazon API Gateway:** RESTful APIs, WebSocket for real-time updates
- **AWS Lambda:** Serverless compute for all business logic
- **AWS Step Functions:** Orchestrate complex workflows (order processing, loan approval)

#### 2.2.2 AI/ML Services
- **Amazon Bedrock:** 
  - Claude 3.5 Sonnet for conversational AI (KhetSathi)
  - Agents for negotiation, crop planning, scheme recommendations
  - Knowledge Bases with RAG for agricultural advisory
- **Amazon SageMaker:**
  - Price prediction models (time-series forecasting)
  - Credit scoring models (classification)
  - Fraud detection (anomaly detection)
- **Amazon Rekognition Custom Labels:**
  - Crop disease detection (200+ diseases)
  - Pest identification
  - Quality assessment
- **Amazon Personalize:**
  - Buyer-farmer matching
  - Product recommendations
  - Content personalization

#### 2.2.3 Voice Services
- **Amazon Polly:** Text-to-speech in 9 Indian languages
- **Amazon Transcribe:** Speech-to-text with language detection
- **Amazon Connect:** IVR system for voice-based access

#### 2.2.4 Data Services
- **Amazon DynamoDB:**
  - User profiles, listings, transactions
  - Single-table design for cost optimization
  - Global secondary indexes for queries
  - DynamoDB Streams for change data capture
- **Amazon S3:**
  - Crop images, disease photos
  - User documents (KYC)
  - Static assets
  - Data lake for analytics
- **Amazon OpenSearch Serverless:**
  - Vector embeddings for semantic search
  - Full-text search for listings
- **DynamoDB Accelerator (DAX):**
  - Microsecond latency caching
  - Read-heavy workload optimization


#### 2.2.5 Security & Identity
- **Amazon Cognito:**
  - User authentication and authorization
  - User pools for farmers, buyers, transporters
  - Identity pools for AWS resource access
  - MFA support
- **AWS Secrets Manager:** API keys, database credentials
- **AWS WAF:** Web application firewall for API protection
- **AWS Shield:** DDoS protection

#### 2.2.6 Integration & Messaging
- **Amazon EventBridge:**
  - Event-driven architecture
  - Cross-service communication
  - Scheduled tasks (price updates, alerts)
- **Amazon SNS:** Push notifications, SMS alerts
- **Amazon SQS:** Asynchronous task queues, dead-letter queues
- **AWS AppSync (Optional):** GraphQL API for complex queries

#### 2.2.7 Monitoring & Operations
- **Amazon CloudWatch:**
  - Logs aggregation
  - Metrics and dashboards
  - Alarms and alerts
- **AWS X-Ray:** Distributed tracing
- **AWS CloudTrail:** Audit logging
- **Amazon QuickSight:** Business intelligence dashboards

#### 2.2.8 Content Delivery & Networking
- **Amazon CloudFront:** Global CDN for static assets and API caching
- **Amazon Route 53:** DNS management
- **Amazon Location Service:** Geospatial queries, route optimization

#### 2.2.9 DevOps & Deployment
- **AWS CodePipeline:** CI/CD automation
- **AWS CodeBuild:** Build automation
- **AWS CodeDeploy:** Deployment automation
- **AWS CloudFormation / CDK:** Infrastructure as Code
- **Amazon ECR:** Container registry (if using containers)

---

## 3. DETAILED COMPONENT DESIGN

### 3.1 User Management Service

#### 3.1.1 Architecture
```
API Gateway → Lambda (User Service) → Cognito
                ↓
            DynamoDB (Users Table)
                ↓
            S3 (KYC Documents)
```

#### 3.1.2 AWS Services Used
- **Amazon Cognito User Pools:** Authentication, user directory
- **AWS Lambda:** Registration, profile management, KYC verification
- **Amazon DynamoDB:** User profiles, preferences
- **Amazon S3:** Document storage with presigned URLs
- **Amazon Rekognition:** Document verification (Aadhaar OCR)
- **Amazon SNS:** OTP delivery via SMS

#### 3.1.3 Data Model (DynamoDB)
```
Table: Users
PK: USER#{userId}
SK: PROFILE
Attributes:
  - userId, name, phone, email, language, role
  - location (lat, lon, address)
  - kycStatus, kycDocuments (S3 keys)
  - walletBalance, creditScore
  - createdAt, updatedAt

GSI1:
PK: PHONE#{phone}
SK: USER
```

#### 3.1.4 Key Flows
1. **Registration:**
   - User submits phone → Lambda validates → Cognito creates user
   - SNS sends OTP → User verifies → Profile created in DynamoDB
   - EventBridge triggers welcome notification

2. **KYC Verification:**
   - User uploads documents → S3 presigned URL
   - Lambda triggers Rekognition for OCR
   - Admin reviews → Updates kycStatus
   - EventBridge notifies user


### 3.2 KhetSathi Voice Assistant

#### 3.2.1 Architecture
```
Mobile App → API Gateway (WebSocket) → Lambda (Voice Handler)
                                          ↓
                                    Amazon Transcribe
                                          ↓
                                    Amazon Bedrock (Claude Agent)
                                          ↓
                                    Amazon Polly
                                          ↓
                                    WebSocket Response
```

#### 3.2.2 AWS Services Used
- **Amazon Transcribe:** Real-time speech-to-text with language detection
- **Amazon Bedrock:**
  - Claude 3.5 Sonnet for natural language understanding
  - Agents with action groups for tool calling
  - Knowledge Bases for RAG (agricultural knowledge)
- **Amazon Polly:** Neural TTS in Hindi, Telugu, Tamil, etc.
- **AWS Lambda:** Orchestration and business logic
- **Amazon DynamoDB:** Conversation history, context management
- **Amazon OpenSearch Serverless:** Vector search for knowledge retrieval

#### 3.2.3 Bedrock Agent Configuration
```yaml
Agent Name: KhetSathi
Foundation Model: Claude 3.5 Sonnet
Action Groups:
  - GetMandiPrices: Lambda function to fetch live prices
  - CreateListing: Lambda function to create crop listing
  - DiagnoseCrop: Lambda function to trigger Rekognition
  - GetWeather: Lambda function to fetch weather data
  - CheckSchemes: Lambda function to match eligible schemes
  - GetOrderStatus: Lambda function to query orders
  
Knowledge Base:
  - Data Source: S3 bucket with agricultural guides
  - Embeddings: Titan Embeddings G1
  - Vector Store: OpenSearch Serverless
  - Chunking: 500 tokens with 20% overlap
```

#### 3.2.4 Conversation Flow
1. User speaks → Transcribe converts to text
2. Text sent to Bedrock Agent with conversation history
3. Agent analyzes intent and invokes action groups
4. Lambda functions execute business logic
5. Response generated by Claude
6. Polly converts to speech
7. Audio streamed back via WebSocket

#### 3.2.5 Context Management
```
DynamoDB Table: Conversations
PK: USER#{userId}
SK: SESSION#{sessionId}
Attributes:
  - messages: [{role, content, timestamp}]
  - context: {currentCrop, location, lastQuery}
  - ttl: 24 hours
```

### 3.3 Marketplace Service

#### 3.3.1 Architecture
```
API Gateway → Lambda (Marketplace Service)
                ↓
            DynamoDB (Listings, Offers, Orders)
                ↓
            S3 (Crop Images)
                ↓
            EventBridge (Order Events)
                ↓
            Step Functions (Order Workflow)
```

#### 3.3.2 AWS Services Used
- **AWS Lambda:** CRUD operations, search, matching
- **Amazon DynamoDB:** Listings, offers, orders
- **Amazon S3:** Image storage with CloudFront CDN
- **Amazon Rekognition:** Image quality analysis
- **Amazon Bedrock Agent:** Dynamic pricing, negotiation assistance
- **Amazon Personalize:** Buyer-farmer matching
- **Amazon EventBridge:** Order lifecycle events
- **AWS Step Functions:** Order fulfillment workflow
- **Amazon Location Service:** Distance calculations

#### 3.3.3 Data Model
```
Table: Marketplace
PK: LISTING#{listingId}
SK: METADATA
Attributes:
  - farmerId, cropType, quantity, price, quality
  - images (S3 keys), location
  - status, createdAt, expiresAt

PK: LISTING#{listingId}
SK: OFFER#{offerId}
Attributes:
  - buyerId, offerPrice, quantity, message
  - status, createdAt

PK: FARMER#{farmerId}
SK: LISTING#{listingId}
(GSI for farmer's listings)

PK: BUYER#{buyerId}
SK: OFFER#{offerId}
(GSI for buyer's offers)

PK: ORDER#{orderId}
SK: METADATA
Attributes:
  - listingId, buyerId, farmerId
  - quantity, price, commission
  - status, paymentStatus, deliveryStatus
  - createdAt, completedAt
```


#### 3.3.4 AI-Powered Features

**Dynamic Pricing (Bedrock Agent):**
```python
# Lambda function invoked by Bedrock Agent
def suggest_price(crop_type, quantity, quality, location):
    # Fetch historical prices from DynamoDB
    # Get current mandi prices
    # Analyze demand-supply via SageMaker model
    # Return price range with confidence
    return {
        "suggested_price": 2500,
        "min_price": 2300,
        "max_price": 2700,
        "confidence": 0.85,
        "reasoning": "Based on current mandi prices..."
    }
```

**Smart Matching (Amazon Personalize):**
- Dataset: User interactions (views, offers, purchases)
- Recipe: User-Personalization
- Campaign: Real-time recommendations
- Integration: Lambda queries Personalize for top 10 matches

**Negotiation Assistant (Bedrock Agent):**
```yaml
Agent: NegotiationAdvisor
Prompt Template: |
  You are an expert agricultural negotiator helping a farmer.
  Current offer: {offer_price}
  Market price: {market_price}
  Farmer's asking price: {asking_price}
  Provide negotiation strategy and counter-offer suggestion.
```

#### 3.3.5 Order Workflow (Step Functions)
```json
{
  "StartAt": "ValidateOrder",
  "States": {
    "ValidateOrder": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:ValidateOrder",
      "Next": "ProcessPayment"
    },
    "ProcessPayment": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:ProcessPayment",
      "Next": "ArrangeTransport"
    },
    "ArrangeTransport": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:MatchTransporter",
      "Next": "WaitForDelivery"
    },
    "WaitForDelivery": {
      "Type": "Wait",
      "SecondsPath": "$.estimatedDeliveryTime",
      "Next": "ConfirmDelivery"
    },
    "ConfirmDelivery": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:ConfirmDelivery",
      "Next": "ReleasePayment"
    },
    "ReleasePayment": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:ReleasePayment",
      "End": true
    }
  }
}
```

### 3.4 Price Intelligence Service

#### 3.4.1 Architecture
```
EventBridge (Scheduled) → Lambda (Price Scraper)
                            ↓
                        DynamoDB (Prices)
                            ↓
                        SageMaker (Prediction Model)
                            ↓
                        DynamoDB (Forecasts)
                            ↓
                        SNS (Price Alerts)
```

#### 3.4.2 AWS Services Used
- **AWS Lambda:** Price data ingestion, API endpoints
- **Amazon EventBridge:** Scheduled price updates (hourly)
- **Amazon DynamoDB:** Historical and current prices
- **Amazon SageMaker:** Time-series forecasting (DeepAR)
- **Amazon SNS:** Price alert notifications
- **Amazon QuickSight:** Price analytics dashboards

#### 3.4.3 Data Model
```
Table: Prices
PK: CROP#{cropType}#MANDI#{mandiName}
SK: DATE#{date}
Attributes:
  - modalPrice, minPrice, maxPrice
  - source, timestamp

Table: Forecasts
PK: CROP#{cropType}#LOCATION#{location}
SK: FORECAST#{date}
Attributes:
  - predictedPrice, confidence, p10, p50, p90
  - generatedAt
```

#### 3.4.4 SageMaker Price Prediction Model
```python
# Model: DeepAR (time-series forecasting)
# Training Data: 3 years of historical mandi prices
# Features: crop_type, location, season, weather, festivals
# Output: 7-day and 15-day price forecasts with quantiles

# Training Job Configuration
{
    "AlgorithmSpecification": {
        "TrainingImage": "deepar-image",
        "TrainingInputMode": "File"
    },
    "HyperParameters": {
        "time_freq": "D",
        "epochs": "100",
        "context_length": "30",
        "prediction_length": "15"
    },
    "InputDataConfig": [{
        "ChannelName": "train",
        "DataSource": {
            "S3DataSource": {
                "S3Uri": "s3://khetiq-ml/price-data/train/"
            }
        }
    }]
}
```


#### 3.4.5 Price Alert System
```
DynamoDB Stream → Lambda (Alert Processor)
                    ↓
                Check User Preferences
                    ↓
                SNS (Multi-channel delivery)
                    ↓
            Push / SMS / WhatsApp
```

### 3.5 Crop Disease Diagnosis Service

#### 3.5.1 Architecture
```
Mobile App → API Gateway → Lambda (Upload Handler)
                              ↓
                          S3 (Image Storage)
                              ↓
                          Rekognition Custom Labels
                              ↓
                          Bedrock (Treatment RAG)
                              ↓
                          DynamoDB (Cases)
                              ↓
                          SNS (Agronomist Alert if low confidence)
```

#### 3.5.2 AWS Services Used
- **Amazon S3:** Image storage with lifecycle policies
- **Amazon Rekognition Custom Labels:** Disease detection model
- **Amazon Bedrock:** Treatment recommendations via RAG
- **Amazon OpenSearch Serverless:** Vector search for similar cases
- **AWS Lambda:** Orchestration and business logic
- **Amazon DynamoDB:** Case management
- **Amazon SNS:** Notifications

#### 3.5.3 Rekognition Custom Labels Model
```yaml
Model Name: CropDiseaseDetector
Training Dataset:
  - 200+ disease classes
  - 50,000+ labeled images
  - Augmentation: rotation, brightness, crop
Training Configuration:
  - Auto-training mode
  - Confidence threshold: 70%
Inference:
  - Max labels: 5
  - Min confidence: 60%
```

#### 3.5.4 Treatment Recommendation (Bedrock RAG)
```python
# Knowledge Base: Agricultural treatment guides
# Embeddings: Titan Embeddings G1
# Vector Store: OpenSearch Serverless

def get_treatment_recommendation(disease, crop, severity):
    # Query Bedrock Knowledge Base
    query = f"Treatment for {disease} in {crop} with {severity} severity"
    
    # Bedrock retrieves relevant documents
    # Claude generates personalized treatment plan
    response = bedrock_agent.invoke(
        agentId="treatment-advisor",
        input={
            "disease": disease,
            "crop": crop,
            "severity": severity,
            "location": user_location
        }
    )
    
    return {
        "treatment_plan": response["treatment"],
        "chemicals": response["products"],
        "organic_alternatives": response["organic"],
        "cost_estimate": response["cost"],
        "video_tutorial": response["video_url"]
    }
```

#### 3.5.5 Data Model
```
Table: DiseaseCases
PK: CASE#{caseId}
SK: METADATA
Attributes:
  - farmerId, cropType, disease, severity
  - images (S3 keys), aiDiagnosis, expertDiagnosis
  - treatmentPlan, status, createdAt

PK: FARMER#{farmerId}
SK: CASE#{caseId}
(GSI for farmer's cases)

PK: AGRONOMIST#{agronomistId}
SK: CASE#{caseId}
(GSI for assigned cases)
```

#### 3.5.6 Expert Escalation Flow
```
Low Confidence (<70%) → EventBridge Rule
                          ↓
                      Lambda (Case Assignment)
                          ↓
                      Match Available Agronomist
                          ↓
                      SNS Notification
                          ↓
                      Agronomist Dashboard
```


### 3.6 Financial Services

#### 3.6.1 Architecture
```
API Gateway → Lambda (Financial Service)
                ↓
            DynamoDB (Wallets, Transactions, Loans)
                ↓
            SageMaker (Credit Scoring)
                ↓
            Step Functions (Loan Approval Workflow)
                ↓
            Payment Gateway (Razorpay/Stripe)
```

#### 3.6.2 AWS Services Used
- **AWS Lambda:** Wallet operations, loan processing
- **Amazon DynamoDB:** Financial records with ACID transactions
- **Amazon SageMaker:** Credit scoring model (XGBoost)
- **AWS Step Functions:** Loan approval workflow
- **Amazon SNS:** Payment notifications
- **AWS Secrets Manager:** Payment gateway credentials
- **Amazon CloudWatch:** Fraud detection alerts

#### 3.6.3 Credit Scoring Model (SageMaker)
```python
# Model: XGBoost Classifier
# Features:
#   - Transaction history (volume, frequency, consistency)
#   - Land ownership (verified via KYC)
#   - Sale patterns (seasonal, crop diversity)
#   - Payment behavior (on-time, defaults)
#   - External bureau score (if available)
# Output: Credit score (300-900), default probability

# Training Configuration
{
    "AlgorithmSpecification": {
        "TrainingImage": "xgboost-image"
    },
    "HyperParameters": {
        "objective": "binary:logistic",
        "num_round": "100",
        "max_depth": "5",
        "eta": "0.2"
    },
    "InputDataConfig": [{
        "ChannelName": "train",
        "DataSource": {
            "S3DataSource": {
                "S3Uri": "s3://khetiq-ml/credit-data/train/"
            }
        }
    }]
}

# Real-time Inference
endpoint = sagemaker.predictor.Predictor(
    endpoint_name="credit-scoring-endpoint"
)
score = endpoint.predict(user_features)
```

#### 3.6.4 Loan Approval Workflow (Step Functions)
```json
{
  "StartAt": "CalculateCreditScore",
  "States": {
    "CalculateCreditScore": {
      "Type": "Task",
      "Resource": "arn:aws:states:::sagemaker:createTransformJob.sync",
      "Parameters": {
        "ModelName": "credit-scoring-model",
        "TransformInput": {
          "DataSource": {
            "S3DataSource": {
              "S3Uri.$": "$.userDataS3Uri"
            }
          }
        }
      },
      "Next": "EvaluateScore"
    },
    "EvaluateScore": {
      "Type": "Choice",
      "Choices": [
        {
          "Variable": "$.creditScore",
          "NumericGreaterThanEquals": 650,
          "Next": "AutoApprove"
        },
        {
          "Variable": "$.creditScore",
          "NumericLessThan": 500,
          "Next": "AutoReject"
        }
      ],
      "Default": "ManualReview"
    },
    "AutoApprove": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:ApproveLoan",
      "Next": "DisburseFunds"
    },
    "ManualReview": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:QueueForReview",
      "End": true
    },
    "AutoReject": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:RejectLoan",
      "End": true
    },
    "DisburseFunds": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:TransferToWallet",
      "End": true
    }
  }
}
```

#### 3.6.5 Data Model
```
Table: Wallets
PK: USER#{userId}
SK: WALLET
Attributes:
  - balance, currency
  - lastTransaction, updatedAt

Table: Transactions
PK: USER#{userId}
SK: TXN#{timestamp}#{txnId}
Attributes:
  - type (credit/debit), amount, balance
  - source, destination, description
  - status, createdAt

Table: Loans
PK: LOAN#{loanId}
SK: METADATA
Attributes:
  - userId, amount, tenure, interestRate
  - purpose, status, creditScore
  - disbursedAt, dueDate, repaidAmount
  - emiSchedule: [{date, amount, status}]

PK: USER#{userId}
SK: LOAN#{loanId}
(GSI for user's loans)
```


### 3.7 Government Scheme Integration

#### 3.7.1 Architecture
```
EventBridge (Daily) → Lambda (Scheme Scraper)
                        ↓
                    S3 (Scheme Documents)
                        ↓
                    Bedrock Knowledge Base
                        ↓
                    OpenSearch Serverless
                        ↓
                    Bedrock Agent (Scheme Advisor)
```

#### 3.7.2 AWS Services Used
- **AWS Lambda:** Scheme data ingestion, eligibility checking
- **Amazon S3:** Scheme documents and PDFs
- **Amazon Bedrock:** Knowledge Base with RAG for scheme recommendations
- **Amazon OpenSearch Serverless:** Vector search
- **Amazon Textract:** PDF extraction for scheme documents
- **Amazon DynamoDB:** User applications tracking

#### 3.7.3 Bedrock Knowledge Base Configuration
```yaml
Knowledge Base: GovernmentSchemes
Data Sources:
  - S3 Bucket: s3://khetiq-schemes/
  - File Types: PDF, TXT, HTML
  - Update Frequency: Daily
Embeddings Model: Amazon Titan Embeddings G1
Vector Store: OpenSearch Serverless
Chunking Strategy:
  - Max tokens: 500
  - Overlap: 20%
Metadata:
  - scheme_name, state, eligibility_criteria
  - benefit_amount, application_deadline
```

#### 3.7.4 Scheme Recommendation Agent
```python
# Bedrock Agent: SchemeAdvisor
# Action Groups:
#   - CheckEligibility: Lambda validates user against criteria
#   - CalculateBenefit: Lambda computes expected benefit
#   - GenerateApplication: Lambda pre-fills application form

def recommend_schemes(user_profile):
    agent_response = bedrock_agent.invoke(
        agentId="scheme-advisor",
        sessionId=user_id,
        inputText=f"""
        Find all government schemes for:
        - Farmer with {user_profile['land_size']} acres
        - Growing {user_profile['crops']}
        - Located in {user_profile['state']}
        - Annual income: {user_profile['income']}
        """
    )
    
    return {
        "eligible_schemes": agent_response["schemes"],
        "total_benefit": agent_response["total_amount"],
        "application_links": agent_response["links"]
    }
```

### 3.8 Transport & Logistics

#### 3.8.1 Architecture
```
API Gateway → Lambda (Transport Service)
                ↓
            DynamoDB (Jobs, Bids, Deliveries)
                ↓
            Amazon Location Service (Route Optimization)
                ↓
            EventBridge (Delivery Events)
```

#### 3.8.2 AWS Services Used
- **AWS Lambda:** Job matching, bidding, tracking
- **Amazon DynamoDB:** Jobs and delivery records
- **Amazon Location Service:** 
  - Geocoding for addresses
  - Route calculation
  - Geofencing for delivery zones
  - Tracking with device positions
- **Amazon SNS:** Real-time delivery updates
- **Amazon S3:** Proof of delivery images

#### 3.8.3 Route Optimization
```python
import boto3

location_client = boto3.client('location')

def optimize_route(pickup, delivery, waypoints=[]):
    response = location_client.calculate_route(
        CalculatorName='KhetIQRouteCalculator',
        DeparturePosition=[pickup['lon'], pickup['lat']],
        DestinationPosition=[delivery['lon'], delivery['lat']],
        WaypointPositions=waypoints,
        TravelMode='Truck',
        OptimizeFor='FastestRoute',
        DistanceUnit='Kilometers'
    )
    
    return {
        "distance": response['Summary']['Distance'],
        "duration": response['Summary']['DurationSeconds'],
        "route": response['Legs'],
        "fuel_estimate": calculate_fuel_cost(response['Summary']['Distance'])
    }
```

#### 3.8.4 Real-Time Tracking
```python
# Transporter app sends location updates
def update_location(delivery_id, lat, lon):
    location_client.batch_update_device_position(
        TrackerName='KhetIQTracker',
        Updates=[{
            'DeviceId': delivery_id,
            'Position': [lon, lat],
            'SampleTime': datetime.now()
        }]
    )
    
    # Check geofence entry/exit
    geofence_response = location_client.batch_evaluate_geofences(
        CollectionName='DeliveryZones',
        DevicePositionUpdates=[{
            'DeviceId': delivery_id,
            'Position': [lon, lat],
            'SampleTime': datetime.now()
        }]
    )
    
    # Trigger notifications on geofence events
    if geofence_response['Errors'] == []:
        notify_delivery_milestone(delivery_id, "Arrived at destination")
```


### 3.9 WhatsApp Integration

#### 3.9.1 Architecture
```
WhatsApp Business API → API Gateway → Lambda (WhatsApp Handler)
                                        ↓
                                    Message Router
                                        ↓
                        ┌───────────────┼───────────────┐
                        ↓               ↓               ↓
                Price Service    Disease Service   Order Service
                        ↓               ↓               ↓
                    Bedrock Agent (Conversational AI)
                        ↓
                    Response Formatter
                        ↓
                WhatsApp Business API
```

#### 3.9.2 AWS Services Used
- **AWS Lambda:** Message handling and routing
- **Amazon API Gateway:** Webhook endpoint
- **Amazon Bedrock:** Conversational AI for natural language queries
- **Amazon S3:** Media storage (images sent via WhatsApp)
- **Amazon Rekognition:** Image analysis for disease diagnosis
- **Amazon DynamoDB:** Session management

#### 3.9.3 Message Handling Flow
```python
def handle_whatsapp_message(event):
    message = parse_whatsapp_webhook(event)
    user_phone = message['from']
    message_type = message['type']  # text, image, audio
    
    # Get or create session
    session = get_user_session(user_phone)
    
    if message_type == 'text':
        # Route to Bedrock Agent
        response = bedrock_agent.invoke(
            agentId="whatsapp-assistant",
            sessionId=session['id'],
            inputText=message['text']
        )
        send_whatsapp_message(user_phone, response['output'])
    
    elif message_type == 'image':
        # Download image to S3
        image_key = download_whatsapp_media(message['media_id'])
        
        # Trigger disease diagnosis
        diagnosis = diagnose_crop_disease(image_key)
        
        # Format response with treatment
        response = format_diagnosis_response(diagnosis)
        send_whatsapp_message(user_phone, response)
    
    elif message_type == 'audio':
        # Transcribe audio
        text = transcribe_audio(message['media_id'])
        # Process as text message
        handle_text_query(user_phone, text, session)
```

#### 3.9.4 Interactive Message Templates
```python
# Price inquiry response with buttons
def send_price_response(phone, crop_prices):
    template = {
        "type": "interactive",
        "interactive": {
            "type": "button",
            "body": {
                "text": f"Today's prices:\n{format_prices(crop_prices)}"
            },
            "action": {
                "buttons": [
                    {"type": "reply", "reply": {"id": "create_listing", "title": "Sell Now"}},
                    {"type": "reply", "reply": {"id": "set_alert", "title": "Set Alert"}},
                    {"type": "reply", "reply": {"id": "forecast", "title": "7-Day Forecast"}}
                ]
            }
        }
    }
    send_whatsapp_template(phone, template)
```

### 3.10 IVR System (Amazon Connect)

#### 3.10.1 Architecture
```
Phone Call → Amazon Connect
                ↓
            Contact Flow
                ↓
        ┌───────┴───────┐
        ↓               ↓
    Lex Bot      Lambda Functions
        ↓               ↓
    Bedrock      DynamoDB/APIs
        ↓
    Polly (Voice Response)
```

#### 3.10.2 AWS Services Used
- **Amazon Connect:** Cloud contact center
- **Amazon Lex:** Voice bot for intent recognition
- **Amazon Bedrock:** Advanced conversational AI
- **Amazon Polly:** Text-to-speech in regional languages
- **AWS Lambda:** Business logic integration
- **Amazon DynamoDB:** Call logs and user data

#### 3.10.3 Contact Flow Design
```yaml
Contact Flow: KhetIQ Main Menu
Entry Point: Phone number
Steps:
  1. Play Prompt: "Welcome to KhetIQ. Press 1 for prices, 2 for orders, 3 for expert help"
  2. Get Customer Input: DTMF or voice
  3. Branch:
      - Option 1: Transfer to Price Inquiry Flow
      - Option 2: Transfer to Order Status Flow
      - Option 3: Transfer to Agronomist Queue
      - Voice Input: Invoke Lex Bot
  4. Lex Bot: Natural language understanding
  5. Lambda: Execute business logic
  6. Play Prompt: Response via Polly
  7. Loop or Disconnect
```

#### 3.10.4 Lex Bot Configuration
```json
{
  "name": "KhetIQVoiceBot",
  "intents": [
    {
      "name": "GetMandiPrice",
      "sampleUtterances": [
        "What is the price of {crop}",
        "Tell me {crop} rate",
        "{crop} ka bhav batao"
      ],
      "slots": [
        {"name": "crop", "type": "CropType", "required": true}
      ],
      "fulfillment": {
        "type": "Lambda",
        "lambdaArn": "arn:aws:lambda:...:function:GetPrices"
      }
    },
    {
      "name": "CheckOrderStatus",
      "sampleUtterances": [
        "Where is my order",
        "Order status",
        "Mera order kahan hai"
      ],
      "fulfillment": {
        "type": "Lambda",
        "lambdaArn": "arn:aws:lambda:...:function:GetOrderStatus"
      }
    }
  ]
}
```


### 3.11 Admin Dashboard & Analytics

#### 3.11.1 Architecture
```
Web Portal → CloudFront → API Gateway → Lambda
                                          ↓
                                      DynamoDB
                                          ↓
                                    QuickSight
                                          ↓
                                    S3 (Data Lake)
```

#### 3.11.2 AWS Services Used
- **Amazon QuickSight:** Business intelligence dashboards
- **AWS Lambda:** Data aggregation and APIs
- **Amazon DynamoDB:** Operational data
- **Amazon S3:** Data lake for analytics
- **AWS Glue:** ETL jobs for data transformation
- **Amazon Athena:** SQL queries on S3 data
- **Amazon CloudWatch:** System metrics

#### 3.11.3 QuickSight Dashboards

**Executive Dashboard:**
- Total users, MAU, retention rate
- GMV, transaction volume, revenue
- Geographic distribution map
- Growth trends (daily, weekly, monthly)

**Marketplace Analytics:**
- Active listings, conversion rate
- Average transaction value
- Top crops by volume and value
- Buyer-farmer matching efficiency

**AI Performance Dashboard:**
- Disease detection accuracy
- Price prediction MAPE
- Voice assistant success rate
- Model latency and token usage

**Financial Dashboard:**
- Wallet balance distribution
- Loan portfolio (disbursed, outstanding, NPAs)
- Credit score distribution
- Payment gateway success rate

#### 3.11.4 Data Pipeline
```
DynamoDB Streams → Lambda (Transform) → Kinesis Firehose → S3
                                                              ↓
                                                        Glue Crawler
                                                              ↓
                                                        Glue Catalog
                                                              ↓
                                                    Athena / QuickSight
```

#### 3.11.5 Fraud Detection (SageMaker)
```python
# Model: Random Cut Forest (Anomaly Detection)
# Features:
#   - Transaction patterns (frequency, amount, time)
#   - User behavior (login locations, device changes)
#   - Listing patterns (duplicate images, unrealistic prices)
#   - Review patterns (velocity, sentiment)

# Real-time Inference
def detect_fraud(transaction):
    features = extract_features(transaction)
    
    response = sagemaker_runtime.invoke_endpoint(
        EndpointName='fraud-detection-endpoint',
        ContentType='application/json',
        Body=json.dumps(features)
    )
    
    anomaly_score = json.loads(response['Body'].read())['score']
    
    if anomaly_score > 0.8:
        # High risk - block and alert
        block_transaction(transaction['id'])
        notify_admin(transaction, anomaly_score)
    elif anomaly_score > 0.5:
        # Medium risk - flag for review
        flag_for_review(transaction['id'])
    
    return anomaly_score
```

---

## 4. DATA ARCHITECTURE

### 4.1 DynamoDB Table Design

#### 4.1.1 Single-Table Design Pattern
```
Table: KhetIQ-Main
Partition Key: PK (String)
Sort Key: SK (String)
GSI1: GSI1PK, GSI1SK
GSI2: GSI2PK, GSI2SK
GSI3: GSI3PK, GSI3SK

Access Patterns:
1. Get user by userId: PK=USER#{userId}, SK=PROFILE
2. Get user by phone: GSI1PK=PHONE#{phone}, GSI1SK=USER
3. Get farmer's listings: PK=FARMER#{farmerId}, SK begins_with LISTING#
4. Get listings by crop: GSI2PK=CROP#{cropType}, GSI2SK=LISTING#{timestamp}
5. Get buyer's offers: PK=BUYER#{buyerId}, SK begins_with OFFER#
6. Get order by orderId: PK=ORDER#{orderId}, SK=METADATA
7. Get user's transactions: PK=USER#{userId}, SK begins_with TXN#
8. Get disease cases by farmer: PK=FARMER#{farmerId}, SK begins_with CASE#
9. Get agronomist's cases: GSI3PK=AGRONOMIST#{agronomistId}, GSI3SK=CASE#
```

#### 4.1.2 Sample Items
```json
// User Profile
{
  "PK": "USER#123",
  "SK": "PROFILE",
  "userId": "123",
  "name": "Ramesh Kumar",
  "phone": "+919876543210",
  "email": "ramesh@example.com",
  "role": "FARMER",
  "language": "hi",
  "location": {"lat": 17.385, "lon": 78.486, "address": "Hyderabad, Telangana"},
  "kycStatus": "VERIFIED",
  "walletBalance": 15000,
  "creditScore": 720,
  "GSI1PK": "PHONE#+919876543210",
  "GSI1SK": "USER"
}

// Crop Listing
{
  "PK": "LISTING#L001",
  "SK": "METADATA",
  "listingId": "L001",
  "farmerId": "123",
  "cropType": "RICE",
  "variety": "Basmati",
  "quantity": 50,
  "unit": "QUINTAL",
  "price": 2500,
  "quality": "A",
  "organic": true,
  "images": ["s3://khetiq/listings/L001/img1.jpg"],
  "location": {"lat": 17.385, "lon": 78.486},
  "status": "ACTIVE",
  "createdAt": "2026-02-15T10:00:00Z",
  "expiresAt": "2026-03-15T10:00:00Z",
  "GSI2PK": "CROP#RICE",
  "GSI2SK": "LISTING#2026-02-15T10:00:00Z"
}
```


### 4.2 S3 Bucket Structure
```
s3://khetiq-production/
├── users/
│   ├── {userId}/
│   │   ├── kyc/
│   │   │   ├── aadhaar.pdf
│   │   │   └── land_document.pdf
│   │   └── profile/
│   │       └── avatar.jpg
├── listings/
│   └── {listingId}/
│       ├── img1.jpg
│       ├── img2.jpg
│       └── img3.jpg
├── disease-cases/
│   └── {caseId}/
│       ├── photo1.jpg
│       └── photo2.jpg
├── deliveries/
│   └── {deliveryId}/
│       └── proof.jpg
├── schemes/
│   ├── central/
│   │   └── pm-kisan.pdf
│   └── state/
│       └── telangana/
│           └── rythu-bandhu.pdf
├── knowledge-base/
│   ├── crop-guides/
│   ├── disease-treatments/
│   └── best-practices/
└── analytics/
    ├── raw/
    ├── processed/
    └── reports/

Lifecycle Policies:
- users/*/kyc/: Transition to Glacier after 90 days
- listings/: Delete after 180 days
- disease-cases/: Transition to IA after 30 days
- analytics/raw/: Delete after 90 days
```

### 4.3 OpenSearch Serverless Collections

#### 4.3.1 Listings Search Collection
```json
{
  "name": "khetiq-listings",
  "type": "SEARCH",
  "indexMappings": {
    "properties": {
      "listingId": {"type": "keyword"},
      "cropType": {"type": "keyword"},
      "variety": {"type": "text"},
      "description": {"type": "text"},
      "location": {"type": "geo_point"},
      "price": {"type": "float"},
      "quantity": {"type": "integer"},
      "quality": {"type": "keyword"},
      "organic": {"type": "boolean"},
      "createdAt": {"type": "date"}
    }
  }
}
```

#### 4.3.2 Knowledge Base Vector Collection
```json
{
  "name": "khetiq-knowledge",
  "type": "VECTORSEARCH",
  "indexMappings": {
    "properties": {
      "embedding": {
        "type": "knn_vector",
        "dimension": 1536,
        "method": {
          "name": "hnsw",
          "engine": "faiss"
        }
      },
      "text": {"type": "text"},
      "metadata": {
        "type": "object",
        "properties": {
          "source": {"type": "keyword"},
          "category": {"type": "keyword"},
          "language": {"type": "keyword"}
        }
      }
    }
  }
}
```

---

## 5. SECURITY ARCHITECTURE

### 5.1 Authentication & Authorization

#### 5.1.1 Cognito User Pool Configuration
```json
{
  "UserPoolName": "KhetIQ-Users",
  "Policies": {
    "PasswordPolicy": {
      "MinimumLength": 8,
      "RequireUppercase": false,
      "RequireLowercase": false,
      "RequireNumbers": true,
      "RequireSymbols": false
    }
  },
  "MfaConfiguration": "OPTIONAL",
  "AccountRecoverySetting": {
    "RecoveryMechanisms": [
      {"Name": "verified_phone_number", "Priority": 1},
      {"Name": "verified_email", "Priority": 2}
    ]
  },
  "Schema": [
    {"Name": "phone_number", "Required": true},
    {"Name": "email", "Required": false},
    {"Name": "custom:role", "AttributeDataType": "String"},
    {"Name": "custom:language", "AttributeDataType": "String"}
  ],
  "LambdaTriggers": {
    "PreSignUp": "arn:aws:lambda:...:function:PreSignUpValidation",
    "PostConfirmation": "arn:aws:lambda:...:function:CreateUserProfile",
    "PreTokenGeneration": "arn:aws:lambda:...:function:AddCustomClaims"
  }
}
```

#### 5.1.2 IAM Roles & Policies
```yaml
# Lambda Execution Role
LambdaExecutionRole:
  Policies:
    - DynamoDBCrudPolicy
    - S3ReadWritePolicy
    - BedrockInvokePolicy
    - RekognitionInvokePolicy
    - SageMakerInvokePolicy
    - SNSPublishPolicy
    - SecretsManagerReadPolicy

# Cognito Identity Pool Roles
AuthenticatedRole:
  Policies:
    - S3PresignedUrlPolicy (user's own folder)
    - APIGatewayInvokePolicy
    - IoTPublishPolicy (for real-time updates)

UnauthenticatedRole:
  Policies:
    - APIGatewayInvokePolicy (limited endpoints)
```

### 5.2 Data Encryption

#### 5.2.1 Encryption at Rest
- **DynamoDB:** AWS-managed KMS keys
- **S3:** SSE-S3 for general data, SSE-KMS for sensitive data (KYC)
- **RDS (if used):** Encrypted with KMS
- **Secrets Manager:** Automatic encryption with KMS

#### 5.2.2 Encryption in Transit
- **API Gateway:** TLS 1.3 only
- **CloudFront:** HTTPS required, HTTP redirects
- **Certificate:** AWS Certificate Manager (ACM)

### 5.3 Network Security

#### 5.3.1 VPC Configuration (if needed)
```
VPC: 10.0.0.0/16
├── Public Subnets: 10.0.1.0/24, 10.0.2.0/24
│   └── NAT Gateways
├── Private Subnets: 10.0.10.0/24, 10.0.11.0/24
│   └── Lambda functions (VPC-enabled)
└── Security Groups:
    ├── Lambda-SG: Outbound only
    └── VPC-Endpoint-SG: HTTPS from Lambda
```

#### 5.3.2 AWS WAF Rules
```json
{
  "Name": "KhetIQ-WAF",
  "Rules": [
    {
      "Name": "RateLimitRule",
      "Priority": 1,
      "Statement": {
        "RateBasedStatement": {
          "Limit": 2000,
          "AggregateKeyType": "IP"
        }
      },
      "Action": {"Block": {}}
    },
    {
      "Name": "GeoBlockRule",
      "Priority": 2,
      "Statement": {
        "GeoMatchStatement": {
          "CountryCodes": ["IN"]
        }
      },
      "Action": {"Allow": {}}
    },
    {
      "Name": "SQLInjectionRule",
      "Priority": 3,
      "Statement": {
        "ManagedRuleGroupStatement": {
          "VendorName": "AWS",
          "Name": "AWSManagedRulesSQLiRuleSet"
        }
      },
      "Action": {"Block": {}}
    }
  ]
}
```


### 5.4 Compliance & Auditing

#### 5.4.1 CloudTrail Configuration
```json
{
  "Name": "KhetIQ-Audit-Trail",
  "S3BucketName": "khetiq-audit-logs",
  "IncludeGlobalServiceEvents": true,
  "IsMultiRegionTrail": true,
  "EnableLogFileValidation": true,
  "EventSelectors": [
    {
      "ReadWriteType": "All",
      "IncludeManagementEvents": true,
      "DataResources": [
        {
          "Type": "AWS::S3::Object",
          "Values": ["arn:aws:s3:::khetiq-production/*"]
        },
        {
          "Type": "AWS::DynamoDB::Table",
          "Values": ["arn:aws:dynamodb:*:*:table/KhetIQ-*"]
        }
      ]
    }
  ]
}
```

#### 5.4.2 Data Privacy Controls
- **User Consent:** Explicit consent for data collection
- **Right to Access:** API endpoint for data export
- **Right to Deletion:** Lambda function for account deletion
- **Data Minimization:** Collect only necessary data
- **Anonymization:** Remove PII from analytics data

---

## 6. SCALABILITY & PERFORMANCE

### 6.1 Auto-Scaling Configuration

#### 6.1.1 Lambda Concurrency
```yaml
Functions:
  UserService:
    ReservedConcurrency: 100
    ProvisionedConcurrency: 10
  
  MarketplaceService:
    ReservedConcurrency: 200
    ProvisionedConcurrency: 20
  
  VoiceAssistant:
    ReservedConcurrency: 150
    ProvisionedConcurrency: 15
  
  DiseaseDetection:
    ReservedConcurrency: 100
    ProvisionedConcurrency: 10
```

#### 6.1.2 DynamoDB Capacity
```json
{
  "TableName": "KhetIQ-Main",
  "BillingMode": "PAY_PER_REQUEST",
  "StreamSpecification": {
    "StreamEnabled": true,
    "StreamViewType": "NEW_AND_OLD_IMAGES"
  },
  "PointInTimeRecoverySpecification": {
    "PointInTimeRecoveryEnabled": true
  },
  "GlobalSecondaryIndexes": [
    {
      "IndexName": "GSI1",
      "KeySchema": [
        {"AttributeName": "GSI1PK", "KeyType": "HASH"},
        {"AttributeName": "GSI1SK", "KeyType": "RANGE"}
      ],
      "Projection": {"ProjectionType": "ALL"}
    }
  ]
}
```

#### 6.1.3 API Gateway Throttling
```yaml
UsagePlan:
  Throttle:
    BurstLimit: 5000
    RateLimit: 2000
  Quota:
    Limit: 1000000
    Period: MONTH
  
ApiStages:
  - ApiId: !Ref KhetIQAPI
    Stage: prod
    Throttle:
      "/marketplace/search":
        BurstLimit: 1000
        RateLimit: 500
      "/voice/transcribe":
        BurstLimit: 500
        RateLimit: 200
```

### 6.2 Caching Strategy

#### 6.2.1 CloudFront Distribution
```json
{
  "DistributionConfig": {
    "Origins": [
      {
        "Id": "API-Gateway",
        "DomainName": "api.khetiq.ai",
        "CustomOriginConfig": {
          "HTTPSPort": 443,
          "OriginProtocolPolicy": "https-only"
        }
      },
      {
        "Id": "S3-Static",
        "DomainName": "khetiq-static.s3.amazonaws.com",
        "S3OriginConfig": {
          "OriginAccessIdentity": "origin-access-identity/cloudfront/..."
        }
      }
    ],
    "DefaultCacheBehavior": {
      "TargetOriginId": "API-Gateway",
      "ViewerProtocolPolicy": "redirect-to-https",
      "AllowedMethods": ["GET", "HEAD", "OPTIONS", "PUT", "POST", "PATCH", "DELETE"],
      "CachedMethods": ["GET", "HEAD", "OPTIONS"],
      "ForwardedValues": {
        "QueryString": true,
        "Headers": ["Authorization"],
        "Cookies": {"Forward": "none"}
      },
      "MinTTL": 0,
      "DefaultTTL": 300,
      "MaxTTL": 3600
    },
    "CacheBehaviors": [
      {
        "PathPattern": "/prices/*",
        "TargetOriginId": "API-Gateway",
        "MinTTL": 300,
        "DefaultTTL": 600,
        "MaxTTL": 3600
      },
      {
        "PathPattern": "/static/*",
        "TargetOriginId": "S3-Static",
        "MinTTL": 86400,
        "DefaultTTL": 86400,
        "MaxTTL": 31536000
      }
    ]
  }
}
```

#### 6.2.2 DynamoDB DAX Cluster
```yaml
DAXCluster:
  ClusterName: khetiq-dax
  NodeType: dax.t3.small
  ReplicationFactor: 3
  SubnetGroupName: khetiq-dax-subnet-group
  SecurityGroupIds:
    - !Ref DAXSecurityGroup
  
  # Cache TTL
  ParameterGroup:
    query-ttl-millis: 300000  # 5 minutes
    record-ttl-millis: 300000  # 5 minutes
```

### 6.3 Performance Optimization

#### 6.3.1 Lambda Optimization
```python
# Cold start optimization
import json
import boto3

# Initialize clients outside handler
dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('KhetIQ-Main')
bedrock = boto3.client('bedrock-runtime')

# Connection pooling
from botocore.config import Config
config = Config(
    max_pool_connections=50,
    retries={'max_attempts': 3}
)

def handler(event, context):
    # Warm start - reuse connections
    # Process request
    pass
```

#### 6.3.2 Batch Processing
```python
# Batch write to DynamoDB
def batch_create_listings(listings):
    with table.batch_writer() as batch:
        for listing in listings:
            batch.put_item(Item=listing)

# Batch read from DynamoDB
def batch_get_users(user_ids):
    response = dynamodb.batch_get_item(
        RequestItems={
            'KhetIQ-Main': {
                'Keys': [{'PK': f'USER#{uid}', 'SK': 'PROFILE'} for uid in user_ids]
            }
        }
    )
    return response['Responses']['KhetIQ-Main']
```


---

## 7. MONITORING & OBSERVABILITY

### 7.1 CloudWatch Dashboards

#### 7.1.1 Application Metrics
```json
{
  "DashboardName": "KhetIQ-Application",
  "Widgets": [
    {
      "type": "metric",
      "properties": {
        "metrics": [
          ["AWS/Lambda", "Invocations", {"stat": "Sum"}],
          [".", "Errors", {"stat": "Sum"}],
          [".", "Duration", {"stat": "Average"}],
          [".", "ConcurrentExecutions", {"stat": "Maximum"}]
        ],
        "period": 300,
        "stat": "Average",
        "region": "ap-south-1",
        "title": "Lambda Performance"
      }
    },
    {
      "type": "metric",
      "properties": {
        "metrics": [
          ["AWS/DynamoDB", "ConsumedReadCapacityUnits", {"stat": "Sum"}],
          [".", "ConsumedWriteCapacityUnits", {"stat": "Sum"}],
          [".", "UserErrors", {"stat": "Sum"}],
          [".", "SystemErrors", {"stat": "Sum"}]
        ],
        "title": "DynamoDB Performance"
      }
    },
    {
      "type": "metric",
      "properties": {
        "metrics": [
          ["AWS/ApiGateway", "Count", {"stat": "Sum"}],
          [".", "4XXError", {"stat": "Sum"}],
          [".", "5XXError", {"stat": "Sum"}],
          [".", "Latency", {"stat": "Average"}]
        ],
        "title": "API Gateway Metrics"
      }
    }
  ]
}
```

#### 7.1.2 AI/ML Metrics
```json
{
  "DashboardName": "KhetIQ-AI-Performance",
  "Widgets": [
    {
      "type": "metric",
      "properties": {
        "metrics": [
          ["KhetIQ/Bedrock", "TokensUsed", {"stat": "Sum"}],
          [".", "ResponseTime", {"stat": "Average"}],
          [".", "ErrorRate", {"stat": "Average"}]
        ],
        "title": "Bedrock Usage"
      }
    },
    {
      "type": "metric",
      "properties": {
        "metrics": [
          ["KhetIQ/Rekognition", "InferenceTime", {"stat": "Average"}],
          [".", "Confidence", {"stat": "Average"}],
          [".", "LowConfidenceRate", {"stat": "Average"}]
        ],
        "title": "Disease Detection Performance"
      }
    },
    {
      "type": "metric",
      "properties": {
        "metrics": [
          ["KhetIQ/SageMaker", "ModelLatency", {"stat": "Average"}],
          [".", "PredictionAccuracy", {"stat": "Average"}]
        ],
        "title": "ML Model Performance"
      }
    }
  ]
}
```

### 7.2 CloudWatch Alarms

```yaml
Alarms:
  HighErrorRate:
    MetricName: Errors
    Namespace: AWS/Lambda
    Statistic: Sum
    Period: 300
    EvaluationPeriods: 2
    Threshold: 10
    ComparisonOperator: GreaterThanThreshold
    AlarmActions:
      - !Ref SNSAlertTopic
  
  HighLatency:
    MetricName: Duration
    Namespace: AWS/Lambda
    Statistic: Average
    Period: 300
    EvaluationPeriods: 2
    Threshold: 3000
    ComparisonOperator: GreaterThanThreshold
    AlarmActions:
      - !Ref SNSAlertTopic
  
  DynamoDBThrottling:
    MetricName: UserErrors
    Namespace: AWS/DynamoDB
    Statistic: Sum
    Period: 60
    EvaluationPeriods: 2
    Threshold: 5
    ComparisonOperator: GreaterThanThreshold
    AlarmActions:
      - !Ref SNSAlertTopic
  
  HighCostAlert:
    MetricName: EstimatedCharges
    Namespace: AWS/Billing
    Statistic: Maximum
    Period: 21600
    EvaluationPeriods: 1
    Threshold: 1000
    ComparisonOperator: GreaterThanThreshold
    AlarmActions:
      - !Ref SNSAlertTopic
```

### 7.3 X-Ray Tracing

```python
from aws_xray_sdk.core import xray_recorder
from aws_xray_sdk.core import patch_all

# Patch all supported libraries
patch_all()

@xray_recorder.capture('process_listing')
def create_listing(listing_data):
    # Subsegment for DynamoDB
    with xray_recorder.capture('dynamodb_put'):
        table.put_item(Item=listing_data)
    
    # Subsegment for Bedrock
    with xray_recorder.capture('bedrock_pricing'):
        price_suggestion = get_price_suggestion(listing_data)
    
    # Subsegment for S3
    with xray_recorder.capture('s3_upload'):
        upload_images(listing_data['images'])
    
    return listing_data
```

### 7.4 Custom Metrics

```python
import boto3
from datetime import datetime

cloudwatch = boto3.client('cloudwatch')

def publish_custom_metric(metric_name, value, unit='Count'):
    cloudwatch.put_metric_data(
        Namespace='KhetIQ/Application',
        MetricData=[
            {
                'MetricName': metric_name,
                'Value': value,
                'Unit': unit,
                'Timestamp': datetime.utcnow(),
                'Dimensions': [
                    {'Name': 'Environment', 'Value': 'Production'},
                    {'Name': 'Service', 'Value': 'Marketplace'}
                ]
            }
        ]
    )

# Usage examples
publish_custom_metric('ListingCreated', 1)
publish_custom_metric('TransactionValue', 25000, 'None')
publish_custom_metric('DiseaseDetectionAccuracy', 0.92, 'Percent')
```

---

## 8. DISASTER RECOVERY & BACKUP

### 8.1 Backup Strategy

#### 8.1.1 DynamoDB Backups
```yaml
BackupPlan:
  BackupPlanName: KhetIQ-DynamoDB-Backup
  BackupPlanRule:
    RuleName: DailyBackup
    TargetBackupVault: Default
    ScheduleExpression: "cron(0 2 * * ? *)"  # 2 AM daily
    StartWindowMinutes: 60
    CompletionWindowMinutes: 120
    Lifecycle:
      DeleteAfterDays: 35
      MoveToColdStorageAfterDays: 7
  
  PointInTimeRecovery:
    Enabled: true
    RetentionPeriod: 35 days
```

#### 8.1.2 S3 Versioning & Replication
```json
{
  "VersioningConfiguration": {
    "Status": "Enabled"
  },
  "ReplicationConfiguration": {
    "Role": "arn:aws:iam::...:role/S3ReplicationRole",
    "Rules": [
      {
        "Status": "Enabled",
        "Priority": 1,
        "Filter": {"Prefix": ""},
        "Destination": {
          "Bucket": "arn:aws:s3:::khetiq-backup-mumbai",
          "ReplicationTime": {
            "Status": "Enabled",
            "Time": {"Minutes": 15}
          },
          "Metrics": {
            "Status": "Enabled",
            "EventThreshold": {"Minutes": 15}
          }
        }
      }
    ]
  },
  "LifecycleConfiguration": {
    "Rules": [
      {
        "Id": "ArchiveOldVersions",
        "Status": "Enabled",
        "NoncurrentVersionTransitions": [
          {
            "NoncurrentDays": 30,
            "StorageClass": "GLACIER"
          }
        ],
        "NoncurrentVersionExpiration": {
          "NoncurrentDays": 90
        }
      }
    ]
  }
}
```

### 8.2 Disaster Recovery Plan

#### 8.2.1 RTO & RPO Targets
- **RTO (Recovery Time Objective):** 4 hours
- **RPO (Recovery Point Objective):** 1 hour

#### 8.2.2 Multi-Region Architecture
```
Primary Region: ap-south-1 (Mumbai)
DR Region: ap-southeast-1 (Singapore)

Active-Passive Setup:
- DynamoDB Global Tables (active-active for reads)
- S3 Cross-Region Replication
- Lambda functions deployed in both regions
- Route 53 health checks with failover routing
```

#### 8.2.3 Failover Procedure
```yaml
Route53HealthCheck:
  Type: HTTPS
  ResourcePath: /health
  FullyQualifiedDomainName: api.khetiq.ai
  Port: 443
  RequestInterval: 30
  FailureThreshold: 3

Route53RecordSet:
  Type: A
  Name: api.khetiq.ai
  SetIdentifier: Primary
  Failover: PRIMARY
  AliasTarget:
    DNSName: !GetAtt PrimaryAPIGateway.DistributionDomainName
    HostedZoneId: Z2FDTNDATAQYW2
  HealthCheckId: !Ref HealthCheck

Route53RecordSetDR:
  Type: A
  Name: api.khetiq.ai
  SetIdentifier: Secondary
  Failover: SECONDARY
  AliasTarget:
    DNSName: !GetAtt DRAPIGateway.DistributionDomainName
    HostedZoneId: Z2FDTNDATAQYW2
```


---

## 9. COST OPTIMIZATION

### 9.1 Cost Breakdown (Estimated Monthly)

```
Service                          Usage                    Cost (USD)
─────────────────────────────────────────────────────────────────────
Lambda                          50M invocations           $10
API Gateway                     50M requests              $175
DynamoDB                        On-demand (10GB)          $50
S3                              100GB storage             $2.30
CloudFront                      500GB transfer            $42.50
Bedrock (Claude)                5M tokens                 $150
Rekognition                     100K images               $100
SageMaker (Inference)           10K predictions           $50
Polly                           5M characters             $20
Transcribe                      1000 hours                $60
Cognito                         50K MAU                   $275
SNS                             1M messages               $0.50
SQS                             10M requests              $4
EventBridge                     10M events                $10
Secrets Manager                 10 secrets                $4
CloudWatch                      Logs + Metrics            $50
Location Service                100K requests             $35
Connect (IVR)                   1000 minutes              $10
─────────────────────────────────────────────────────────────────────
TOTAL                                                     ~$1,048/month

Per User Cost: $1,048 / 10,000 MAU = $0.10 per MAU
```

### 9.2 Cost Optimization Strategies

#### 9.2.1 Lambda Optimization
```yaml
Strategies:
  - Use ARM64 (Graviton2) for 20% cost savings
  - Right-size memory allocation (128MB-1024MB)
  - Reduce cold starts with provisioned concurrency for critical functions
  - Use Lambda layers for shared dependencies
  - Implement efficient code (reduce execution time)

Example:
  Before: 1024MB, 500ms avg → $0.0000166667 per invocation
  After: 512MB, 300ms avg → $0.0000050000 per invocation
  Savings: 70% per invocation
```

#### 9.2.2 DynamoDB Optimization
```yaml
Strategies:
  - Use on-demand for unpredictable workloads
  - Switch to provisioned capacity with auto-scaling for predictable loads
  - Implement TTL for temporary data
  - Use sparse indexes to reduce storage
  - Compress large attributes

Example:
  On-demand: $1.25 per million writes
  Provisioned (with 70% utilization): $0.47 per million writes
  Savings: 62% with predictable traffic
```

#### 9.2.3 S3 Optimization
```yaml
Strategies:
  - Use Intelligent-Tiering for automatic cost optimization
  - Implement lifecycle policies
  - Compress images before upload
  - Use CloudFront to reduce S3 requests
  - Delete incomplete multipart uploads

Lifecycle Policy:
  - 0-30 days: Standard
  - 31-90 days: Intelligent-Tiering
  - 91-365 days: Glacier Instant Retrieval
  - >365 days: Glacier Deep Archive
```

#### 9.2.4 Bedrock Optimization
```python
# Token optimization strategies
def optimize_bedrock_usage():
    # 1. Use shorter prompts
    # 2. Implement caching for common queries
    # 3. Use streaming for long responses
    # 4. Batch similar requests
    # 5. Use Claude Haiku for simple tasks, Sonnet for complex
    
    # Example: Caching
    cache_key = f"price_query:{crop}:{location}"
    cached_response = redis.get(cache_key)
    if cached_response:
        return cached_response
    
    response = bedrock.invoke_model(...)
    redis.setex(cache_key, 3600, response)  # Cache for 1 hour
    return response
```

#### 9.2.5 Data Transfer Optimization
```yaml
Strategies:
  - Use CloudFront for static content
  - Enable compression (gzip, brotli)
  - Optimize image sizes (WebP format, lazy loading)
  - Use VPC endpoints to avoid NAT gateway costs
  - Batch API calls to reduce requests

Savings:
  - CloudFront: $0.085/GB vs S3 direct: $0.09/GB
  - Compression: 60-80% reduction in transfer size
```

### 9.3 Reserved Capacity Planning

```yaml
Year 1 Commitments (after 3 months of usage analysis):
  
  Lambda:
    - Compute Savings Plans: $50/month commitment
    - Savings: 17% on Lambda and Fargate
  
  DynamoDB:
    - Reserved Capacity: 100 WCU, 500 RCU
    - Commitment: 1 year
    - Savings: 50% vs on-demand
  
  SageMaker:
    - Savings Plans: $100/month commitment
    - Savings: 64% on inference
  
  Total Savings: ~$300/month (30% reduction)
```

---

## 10. DEPLOYMENT ARCHITECTURE

### 10.1 CI/CD Pipeline

```
GitHub Repository
    ↓
GitHub Actions (Trigger on push to main)
    ↓
┌───────────────────────────────────────┐
│  Build Stage                          │
│  - Install dependencies               │
│  - Run unit tests                     │
│  - Run linting                        │
│  - Build Lambda packages              │
│  - Build React Native app             │
└───────────────┬───────────────────────┘
                ↓
┌───────────────────────────────────────┐
│  Test Stage                           │
│  - Integration tests                  │
│  - API tests                          │
│  - Security scanning (Snyk)           │
│  - Code coverage report               │
└───────────────┬───────────────────────┘
                ↓
┌───────────────────────────────────────┐
│  Deploy to Dev                        │
│  - AWS CDK deploy (dev stack)         │
│  - Run smoke tests                    │
└───────────────┬───────────────────────┘
                ↓
        Manual Approval
                ↓
┌───────────────────────────────────────┐
│  Deploy to Staging                    │
│  - AWS CDK deploy (staging stack)     │
│  - Run E2E tests                      │
│  - Performance tests                  │
└───────────────┬───────────────────────┘
                ↓
        Manual Approval
                ↓
┌───────────────────────────────────────┐
│  Deploy to Production                 │
│  - Blue-Green deployment              │
│  - Gradual traffic shift (10% → 100%) │
│  - Monitor metrics                    │
│  - Auto-rollback on errors            │
└───────────────────────────────────────┘
```

### 10.2 Infrastructure as Code (AWS CDK)

```typescript
// lib/khetiq-stack.ts
import * as cdk from 'aws-cdk-lib';
import * as lambda from 'aws-cdk-lib/aws-lambda';
import * as apigateway from 'aws-cdk-lib/aws-apigateway';
import * as dynamodb from 'aws-cdk-lib/aws-dynamodb';
import * as s3 from 'aws-cdk-lib/aws-s3';
import * as cognito from 'aws-cdk-lib/aws-cognito';

export class KhetIQStack extends cdk.Stack {
  constructor(scope: cdk.App, id: string, props?: cdk.StackProps) {
    super(scope, id, props);

    // DynamoDB Table
    const table = new dynamodb.Table(this, 'KhetIQTable', {
      tableName: 'KhetIQ-Main',
      partitionKey: { name: 'PK', type: dynamodb.AttributeType.STRING },
      sortKey: { name: 'SK', type: dynamodb.AttributeType.STRING },
      billingMode: dynamodb.BillingMode.PAY_PER_REQUEST,
      stream: dynamodb.StreamViewType.NEW_AND_OLD_IMAGES,
      pointInTimeRecovery: true,
      removalPolicy: cdk.RemovalPolicy.RETAIN,
    });

    // Add GSIs
    table.addGlobalSecondaryIndex({
      indexName: 'GSI1',
      partitionKey: { name: 'GSI1PK', type: dynamodb.AttributeType.STRING },
      sortKey: { name: 'GSI1SK', type: dynamodb.AttributeType.STRING },
    });

    // S3 Bucket
    const bucket = new s3.Bucket(this, 'KhetIQBucket', {
      bucketName: 'khetiq-production',
      versioned: true,
      encryption: s3.BucketEncryption.S3_MANAGED,
      lifecycleRules: [
        {
          id: 'ArchiveOldVersions',
          noncurrentVersionTransitions: [
            {
              storageClass: s3.StorageClass.GLACIER,
              transitionAfter: cdk.Duration.days(30),
            },
          ],
          noncurrentVersionExpiration: cdk.Duration.days(90),
        },
      ],
    });

    // Cognito User Pool
    const userPool = new cognito.UserPool(this, 'KhetIQUserPool', {
      userPoolName: 'KhetIQ-Users',
      selfSignUpEnabled: true,
      signInAliases: { phone: true, email: true },
      autoVerify: { phone: true },
      passwordPolicy: {
        minLength: 8,
        requireDigits: true,
        requireLowercase: false,
        requireUppercase: false,
        requireSymbols: false,
      },
      mfa: cognito.Mfa.OPTIONAL,
      mfaSecondFactor: { sms: true, otp: true },
    });

    // Lambda Function
    const userServiceFn = new lambda.Function(this, 'UserService', {
      functionName: 'KhetIQ-UserService',
      runtime: lambda.Runtime.NODEJS_18_X,
      handler: 'index.handler',
      code: lambda.Code.fromAsset('lambda/user-service'),
      environment: {
        TABLE_NAME: table.tableName,
        BUCKET_NAME: bucket.bucketName,
        USER_POOL_ID: userPool.userPoolId,
      },
      timeout: cdk.Duration.seconds(30),
      memorySize: 512,
      architecture: lambda.Architecture.ARM_64,
    });

    // Grant permissions
    table.grantReadWriteData(userServiceFn);
    bucket.grantReadWrite(userServiceFn);

    // API Gateway
    const api = new apigateway.RestApi(this, 'KhetIQAPI', {
      restApiName: 'KhetIQ API',
      description: 'KhetIQ Platform API',
      deployOptions: {
        stageName: 'prod',
        throttlingRateLimit: 2000,
        throttlingBurstLimit: 5000,
      },
    });

    const users = api.root.addResource('users');
    users.addMethod('POST', new apigateway.LambdaIntegration(userServiceFn));
    users.addMethod('GET', new apigateway.LambdaIntegration(userServiceFn));
  }
}
```


### 10.3 Environment Configuration

```yaml
Environments:
  Development:
    Region: ap-south-1
    Domain: dev.khetiq.ai
    Features:
      - Debug logging enabled
      - Relaxed CORS
      - Mock external APIs
    Resources:
      - Lambda: 128MB memory
      - DynamoDB: On-demand
      - No CloudFront
  
  Staging:
    Region: ap-south-1
    Domain: staging.khetiq.ai
    Features:
      - Production-like configuration
      - Real external APIs
      - Performance testing
    Resources:
      - Lambda: 512MB memory
      - DynamoDB: On-demand
      - CloudFront enabled
  
  Production:
    Region: ap-south-1 (Primary), ap-southeast-1 (DR)
    Domain: api.khetiq.ai
    Features:
      - Error logging only
      - Strict CORS
      - All security features enabled
    Resources:
      - Lambda: 512-1024MB memory
      - DynamoDB: On-demand with auto-scaling
      - CloudFront with WAF
      - Multi-AZ deployment
```

---

## 11. MOBILE APP ARCHITECTURE

### 11.1 React Native Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Presentation Layer                       │
├─────────────────────────────────────────────────────────────┤
│  Screens/          Components/        Navigation/           │
│  - HomeScreen      - VoiceButton      - AppNavigator        │
│  - MarketScreen    - ListingCard      - AuthNavigator       │
│  - ProfileScreen   - PriceChart       - TabNavigator        │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────┴────────────────────────────────────┐
│                     State Management                         │
├─────────────────────────────────────────────────────────────┤
│  Redux Store                                                 │
│  - userSlice       - marketplaceSlice    - priceSlice       │
│  - authSlice       - diseaseSlice        - walletSlice      │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────┴────────────────────────────────────┐
│                     Business Logic Layer                     │
├─────────────────────────────────────────────────────────────┤
│  Services/                                                   │
│  - AuthService     - MarketplaceService  - VoiceService     │
│  - PriceService    - DiseaseService      - WalletService    │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────┴────────────────────────────────────┐
│                     Data Layer                               │
├─────────────────────────────────────────────────────────────┤
│  API Client        Local Storage         WebSocket          │
│  - Axios           - AsyncStorage        - Socket.io        │
│  - AWS Amplify     - SQLite (offline)    - Real-time        │
└─────────────────────────────────────────────────────────────┘
```

### 11.2 Offline-First Implementation

```typescript
// services/OfflineService.ts
import AsyncStorage from '@react-native-async-storage/async-storage';
import NetInfo from '@react-native-community/netinfo';
import SQLite from 'react-native-sqlite-storage';

class OfflineService {
  private db: SQLite.SQLiteDatabase;
  private syncQueue: Array<SyncOperation> = [];

  async initialize() {
    this.db = await SQLite.openDatabase({ name: 'khetiq.db' });
    await this.createTables();
    this.setupNetworkListener();
  }

  private async createTables() {
    await this.db.executeSql(`
      CREATE TABLE IF NOT EXISTS listings (
        id TEXT PRIMARY KEY,
        data TEXT,
        synced INTEGER DEFAULT 0,
        created_at INTEGER
      )
    `);
    
    await this.db.executeSql(`
      CREATE TABLE IF NOT EXISTS sync_queue (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        operation TEXT,
        entity TEXT,
        data TEXT,
        timestamp INTEGER
      )
    `);
  }

  async saveListingOffline(listing: Listing) {
    // Save to local SQLite
    await this.db.executeSql(
      'INSERT OR REPLACE INTO listings (id, data, synced, created_at) VALUES (?, ?, 0, ?)',
      [listing.id, JSON.stringify(listing), Date.now()]
    );

    // Add to sync queue
    this.syncQueue.push({
      operation: 'CREATE_LISTING',
      entity: 'listing',
      data: listing,
      timestamp: Date.now(),
    });

    // Try to sync if online
    const netInfo = await NetInfo.fetch();
    if (netInfo.isConnected) {
      await this.syncData();
    }
  }

  private setupNetworkListener() {
    NetInfo.addEventListener(state => {
      if (state.isConnected && this.syncQueue.length > 0) {
        this.syncData();
      }
    });
  }

  private async syncData() {
    while (this.syncQueue.length > 0) {
      const operation = this.syncQueue[0];
      
      try {
        await this.executeSync(operation);
        this.syncQueue.shift(); // Remove from queue
        
        // Update synced flag in local DB
        await this.db.executeSql(
          'UPDATE listings SET synced = 1 WHERE id = ?',
          [operation.data.id]
        );
      } catch (error) {
        console.error('Sync failed:', error);
        break; // Stop syncing on error
      }
    }
  }

  private async executeSync(operation: SyncOperation) {
    switch (operation.operation) {
      case 'CREATE_LISTING':
        await MarketplaceService.createListing(operation.data);
        break;
      case 'UPDATE_LISTING':
        await MarketplaceService.updateListing(operation.data);
        break;
      // ... other operations
    }
  }
}

export default new OfflineService();
```

### 11.3 Voice Integration

```typescript
// services/VoiceService.ts
import { Audio } from 'expo-av';
import * as FileSystem from 'expo-file-system';

class VoiceService {
  private recording: Audio.Recording | null = null;
  private sound: Audio.Sound | null = null;
  private websocket: WebSocket | null = null;

  async startRecording() {
    await Audio.requestPermissionsAsync();
    await Audio.setAudioModeAsync({
      allowsRecordingIOS: true,
      playsInSilentModeIOS: true,
    });

    this.recording = new Audio.Recording();
    await this.recording.prepareToRecordAsync(
      Audio.RecordingOptionsPresets.HIGH_QUALITY
    );
    await this.recording.startAsync();
  }

  async stopRecording(): Promise<string> {
    if (!this.recording) return '';

    await this.recording.stopAndUnloadAsync();
    const uri = this.recording.getURI();
    this.recording = null;

    // Upload to S3 and get transcription
    const transcription = await this.transcribeAudio(uri);
    return transcription;
  }

  private async transcribeAudio(uri: string): Promise<string> {
    // Read audio file
    const audioData = await FileSystem.readAsStringAsync(uri, {
      encoding: FileSystem.EncodingType.Base64,
    });

    // Send to backend for transcription
    const response = await fetch(`${API_URL}/voice/transcribe`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${await getAuthToken()}`,
      },
      body: JSON.stringify({
        audio: audioData,
        language: 'hi-IN',
      }),
    });

    const result = await response.json();
    return result.transcription;
  }

  async playAudio(audioUrl: string) {
    const { sound } = await Audio.Sound.createAsync({ uri: audioUrl });
    this.sound = sound;
    await sound.playAsync();
  }

  async connectWebSocket() {
    this.websocket = new WebSocket(`${WS_URL}/voice`);
    
    this.websocket.onopen = () => {
      console.log('WebSocket connected');
    };

    this.websocket.onmessage = (event) => {
      const data = JSON.parse(event.data);
      if (data.type === 'audio_response') {
        this.playAudio(data.audioUrl);
      }
    };
  }

  async sendVoiceQuery(text: string) {
    if (this.websocket?.readyState === WebSocket.OPEN) {
      this.websocket.send(JSON.stringify({
        type: 'voice_query',
        text: text,
        language: 'hi',
      }));
    }
  }
}

export default new VoiceService();
```


---

## 12. TESTING STRATEGY

### 12.1 Testing Pyramid

```
                    ┌─────────────┐
                    │   Manual    │  5%
                    │   Testing   │
                ┌───┴─────────────┴───┐
                │   E2E Tests         │  15%
                │   (Detox, Cypress)  │
            ┌───┴─────────────────────┴───┐
            │   Integration Tests         │  30%
            │   (API, Lambda)             │
        ┌───┴─────────────────────────────┴───┐
        │   Unit Tests                        │  50%
        │   (Jest, React Testing Library)    │
        └─────────────────────────────────────┘
```

### 12.2 Unit Testing

```typescript
// __tests__/services/MarketplaceService.test.ts
import { MarketplaceService } from '../../services/MarketplaceService';
import { mockDynamoDB, mockS3 } from '../mocks/aws';

describe('MarketplaceService', () => {
  beforeEach(() => {
    jest.clearAllMocks();
  });

  describe('createListing', () => {
    it('should create a listing successfully', async () => {
      const listing = {
        cropType: 'RICE',
        quantity: 50,
        price: 2500,
        farmerId: 'F123',
      };

      mockDynamoDB.put.mockResolvedValue({});
      mockS3.upload.mockResolvedValue({ Location: 's3://...' });

      const result = await MarketplaceService.createListing(listing);

      expect(result).toHaveProperty('listingId');
      expect(mockDynamoDB.put).toHaveBeenCalledWith(
        expect.objectContaining({
          TableName: 'KhetIQ-Main',
          Item: expect.objectContaining({
            PK: expect.stringContaining('LISTING#'),
            SK: 'METADATA',
          }),
        })
      );
    });

    it('should handle validation errors', async () => {
      const invalidListing = {
        cropType: '',
        quantity: -10,
      };

      await expect(
        MarketplaceService.createListing(invalidListing)
      ).rejects.toThrow('Invalid listing data');
    });
  });
});
```

### 12.3 Integration Testing

```typescript
// __tests__/integration/marketplace.test.ts
import request from 'supertest';
import { app } from '../../app';
import { setupTestDB, cleanupTestDB } from '../helpers/db';

describe('Marketplace API Integration', () => {
  beforeAll(async () => {
    await setupTestDB();
  });

  afterAll(async () => {
    await cleanupTestDB();
  });

  describe('POST /listings', () => {
    it('should create a listing and return 201', async () => {
      const response = await request(app)
        .post('/listings')
        .set('Authorization', `Bearer ${testToken}`)
        .send({
          cropType: 'RICE',
          quantity: 50,
          price: 2500,
        })
        .expect(201);

      expect(response.body).toHaveProperty('listingId');
      expect(response.body.cropType).toBe('RICE');
    });

    it('should return 401 without authentication', async () => {
      await request(app)
        .post('/listings')
        .send({ cropType: 'RICE' })
        .expect(401);
    });
  });

  describe('GET /listings/search', () => {
    it('should search listings by crop type', async () => {
      const response = await request(app)
        .get('/listings/search')
        .query({ cropType: 'RICE', location: 'Hyderabad' })
        .expect(200);

      expect(response.body.listings).toBeInstanceOf(Array);
      expect(response.body.listings[0].cropType).toBe('RICE');
    });
  });
});
```

### 12.4 E2E Testing

```typescript
// e2e/marketplace.e2e.ts
import { device, element, by, expect as detoxExpect } from 'detox';

describe('Marketplace Flow', () => {
  beforeAll(async () => {
    await device.launchApp();
  });

  beforeEach(async () => {
    await device.reloadReactNative();
  });

  it('should create a listing successfully', async () => {
    // Login
    await element(by.id('phone-input')).typeText('9876543210');
    await element(by.id('login-button')).tap();
    await element(by.id('otp-input')).typeText('123456');
    await element(by.id('verify-button')).tap();

    // Navigate to create listing
    await element(by.id('marketplace-tab')).tap();
    await element(by.id('create-listing-button')).tap();

    // Fill form
    await element(by.id('crop-type-picker')).tap();
    await element(by.text('Rice')).tap();
    await element(by.id('quantity-input')).typeText('50');
    await element(by.id('price-input')).typeText('2500');

    // Upload image
    await element(by.id('upload-image-button')).tap();
    await element(by.text('Take Photo')).tap();
    // Camera interaction...

    // Submit
    await element(by.id('submit-listing-button')).tap();

    // Verify success
    await detoxExpect(element(by.text('Listing created successfully'))).toBeVisible();
  });

  it('should search and view listings', async () => {
    await element(by.id('marketplace-tab')).tap();
    await element(by.id('search-input')).typeText('Rice');
    await element(by.id('search-button')).tap();

    await waitFor(element(by.id('listing-card-0')))
      .toBeVisible()
      .withTimeout(5000);

    await element(by.id('listing-card-0')).tap();
    await detoxExpect(element(by.id('listing-detail'))).toBeVisible();
  });
});
```

### 12.5 Load Testing

```python
# load_tests/marketplace_load.py
from locust import HttpUser, task, between

class MarketplaceUser(HttpUser):
    wait_time = between(1, 3)
    
    def on_start(self):
        # Login
        response = self.client.post("/auth/login", json={
            "phone": "+919876543210",
            "otp": "123456"
        })
        self.token = response.json()["token"]
        self.headers = {"Authorization": f"Bearer {self.token}"}
    
    @task(3)
    def search_listings(self):
        self.client.get(
            "/listings/search",
            params={"cropType": "RICE", "location": "Hyderabad"},
            headers=self.headers
        )
    
    @task(2)
    def view_listing(self):
        self.client.get(
            f"/listings/{self.listing_id}",
            headers=self.headers
        )
    
    @task(1)
    def create_listing(self):
        self.client.post(
            "/listings",
            json={
                "cropType": "RICE",
                "quantity": 50,
                "price": 2500
            },
            headers=self.headers
        )
    
    @task(1)
    def get_prices(self):
        self.client.get(
            "/prices",
            params={"crop": "RICE", "mandi": "Hyderabad"},
            headers=self.headers
        )

# Run: locust -f marketplace_load.py --host=https://api.khetiq.ai
```

---

## 13. IMPLEMENTATION ROADMAP

### 13.1 Phase 1: MVP (Weeks 1-12) - Hackathon Submission

#### Week 1-2: Foundation
- [ ] AWS account setup and IAM configuration
- [ ] CDK project initialization
- [ ] DynamoDB table design and creation
- [ ] S3 buckets setup with lifecycle policies
- [ ] Cognito user pool configuration
- [ ] API Gateway setup with basic endpoints

#### Week 3-4: Core Services
- [ ] User service (registration, authentication, profile)
- [ ] Marketplace service (CRUD for listings)
- [ ] Price service (mandi price integration)
- [ ] Basic admin dashboard

#### Week 5-6: AI Integration
- [ ] Bedrock setup and KhetSathi agent
- [ ] Rekognition custom labels training (disease detection)
- [ ] Voice integration (Polly + Transcribe)
- [ ] Basic price prediction (SageMaker)

#### Week 7-8: Mobile App
- [ ] React Native project setup
- [ ] Authentication screens
- [ ] Marketplace screens (list, create, view)
- [ ] Voice assistant integration
- [ ] Disease diagnosis feature

#### Week 9-10: WhatsApp & Additional Features
- [ ] WhatsApp Business API integration
- [ ] Notification system (SNS)
- [ ] Order management workflow
- [ ] Payment gateway integration

#### Week 11-12: Testing & Polish
- [ ] Unit and integration tests
- [ ] E2E testing
- [ ] Performance optimization
- [ ] Security audit
- [ ] Documentation
- [ ] Demo video creation

### 13.2 Phase 2: Beta (Weeks 13-24)

#### Features
- [ ] Full negotiation AI with Bedrock Agents
- [ ] Financial services (wallet, credit scoring, loans)
- [ ] Government scheme integration with RAG
- [ ] Transporter module with Location Service
- [ ] Agronomist console
- [ ] Advanced analytics with QuickSight
- [ ] Community features
- [ ] IVR system with Amazon Connect

#### Infrastructure
- [ ] Multi-region deployment
- [ ] Enhanced monitoring and alerting
- [ ] Cost optimization implementation
- [ ] Disaster recovery setup

### 13.3 Phase 3: Production (Weeks 25-36)

#### Features
- [ ] Learning hub with video content
- [ ] Gamification and rewards
- [ ] Contract farming
- [ ] Insurance integration
- [ ] Multi-state expansion
- [ ] API marketplace for partners

#### Operations
- [ ] 24/7 support system
- [ ] Advanced fraud detection
- [ ] Compliance certifications
- [ ] Performance tuning at scale

---

## 14. SUCCESS METRICS & KPIs

### 14.1 Technical KPIs
```yaml
Performance:
  - API Latency (p95): < 500ms
  - Voice Response Time: < 2s
  - Disease Detection Time: < 5s
  - App Crash Rate: < 0.1%
  - Uptime: > 99.5%

AI/ML:
  - Disease Detection Accuracy: > 90%
  - Price Prediction MAPE: < 10%
  - Voice Recognition Accuracy: > 95%
  - Bedrock Token Efficiency: < 1000 tokens/query

Scalability:
  - Concurrent Users: 10,000+
  - Transactions/minute: 1,000+
  - Database Response Time: < 100ms
```

### 14.2 Business KPIs
```yaml
User Metrics:
  - Monthly Active Users: 10,000+ (6 months)
  - 30-Day Retention: > 60%
  - Daily Active Users: 3,000+
  - App Store Rating: > 4.5

Transaction Metrics:
  - GMV: ₹10 Cr+ (6 months)
  - Transactions: 5,000+ (6 months)
  - Average Transaction Value: ₹20,000
  - Conversion Rate: > 15%

Revenue Metrics:
  - Commission Revenue: ₹30L+ (6 months)
  - Premium Subscribers: 1,000+
  - Cost per Acquisition: < ₹500
  - Customer Lifetime Value: > ₹5,000
```

---

## 15. APPENDIX

### 15.1 AWS Service Limits

```yaml
Lambda:
  - Concurrent executions: 1,000 (default)
  - Function timeout: 15 minutes (max)
  - Deployment package: 50 MB (zipped)
  - /tmp storage: 10 GB

DynamoDB:
  - Table size: Unlimited
  - Item size: 400 KB
  - Partition throughput: 3,000 RCU, 1,000 WCU
  - GSI per table: 20

S3:
  - Bucket limit: 100 per account
  - Object size: 5 TB
  - Multipart upload: 10,000 parts

API Gateway:
  - Timeout: 29 seconds
  - Payload size: 10 MB
  - Throttle: 10,000 requests/second

Bedrock:
  - Claude 3.5 Sonnet: 200K tokens context
  - Rate limits: Vary by model and region
```

### 15.2 Glossary of AWS Services

- **Amazon Bedrock:** Managed service for foundation models and AI agents
- **Amazon SageMaker:** Build, train, and deploy ML models
- **Amazon Rekognition:** Image and video analysis
- **Amazon Polly:** Text-to-speech service
- **Amazon Transcribe:** Speech-to-text service
- **AWS Lambda:** Serverless compute
- **Amazon DynamoDB:** NoSQL database
- **Amazon S3:** Object storage
- **Amazon API Gateway:** API management
- **Amazon Cognito:** User authentication
- **Amazon EventBridge:** Event bus
- **Amazon SNS:** Pub/sub messaging
- **Amazon SQS:** Message queuing
- **Amazon CloudFront:** CDN
- **Amazon Location Service:** Geospatial services
- **Amazon Connect:** Cloud contact center
- **AWS Step Functions:** Workflow orchestration

---

**Document End**
