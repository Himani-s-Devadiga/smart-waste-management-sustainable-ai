# Smart Waste Management System Using Sustainable AI ♻️

An AI-powered IoT ecosystem designed to improve urban waste management through intelligent prediction, route optimization, and sustainable decision-making.

## Team Name
GreenBin Innovators

## Team Members
- Himani S K
- Neetha
- Nesara
- Lavanya
- Shruthika

## Institution
Alvas Institute of Engineering and Technology

## Event
GreenMind Hackathon 2025

---

# Project Vision
Creating a cleaner, smarter, and more accessible city through intelligent waste management.

---

# Problem Statement
Cities face major challenges in waste management:

- Waste bins overflow because waste levels are not monitored in real time
- Collection trucks follow fixed routes instead of optimized routes
- Overflowing bins cause bad smell, pollution, and mosquito breeding
- Fuel and time are wasted
- Increased CO₂ emissions
- Blind users cannot access bin information easily

---

# Solution
Our system provides:

- Real-time waste monitoring
- AI-based overflow prediction
- Smart route optimization for waste trucks
- CO₂ emission reduction tracking
- Interactive visual dashboard
- Blind-friendly alert system

---

# System Architecture

IoT Bin Data → Real-Time Monitoring → Overflow Prediction → Explainable AI → Map Visualization → Route Optimization → CO₂ Savings Dashboard → Manager Assistant

---

# Key Modules

### IoT Bin Simulation
Simulated 50 smart waste bins containing:
- Bin location (latitude & longitude)
- Waste level (0–100%)
- Waste type
- Last collection timestamp

Technologies:
- Pandas
- NumPy

---

### AI Overflow Prediction
Machine Learning models used:

- Random Forest
- XGBoost

Input Features:
- Waste level
- Last collected hours

Output:
- Safe
- Overflow risk

---

### Explainable AI
Used SHAP to explain predictions.

Outputs:
- SHAP summary plots
- Feature importance analysis

Key Insight:
Waste level and last collected time are the strongest predictors.

---

### Visual Analytics
Built using:

- Seaborn (Heatmaps)
- Folium (Interactive maps)

Features:
- Green → Empty bins
- Yellow → Half full
- Red → Full bins

Helps city managers identify overflow risk zones instantly.

---

### Route Optimization
Technologies:
- NetworkX
- Geopy

Method:
- Modelled city as a graph network
- Applied Traveling Salesman Problem (TSP)
- Found shortest collection route

Benefits:
- Reduced fuel usage
- Lower CO₂ emissions
- Faster waste collection

---

### Nearest Bin Locator
Allows citizens to locate the nearest available bin.

Uses:
- Geopy distance calculations

Output:
- Bin ID
- Exact coordinates

---

### CO₂ Savings Dashboard
Estimated carbon reduction using:

1% waste collected = 0.02 kg CO₂ saved

Shows:
- Current CO₂ savings
- Predicted future savings

---

### Real-Time Alerts
Automatic alerts when waste level exceeds 80%.

Example:

ALERT: Bin B21 is overflowing

---

### Blind-Friendly Accessibility
Special alerts designed for screen readers such as:

- NVDA
- JAWS
- VoiceOver

Example alert:

[ALERT] Bin B3 will overflow in 1.7 hours.
This makes the system inclusive for visually impaired users.

---

### AI Assistant for Waste Managers
LLM-based assistant that can answer questions like:

- Which bins will overflow soon?
- What is the optimized route?
- What are today’s CO₂ savings?

Fallback logic available if API is unavailable.

---

# Technologies Used

- Python
- Machine Learning
- Random Forest
- XGBoost
- SHAP
- Pandas
- NumPy
- NetworkX
- Geopy
- Folium
- Seaborn
- Jupyter Notebook

---

# Impact

- Reduces bin overflow
- Saves fuel and time
- Lowers CO₂ emissions
- Improves city cleanliness
- Supports accessibility for blind users

---

# Future Improvements

- Integration with real IoT sensors
- Live city dashboards
- Mobile app for citizens
- Smart waste classification using computer vision

---

# Conclusion

A scalable, intelligent waste management system that combines AI, data analytics, and sustainability to transform urban waste management.

---

# Acknowledgment
Developed during **GreenMind Hackathon 2025**
