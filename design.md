# Vyapaar Copilot – System Design Document

## Project Information

**Project Name:** Vyapaar Copilot  
**Version:** 1.0  
**Date:** February 15, 2026  
**Status:** Design Phase

---

## 1. System Overview

Vyapaar Copilot follows a modular AI-driven architecture that integrates time-series forecasting models with a large language model to provide decision intelligence for retailers. The system transforms raw sales data into actionable insights through automated analysis, forecasting, and natural language explanations.

---

## 2. High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Frontend Layer                          │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────────────┐   │
│  │  Dashboard   │  │  Analytics   │  │  Copilot Chat UI   │   │
│  └──────────────┘  └──────────────┘  └────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              │
                    ┌─────────▼─────────┐
                    │   API Gateway     │
                    └─────────┬─────────┘
                              │
┌─────────────────────────────┼─────────────────────────────────┐
│                    Backend Services Layer                      │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────────────┐  │
│  │   Data       │  │  Forecasting │  │   Inventory        │  │
│  │   Ingestion  │  │   Engine     │  │   Optimization     │  │
│  └──────────────┘  └──────────────┘  └────────────────────┘  │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────────────┐  │
│  │   Pricing    │  │   Anomaly    │  │   AI Explanation   │  │
│  │ Intelligence │  │   Detection  │  │   Layer (LLM)      │  │
│  └──────────────┘  └──────────────┘  └────────────────────┘  │
└────────────────────────────────────────────────────────────────┘
                              │
                    ┌─────────▼─────────┐
                    │   Data Layer      │
                    │  ┌─────────────┐  │
                    │  │ PostgreSQL  │  │
                    │  └─────────────┘  │
                    │  ┌─────────────┐  │
                    │  │   Redis     │  │
                    │  └─────────────┘  │
                    │  ┌─────────────┐  │
                    │  │  S3 Storage │  │
                    │  └─────────────┘  │
                    └───────────────────┘
```

---

## 3. Architecture Components

### 3.1 Data Ingestion Module

**Purpose:** Accept, validate, and preprocess sales data

**Responsibilities:**
- Accept CSV file uploads via REST API
- Validate data format and completeness
- Clean and normalize data
- Store raw and processed data
- Handle multiple SKUs and date ranges

**Key Functions:**
```python
- upload_sales_data(file: CSV) -> DatasetID
- validate_data_schema(data: DataFrame) -> ValidationResult
- preprocess_data(data: DataFrame) -> ProcessedData
- detect_data_quality_issues(data: DataFrame) -> QualityReport
```

**Data Validation Rules:**
- Required columns: date, product_id, quantity_sold, price, revenue
- Date format: YYYY-MM-DD
- Numeric validation for quantity and price
- Minimum 30 days of historical data
- No future dates allowed

---

### 3.2 Forecasting Engine

**Purpose:** Generate demand predictions using time-series models

**Responsibilities:**
- Analyze historical sales patterns
- Generate 7-day and 30-day forecasts
- Calculate confidence intervals
- Detect seasonality and trends
- Handle multiple products simultaneously

**Models:**
- **Prophet:** For seasonal patterns and holidays
- **ARIMA:** For stationary time series
- **XGBoost:** For feature-rich forecasting with external variables

**Key Functions:**
```python
- train_forecast_model(data: TimeSeriesData) -> Model
- generate_forecast(model: Model, horizon: int) -> Forecast
- calculate_confidence_intervals(forecast: Forecast) -> Intervals
- evaluate_model_accuracy(actual: Series, predicted: Series) -> Metrics
```

**Output Format:**
```json
{
  "product_id": "SKU123",
  "forecast_horizon": 7,
  "predictions": [
    {"date": "2026-02-16", "quantity": 45, "lower_bound": 38, "upper_bound": 52}
  ],
  "accuracy_metrics": {
    "mape": 12.5,
    "rmse": 8.3
  }
}
```

---

### 3.3 Inventory Optimization Engine

**Purpose:** Calculate optimal reorder quantities and timing

**Responsibilities:**
- Calculate reorder point based on lead time
- Estimate safety stock levels
- Recommend order quantities (EOQ model)
- Analyze demand variability
- Minimize stockout risk

**Key Algorithms:**
- **Economic Order Quantity (EOQ)**
- **Safety Stock Calculation:** `SS = Z × σ × √LT`
- **Reorder Point:** `ROP = (Average Daily Demand × Lead Time) + Safety Stock`

**Key Functions:**
```python
- calculate_reorder_point(demand: Forecast, lead_time: int) -> int
- calculate_safety_stock(demand_std: float, service_level: float) -> int
- recommend_order_quantity(demand: Forecast, holding_cost: float) -> int
- analyze_stockout_risk(current_inventory: int, forecast: Forecast) -> Risk
```

---

### 3.4 Pricing Intelligence Engine

**Purpose:** Provide dynamic pricing recommendations

**Responsibilities:**
- Detect demand elasticity
- Suggest optimal price points
- Analyze price-demand relationship
- Maximize revenue or margin
- Consider competitive positioning

**Key Functions:**
```python
- calculate_price_elasticity(sales_data: DataFrame) -> float
- suggest_optimal_price(demand: Forecast, cost: float, elasticity: float) -> Price
- simulate_price_impact(current_price: float, new_price: float) -> Impact
- analyze_margin_opportunity(sales_data: DataFrame) -> Recommendations
```

**Pricing Strategy:**
- **Cost-Plus Pricing:** Base price + desired margin
- **Demand-Based Pricing:** Adjust based on forecasted demand
- **Competitive Pricing:** Consider market positioning

---

### 3.5 Anomaly Detection Module

**Purpose:** Identify unusual sales patterns and potential issues

**Responsibilities:**
- Detect sudden spikes or drops in sales
- Flag unusual patterns requiring attention
- Identify potential data quality issues
- Provide root cause analysis suggestions

**Detection Methods:**
- **Statistical Methods:** Z-score, IQR-based outlier detection
- **ML Methods:** Isolation Forest, LSTM Autoencoders
- **Rule-Based:** Threshold violations, pattern breaks

**Key Functions:**
```python
- detect_anomalies(sales_data: TimeSeries) -> List[Anomaly]
- classify_anomaly_type(anomaly: Anomaly) -> AnomalyType
- suggest_root_causes(anomaly: Anomaly, context: Dict) -> List[Cause]
- calculate_anomaly_severity(anomaly: Anomaly) -> Severity
```

---

### 3.6 AI Explanation Layer

**Purpose:** Generate natural language explanations using LLM

**Responsibilities:**
- Convert analytics into simple language
- Answer user queries about data and recommendations
- Provide context-aware explanations
- Include limitation disclaimers
- Support multilingual responses (English, Hindi)

**LLM Integration:**
- **Provider:** AWS Bedrock (Claude) / OpenAI GPT-4
- **Prompt Engineering:** Structured templates for consistent outputs
- **Context Management:** Include relevant data and metrics in prompts

**Key Functions:**
```python
- generate_insight_explanation(forecast: Forecast, context: Dict) -> str
- answer_copilot_query(query: str, data_context: Dict) -> str
- create_recommendation_summary(recommendations: Dict) -> str
- add_disclaimer(explanation: str) -> str
```

**Example Prompt Template:**
```
You are an AI assistant helping a small retailer understand their sales data.

Data Context:
- Product: {product_name}
- Current Stock: {current_stock}
- Forecasted Demand (7 days): {forecast_7d}
- Recommended Reorder: {reorder_qty}

Explain in simple language why this reorder quantity is recommended.
Include a disclaimer about forecast limitations.
```

---

### 3.7 Dashboard Layer

**Purpose:** Visualize insights and provide user interface

**Responsibilities:**
- Display trends and forecasts
- Show recommendation panels
- Provide copilot chat interface
- Enable data filtering and exploration
- Support responsive design

**Key Views:**
- **Overview Dashboard:** KPIs, alerts, quick insights
- **Forecast View:** Time-series charts with confidence bands
- **Inventory View:** Stock levels, reorder recommendations
- **Pricing View:** Price optimization suggestions
- **Copilot Chat:** Interactive Q&A interface

---

## 4. Data Flow

### 4.1 End-to-End Data Flow

```
1. Retailer Upload
   ↓
2. Data Validation & Preprocessing
   ↓
3. Store in Database (PostgreSQL)
   ↓
4. Trigger Forecast Engine
   ↓
5. Run Optimization Modules (Inventory, Pricing, Anomaly)
   ↓
6. Generate Insights
   ↓
7. LLM Explanation Generation
   ↓
8. Cache Results (Redis)
   ↓
9. Dashboard Display
   ↓
10. User Interaction (Copilot Chat)
```

### 4.2 API Request Flow

```
Client Request → API Gateway → Authentication → Rate Limiting
                                                      ↓
                                              Route to Service
                                                      ↓
                                          Execute Business Logic
                                                      ↓
                                          Query/Update Database
                                                      ↓
                                              Cache Response
                                                      ↓
                                          Return JSON Response
```

---

## 5. Technology Stack

### 5.1 Backend

| Component | Technology | Justification |
|-----------|------------|---------------|
| API Framework | FastAPI | High performance, async support, auto-documentation |
| Language | Python 3.10+ | Rich ML/data science ecosystem |
| Forecasting | Prophet, ARIMA, XGBoost | Industry-standard time-series models |
| Data Processing | Pandas, NumPy | Efficient data manipulation |
| LLM Integration | AWS Bedrock / OpenAI API | Reliable, scalable LLM access |

### 5.2 Frontend

| Component | Technology | Justification |
|-----------|------------|---------------|
| Framework | React.js / Next.js | Component-based, SEO-friendly |
| Visualization | Recharts, Chart.js | Interactive charts, good documentation |
| UI Library | Tailwind CSS | Utility-first, responsive design |
| State Management | Redux / Zustand | Centralized state for complex apps |
| HTTP Client | Axios | Promise-based, interceptor support |

### 5.3 Database & Storage

| Component | Technology | Justification |
|-----------|------------|---------------|
| Primary Database | PostgreSQL | ACID compliance, JSON support, time-series extensions |
| Cache | Redis | Fast in-memory storage, pub/sub support |
| Object Storage | AWS S3 | Scalable file storage for CSV uploads |
| Time-Series Extension | TimescaleDB | Optimized for time-series queries |

### 5.4 Infrastructure

| Component | Technology | Justification |
|-----------|------------|---------------|
| Cloud Provider | AWS | Comprehensive services, Bedrock LLM access |
| Compute | EC2 / ECS / Lambda | Flexible deployment options |
| Container | Docker | Consistent environments, easy deployment |
| Orchestration | ECS / Kubernetes | Container management at scale |
| API Gateway | AWS API Gateway | Rate limiting, authentication, monitoring |
| CDN | CloudFront | Fast static asset delivery |

### 5.5 DevOps & Monitoring

| Component | Technology | Justification |
|-----------|------------|---------------|
| CI/CD | GitHub Actions | Integrated with repository, free tier |
| Monitoring | CloudWatch / Datadog | Metrics, logs, alerts |
| Logging | ELK Stack / CloudWatch Logs | Centralized log management |
| Error Tracking | Sentry | Real-time error monitoring |

---

## 6. Database Schema

### 6.1 Core Tables

```sql
-- Users table
CREATE TABLE users (
    user_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    name VARCHAR(255),
    business_name VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Products table
CREATE TABLE products (
    product_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(user_id),
    sku VARCHAR(100) NOT NULL,
    product_name VARCHAR(255),
    category VARCHAR(100),
    unit_cost DECIMAL(10, 2),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Sales data table (TimescaleDB hypertable)
CREATE TABLE sales_data (
    id BIGSERIAL,
    user_id UUID REFERENCES users(user_id),
    product_id UUID REFERENCES products(product_id),
    sale_date DATE NOT NULL,
    quantity_sold INTEGER NOT NULL,
    unit_price DECIMAL(10, 2),
    revenue DECIMAL(10, 2),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (id, sale_date)
);

SELECT create_hypertable('sales_data', 'sale_date');

-- Forecasts table
CREATE TABLE forecasts (
    forecast_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(user_id),
    product_id UUID REFERENCES products(product_id),
    forecast_date DATE NOT NULL,
    predicted_quantity INTEGER,
    lower_bound INTEGER,
    upper_bound INTEGER,
    confidence_level DECIMAL(5, 2),
    model_used VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Recommendations table
CREATE TABLE recommendations (
    recommendation_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(user_id),
    product_id UUID REFERENCES products(product_id),
    recommendation_type VARCHAR(50), -- 'reorder', 'pricing', 'alert'
    recommendation_text TEXT,
    recommendation_data JSONB,
    status VARCHAR(20) DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP
);

-- Anomalies table
CREATE TABLE anomalies (
    anomaly_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(user_id),
    product_id UUID REFERENCES products(product_id),
    anomaly_date DATE,
    anomaly_type VARCHAR(50),
    severity VARCHAR(20),
    description TEXT,
    detected_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## 7. API Design

### 7.1 Core API Endpoints

```
POST   /api/v1/data/upload              # Upload sales data CSV
GET    /api/v1/data/validate/{dataset_id} # Check validation status
GET    /api/v1/products                 # List user's products
GET    /api/v1/products/{product_id}    # Get product details

POST   /api/v1/forecast/generate        # Generate forecast
GET    /api/v1/forecast/{product_id}    # Get forecast for product
GET    /api/v1/forecast/accuracy        # Get model accuracy metrics

GET    /api/v1/inventory/recommendations # Get reorder recommendations
GET    /api/v1/inventory/{product_id}   # Get inventory insights

GET    /api/v1/pricing/suggestions      # Get pricing recommendations
POST   /api/v1/pricing/simulate         # Simulate price change impact

GET    /api/v1/anomalies                # List detected anomalies
GET    /api/v1/anomalies/{anomaly_id}   # Get anomaly details

POST   /api/v1/copilot/chat             # Chat with AI copilot
GET    /api/v1/copilot/insights         # Get generated insights

GET    /api/v1/dashboard/overview       # Get dashboard summary
GET    /api/v1/dashboard/kpis           # Get key performance indicators
```

### 7.2 Example API Response

```json
{
  "status": "success",
  "data": {
    "product_id": "550e8400-e29b-41d4-a716-446655440000",
    "product_name": "Tata Salt 1kg",
    "forecast": {
      "horizon_days": 7,
      "predictions": [
        {
          "date": "2026-02-16",
          "predicted_quantity": 45,
          "lower_bound": 38,
          "upper_bound": 52,
          "confidence": 0.85
        }
      ],
      "total_predicted_demand": 315,
      "accuracy_metrics": {
        "mape": 12.5,
        "rmse": 8.3
      }
    },
    "recommendations": {
      "reorder_quantity": 300,
      "reorder_timing": "2026-02-18",
      "safety_stock": 50,
      "explanation": "Based on forecasted demand of 315 units over the next 7 days and your typical lead time of 3 days, we recommend ordering 300 units by February 18th to avoid stockouts."
    }
  },
  "metadata": {
    "generated_at": "2026-02-15T10:30:00Z",
    "model_version": "1.0",
    "disclaimer": "Forecasts are estimates based on historical data and may not account for unexpected events."
  }
}
```

---

## 8. Scalability Strategy

### 8.1 Horizontal Scaling

- **Microservice Architecture:** Independent services can scale separately
- **Containerization:** Docker containers for consistent deployment
- **Load Balancing:** Distribute traffic across multiple instances
- **Auto-Scaling:** Dynamic scaling based on CPU/memory metrics

### 8.2 Database Optimization

- **Read Replicas:** Separate read and write operations
- **Connection Pooling:** Reuse database connections
- **Indexing:** Optimize queries with proper indexes
- **Partitioning:** Time-based partitioning for sales data

### 8.3 Caching Strategy

- **Redis Cache:** Store frequently accessed forecasts and recommendations
- **Cache Invalidation:** Time-based (TTL) and event-based invalidation
- **CDN:** Cache static assets and API responses

### 8.4 Asynchronous Processing

- **Task Queue:** Celery for background jobs (forecast generation, data processing)
- **Message Broker:** RabbitMQ / AWS SQS for task distribution
- **Batch Processing:** Process multiple products in parallel

---

## 9. Security & Compliance

### 9.1 Authentication & Authorization

- **JWT Tokens:** Stateless authentication
- **OAuth 2.0:** Third-party authentication support
- **Role-Based Access Control (RBAC):** User permissions management
- **API Key Management:** Secure API access for integrations

### 9.2 Data Security

- **Encryption at Rest:** AES-256 for database and storage
- **Encryption in Transit:** TLS 1.3 for all API communications
- **Data Anonymization:** No personal data storage beyond email
- **Secure File Upload:** Virus scanning, file type validation

### 9.3 Compliance

- **Data Privacy:** Comply with Indian data protection regulations
- **Audit Logging:** Track all data access and modifications
- **Data Retention:** Configurable retention policies
- **Right to Deletion:** User data deletion on request

### 9.4 API Security

- **Rate Limiting:** Prevent abuse (100 requests/minute per user)
- **Input Validation:** Sanitize all user inputs
- **CORS Configuration:** Restrict cross-origin requests
- **DDoS Protection:** CloudFlare / AWS Shield

---

## 10. Performance Optimization

### 10.1 Response Time Targets

| Operation | Target | Strategy |
|-----------|--------|----------|
| Data Upload | < 3s | Async processing, chunked upload |
| Forecast Generation | < 5s | Model caching, parallel processing |
| Dashboard Load | < 2s | Redis caching, CDN |
| Copilot Response | < 3s | LLM response streaming, caching |

### 10.2 Optimization Techniques

- **Lazy Loading:** Load data on demand
- **Pagination:** Limit result set sizes
- **Query Optimization:** Use indexes, avoid N+1 queries
- **Model Precomputation:** Pre-generate forecasts for active products
- **Response Compression:** Gzip compression for API responses

---

## 11. Monitoring & Observability

### 11.1 Key Metrics

- **System Metrics:** CPU, memory, disk usage
- **Application Metrics:** Request rate, error rate, latency
- **Business Metrics:** Forecast accuracy, user engagement, API usage
- **Model Metrics:** MAPE, RMSE, prediction confidence

### 11.2 Alerting

- **Error Rate:** Alert if > 5% of requests fail
- **Latency:** Alert if p95 latency > 5 seconds
- **Forecast Accuracy:** Alert if MAPE > 20%
- **System Health:** Alert on service downtime

### 11.3 Logging Strategy

- **Structured Logging:** JSON format for easy parsing
- **Log Levels:** DEBUG, INFO, WARNING, ERROR, CRITICAL
- **Correlation IDs:** Track requests across services
- **PII Redaction:** Remove sensitive data from logs

---

## 12. Limitations & Disclaimers

### 12.1 Technical Limitations

- **Forecast Accuracy:** Depends on quality and quantity of input data
- **Minimum Data Requirement:** At least 30 days of historical data needed
- **External Factors:** Cannot account for unexpected events (festivals, disasters)
- **Model Assumptions:** Assumes historical patterns continue

### 12.2 Business Limitations

- **Advisory Only:** Pricing suggestions are not financial advice
- **No Guarantees:** System provides decision support, not guarantees
- **User Responsibility:** Final decisions rest with the retailer
- **Data Quality:** Garbage in, garbage out principle applies

### 12.3 Disclaimer Template

```
"This forecast is generated using AI models based on your historical sales data. 
Actual results may vary due to market conditions, seasonal factors, and unforeseen 
events. This is decision support, not financial advice. Please use your business 
judgment when making inventory and pricing decisions."
```

---

## 13. Deployment Architecture

### 13.1 Production Environment

```
┌─────────────────────────────────────────────────────────────┐
│                      CloudFront (CDN)                       │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────┴────────────────────────────────────┐
│                   Application Load Balancer                 │
└────────────────────────┬────────────────────────────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
┌───────▼──────┐  ┌──────▼─────┐  ┌──────▼─────┐
│  ECS Task 1  │  │ ECS Task 2 │  │ ECS Task 3 │
│  (FastAPI)   │  │ (FastAPI)  │  │ (FastAPI)  │
└───────┬──────┘  └──────┬─────┘  └──────┬─────┘
        │                │                │
        └────────────────┼────────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
┌───────▼──────┐  ┌──────▼─────┐  ┌──────▼─────┐
│  RDS         │  │   Redis    │  │    S3      │
│ (PostgreSQL) │  │  (Cache)   │  │  (Files)   │
└──────────────┘  └────────────┘  └────────────┘
```

### 13.2 CI/CD Pipeline

```
Code Push → GitHub Actions → Run Tests → Build Docker Image 
→ Push to ECR → Deploy to ECS → Health Check → Route Traffic
```

---

## 14. Testing Strategy

### 14.1 Unit Tests

- Test individual functions and methods
- Mock external dependencies
- Target: > 80% code coverage

### 14.2 Integration Tests

- Test API endpoints end-to-end
- Test database interactions
- Test LLM integration

### 14.3 Performance Tests

- Load testing with Apache JMeter / Locust
- Stress testing for peak loads
- Latency testing for API endpoints

### 14.4 Model Validation

- Backtesting on historical data
- Cross-validation for forecast accuracy
- A/B testing for model improvements

---

## 15. Future Enhancements

### 15.1 Phase 2 Features

- Multi-store support for retail chains
- Supplier integration for automated ordering
- Mobile app (iOS/Android)
- WhatsApp bot for notifications

### 15.2 Advanced Analytics

- Customer segmentation
- Market basket analysis
- Competitor price tracking
- Promotional impact analysis

### 15.3 Integration Capabilities

- POS system integration
- E-commerce platform connectors
- Accounting software integration
- Payment gateway integration

---

**Document Status:** Draft  
**Next Review Date:** March 1, 2026  
**Approved By:** [Pending]
