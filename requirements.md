# Vyapaar Copilot – Requirements Document

## Project Overview

**Project Title:** Vyapaar Copilot – AI Decision Intelligence for Small Retailers

**Version:** 1.0  
**Date:** February 15, 2026

---

## 1. Problem Context

Small and mid-sized retailers in India (kirana stores and local sellers) lack access to structured demand forecasting, pricing intelligence, and inventory optimization tools. Most operate based on intuition, resulting in:

- Stockouts leading to lost sales
- Overstocking causing capital lockup and wastage
- Pricing inefficiencies reducing margins
- Revenue loss due to poor decision-making

---

## 2. Objective

To build an AI-powered decision intelligence platform that analyzes sales data and provides actionable insights including:

- Demand forecasting
- Pricing suggestions
- Inventory recommendations
- Anomaly detection

---

## 3. Target Users

- Small retailers
- Kirana store owners
- Local marketplace sellers
- Small retail chains

---

## 4. Functional Requirements

### 4.1 Data Management

**FR-1:** User shall be able to upload historical sales data in CSV format  
**FR-2:** System shall validate uploaded data for completeness and format  
**FR-3:** System shall support data for multiple products/SKUs  

### 4.2 Analytics & Forecasting

**FR-4:** System shall analyze time-series sales data  
**FR-5:** System shall generate demand forecast for next 7–30 days  
**FR-6:** System shall calculate forecast confidence intervals  
**FR-7:** System shall detect seasonal patterns and trends  

### 4.3 Inventory Optimization

**FR-8:** System shall recommend optimal reorder quantity  
**FR-9:** System shall suggest reorder timing based on lead time  
**FR-10:** System shall calculate safety stock levels  

### 4.4 Pricing Intelligence

**FR-11:** System shall provide dynamic pricing suggestions  
**FR-12:** System shall consider demand elasticity in pricing  
**FR-13:** System shall identify optimal price points for margin maximization  

### 4.5 Anomaly Detection

**FR-14:** System shall detect anomalies (sudden drops/spikes in sales)  
**FR-15:** System shall flag unusual patterns requiring attention  
**FR-16:** System shall provide root cause analysis suggestions  

### 4.6 AI Copilot Interface

**FR-17:** System shall generate natural language explanations for insights  
**FR-18:** System shall provide a chat-based AI copilot interface  
**FR-19:** System shall answer user queries about data and recommendations  
**FR-20:** System shall include limitation disclaimers in AI responses  

### 4.7 Dashboard & Visualization

**FR-21:** System shall display analytics on an interactive dashboard  
**FR-22:** System shall provide visual charts for trends and forecasts  
**FR-23:** System shall show key performance indicators (KPIs)  
**FR-24:** System shall support filtering by product, date range, and category  

---

## 5. Non-Functional Requirements

### 5.1 Performance

**NFR-1:** Response time shall be < 5 seconds for standard dataset (up to 10,000 records)  
**NFR-2:** System shall support concurrent users (minimum 50)  
**NFR-3:** Dashboard shall load within 3 seconds  

### 5.2 Scalability

**NFR-4:** System shall be scalable and cloud-deployable  
**NFR-5:** Architecture shall support horizontal scaling  
**NFR-6:** System shall handle datasets up to 100,000 records  

### 5.3 Security

**NFR-7:** System shall process data securely with encryption at rest and in transit  
**NFR-8:** System shall implement user authentication and authorization  
**NFR-9:** System shall comply with data privacy regulations  

### 5.4 Reliability

**NFR-10:** System uptime shall be ≥ 99.5%  
**NFR-11:** Forecast results shall include confidence levels  
**NFR-12:** System shall handle errors gracefully with user-friendly messages  

### 5.5 Architecture

**NFR-13:** API-first architecture for modularity  
**NFR-14:** System shall expose RESTful APIs for all core functions  
**NFR-15:** System shall support microservices deployment  

### 5.6 Transparency

**NFR-16:** AI explanations shall include limitation disclaimers  
**NFR-17:** System shall provide transparency on data usage and model assumptions  
**NFR-18:** Forecasts shall display accuracy metrics (MAPE, RMSE)  

---

## 6. Constraints

**C-1:** Use synthetic or publicly available retail datasets for development  
**C-2:** No real financial advice claims – system provides decision support only  
**C-3:** Forecasting accuracy depends on data quality and completeness  
**C-4:** LLM responses must include transparency statements about limitations  
**C-5:** Initial version supports English and Hindi languages  

---

## 7. Success Metrics

### 7.1 Technical Metrics

- **Forecast Accuracy:** MAPE (Mean Absolute Percentage Error) < 15%
- **System Performance:** 95% of requests processed within 5 seconds
- **Uptime:** ≥ 99.5% availability

### 7.2 Business Metrics

- **Reduction in Overstocking:** 20-30% (simulated scenarios)
- **Reduction in Stockouts:** 25-35% (simulated scenarios)
- **Retailer Satisfaction:** ≥ 4.0/5.0 rating in demo scenarios
- **User Adoption:** 100+ active users within 6 months of launch

### 7.3 AI Quality Metrics

- **Explanation Quality:** User comprehension rate ≥ 80%
- **Copilot Response Accuracy:** ≥ 90% relevant responses
- **Anomaly Detection Precision:** ≥ 85%

---

## 8. Business Value

### 8.1 For Retailers

- Data-driven decisions replacing intuition-based management
- Increased profitability through optimized pricing and inventory
- Reduced wastage from overstocking and expiry
- Better cash flow management

### 8.2 For Platform

- Scalable SaaS potential with subscription model
- Addressable market: 12+ million kirana stores in India
- Expansion opportunities to other emerging markets
- Data network effects improving model accuracy over time

---

## 9. Technology Stack (Recommended)

### 9.1 Backend

- **Language:** Python 3.10+
- **Framework:** FastAPI
- **ML/Forecasting:** Prophet, ARIMA, XGBoost
- **LLM Integration:** OpenAI API / Anthropic Claude

### 9.2 Frontend

- **Framework:** React.js or Next.js
- **Visualization:** Chart.js, Recharts, or D3.js
- **UI Library:** Material-UI or Tailwind CSS

### 9.3 Infrastructure

- **Cloud:** AWS / Google Cloud / Azure
- **Database:** PostgreSQL (structured data), MongoDB (logs)
- **Cache:** Redis
- **Storage:** S3-compatible object storage

### 9.4 DevOps

- **Containerization:** Docker
- **Orchestration:** Kubernetes (optional for scale)
- **CI/CD:** GitHub Actions / GitLab CI

---

## 10. Project Phases

### Phase 1: MVP (Months 1-2)

- CSV upload and data validation
- Basic demand forecasting (7-day)
- Simple dashboard with charts
- Core API endpoints

### Phase 2: Enhanced Analytics (Months 3-4)

- 30-day forecasting
- Inventory recommendations
- Anomaly detection
- Pricing suggestions

### Phase 3: AI Copilot (Months 5-6)

- Chat interface integration
- Natural language explanations
- Interactive Q&A
- Multi-language support

### Phase 4: Scale & Optimize (Months 7-8)

- Performance optimization
- Advanced visualizations
- Mobile responsiveness
- Beta user testing

---

## 11. Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| Poor data quality from users | High | Provide data templates, validation, and cleaning tools |
| Forecast inaccuracy | High | Display confidence intervals, collect feedback for model improvement |
| User adoption challenges | Medium | Simple UX, onboarding tutorials, Hindi language support |
| Scalability issues | Medium | Cloud-native architecture, load testing, auto-scaling |
| LLM API costs | Medium | Implement caching, rate limiting, and cost monitoring |

---

## 12. Compliance & Legal

- **Data Privacy:** Comply with Indian data protection regulations
- **Disclaimers:** Clear statements that system provides decision support, not financial advice
- **Terms of Service:** Define liability limitations and usage terms
- **Data Ownership:** Users retain ownership of uploaded data

---

## 13. Future Enhancements

- Integration with POS systems and e-commerce platforms
- Supplier management and procurement automation
- Competitor pricing intelligence
- Customer segmentation and personalization
- Mobile app for on-the-go access
- WhatsApp bot integration for notifications

---

## 14. Glossary

- **MAPE:** Mean Absolute Percentage Error – forecast accuracy metric
- **SKU:** Stock Keeping Unit – unique product identifier
- **Kirana:** Traditional neighborhood retail store in India
- **Safety Stock:** Buffer inventory to prevent stockouts
- **Lead Time:** Time between order placement and delivery

---

**Document Status:** Draft  
**Next Review Date:** March 1, 2026  
**Approved By:** [Pending]
