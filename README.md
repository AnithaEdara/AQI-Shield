# AQI Shield
AI-Powered Parametric Insurance for Delivery Workers

## 1. Problem Statement

Gig economy delivery workers such as those working for Swiggy, Zomato, Zepto, and Amazon depend on outdoor work for their daily earnings. However, severe air pollution events in many Indian cities make outdoor work unsafe and reduce delivery activity.

When the Air Quality Index (AQI) reaches hazardous levels, delivery workers often reduce their working hours or stop working completely due to health risks. This results in a significant loss of income.

Currently, there is no insurance system designed specifically to protect gig workers from income loss caused by environmental disruptions like air pollution.

AQI Shield proposes an AI-powered parametric insurance platform that automatically compensates delivery workers when air pollution levels cross dangerous thresholds.

---

## 2. Persona-Based Scenario

Persona: Ravi  
Occupation: Food Delivery Partner  
Platform: Swiggy  
Location: Delhi

Normal Workday:
- Working hours: 9–10 hours
- Average daily earnings: ₹1200

Pollution Scenario:
When AQI rises above 400:
- Working hours reduce to 4–5 hours
- Daily earnings drop to ₹500

Estimated income loss: ₹700

AQI Shield provides financial protection for workers during such pollution events.

---

## 3. Solution Overview

AQI Shield is a parametric insurance platform that monitors air pollution levels in real time. When pollution levels exceed predefined thresholds, the system automatically triggers compensation for affected delivery workers.

The platform removes the need for manual claim filing and ensures faster payouts through automated verification and payment processing.

---

## 4. Application Workflow

1. Worker Registration  
   Delivery workers register on the platform and verify their identity and delivery service.

2. Risk Profiling  
   The system analyzes the worker’s location and historical AQI data to determine pollution risk levels.

3. Weekly Policy Selection  
   Workers choose an insurance plan based on their preferred coverage level.

4. Real-Time AQI Monitoring  
   The system continuously monitors AQI data using public environmental APIs.

5. Parametric Trigger Detection  
   If AQI crosses predefined thresholds for a certain duration, a claim is automatically triggered.

6. Claim Validation  
   The system verifies worker activity and location to prevent fraudulent claims.

7. Automated Payout  
   Compensation is transferred to the worker through digital payment systems.

---

## 5. Weekly Premium Model

Insurance pricing follows a weekly subscription model to match gig workers' earnings cycle.

| Plan | Weekly Premium | Maximum Payout |
|------|---------------|---------------|
| Basic | ₹20 | ₹400 |
| Standard | ₹35 | ₹700 |
| Premium | ₹50 | ₹1000 |

Premiums may be dynamically adjusted depending on pollution risk levels in different locations.

---

## 6. Parametric Triggers

Claims are automatically triggered when AQI levels exceed predefined thresholds.

| AQI Level | System Response |
|-----------|----------------|
| AQI > 300 for 3 hours | Pollution risk alert |
| AQI > 350 for 4 hours | Partial payout eligibility |
| AQI > 400 for 5 hours | Automatic payout |

This parametric model ensures faster and more transparent claim processing.

---

## 7. AI and Machine Learning Integration

Risk Prediction  
Machine learning models analyze historical AQI data to identify high-risk zones and forecast pollution events.

Dynamic Premium Calculation  
AI adjusts weekly premiums based on predicted pollution risk in the worker’s delivery area.

Fraud Detection  
The system detects suspicious claims using location validation, worker activity tracking, and duplicate claim detection.

---

## 8. Platform Choice

A mobile-first platform is selected because delivery workers primarily use smartphones during their daily work.

The mobile application enables workers to:
- register and purchase policies
- receive real-time alerts
- track claims
- receive instant payouts

A web dashboard will also be available for insurers to monitor policies, claims, and analytics.

---

## 9. Technology Stack

Frontend  
Flutter or React 

Backend  
Spring Boot or Node.js

Database  
PostgreSQL or MYSQL

AI / Machine Learning  
Python  
Scikit-learn

APIs  
OpenWeather Air Pollution API  
Google Maps API

Payments  
Razorpay Test Mode or UPI Sandbox

---

## 10. Development Plan

| Week | Milestone |
|------|-----------|
| Week 1 | Research and ideation |
| Week 2 | System design and prototype |
| Week 3–4 | Policy system and AI risk model |
| Week 5 | Fraud detection system |
| Week 6 | Dashboard and payout simulation |

---

## 11. Future Scope

- Integration with additional environmental signals
- Predictive pollution alerts for workers
- Smart city data integration
- Personalized risk recommendations

  ## Video Link
  https://docs.google.com/videos/d/1Rhz30FcetJFU1f67SLb_sQZELbhnE6X6ADL0KYKwWw0/edit?usp=sharing
