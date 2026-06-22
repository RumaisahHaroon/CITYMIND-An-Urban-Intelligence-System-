# 🏙️ CityMind – An Urban Intelligence System

## Overview

CityMind is an Artificial Intelligence-based urban decision-support system designed to help a rapidly growing city manage infrastructure, emergency response, and public safety challenges.

The project models the city as a shared graph structure where locations are represented as nodes and roads as weighted edges. Multiple AI techniques work together on the same city graph, ensuring that changes in one module are instantly reflected throughout the entire system.

The system simulates a dynamic urban environment over multiple time steps, including city planning, road network optimization, ambulance deployment, emergency routing, and crime risk prediction.

---

## Problem Statement

Modern cities face several interconnected challenges:

* Efficient infrastructure planning
* Cost-effective road network development
* Fast emergency response
* Dynamic routing under changing conditions
* Crime prediction and resource allocation

CityMind addresses these challenges by combining multiple Artificial Intelligence techniques into a unified smart-city simulation platform.

---

## Features

### 🏢 Intelligent City Layout Planning

* Automatic placement of:

  * Hospitals
  * Schools
  * Residential Areas
  * Industrial Zones
  * Power Plants
  * Ambulance Depots
* Enforces real-world placement constraints
* Detects and reports conflicting constraints

### 🛣️ Road Network Optimization

* Generates a minimum-cost road network
* Ensures full connectivity between locations
* Guarantees redundant routes between critical facilities

### 🚑 Ambulance Placement Optimization

* Optimally positions ambulances across the city
* Minimizes worst-case emergency response time
* Dynamically adapts to changing city conditions

### 🚨 Emergency Routing

* Finds shortest paths to emergency locations
* Handles road blockages and flooding events
* Performs real-time route recalculation

### 🔍 Crime Risk Prediction

* Groups neighborhoods using clustering
* Predicts crime risk levels using machine learning
* Updates city risk scores dynamically
* Influences routing and resource allocation decisions

---

# AI Techniques Used

| Challenge                 | AI Technique            | Category                |
| ------------------------- | ----------------------- | ----------------------- |
| City Layout Planning      | CSP + AC-3              | Constraint Satisfaction |
| Road Network Optimization | Kruskal's Algorithm     | Graph Optimization      |
| Ambulance Placement       | Genetic Algorithm       | Evolutionary Search     |
| Emergency Routing         | A* Search               | Informed Search         |
| Crime Prediction          | K-Means + Random Forest | Machine Learning        |

---

## System Architecture

The entire project is built around a **shared city graph**.

### Node Properties

* Location Type
* Population Density
* Risk Index
* Accessibility Status

### Edge Properties

* Travel Cost
* Road Type
* Blocked/Accessible Status

Every module reads from and writes to the same graph object, ensuring real-time synchronization throughout the system.

---

## Simulation Workflow

```text
Step 0:
 ├── City Layout Planning
 ├── Road Network Construction
 └── Crime Risk Analysis

Simulation Loop:
 ├── Ambulance Placement Updates
 ├── Emergency Event Generation
 ├── Dynamic Route Planning
 ├── Crime Risk Reassessment
 └── Road Blockage Handling
```

---

## Technology Stack

### Programming Language

* Python

### Libraries

* NumPy
* Pandas
* Scikit-learn
* Matplotlib
* Pygame / Tkinter

### AI & ML Algorithms

* AC-3
* Backtracking Search
* Kruskal's MST
* Genetic Algorithm
* A* Search
* K-Means Clustering
* Decision Trees
* Random Forest

---

## User Interface

The system provides multiple visualization modes:

### Road Network View

* Displays roads and travel costs
* Highlights blocked roads

### Ambulance Coverage View

* Shows ambulance locations
* Displays service coverage regions

### Crime Risk Heatmap

* Visualizes low, medium, and high-risk zones

### Live Event Log

* Records simulation events in real time
* Displays route changes, floods, emergencies, and risk updates

---

## Learning Outcomes

Through this project, we explored:

* Constraint Satisfaction Problems (CSPs)
* Graph Theory and Optimization
* Evolutionary Algorithms
* Heuristic Search
* Unsupervised Learning
* Supervised Learning
* System Integration
* Real-Time Decision Making

---

## Team Members

| Name               | Roll Number |
| ------------------ | ----------- |
| Syeda Shanzay Shah | 23I-2016    |
| Rumaisah Haroon    | 23I-2106    |
| Fatima Naeem       | 23I-2046    |

---

## Course Information

**Course:** Artificial Intelligence

**Department:** Cyber Security

**Institution:** FAST National University of Computer and Emerging Sciences (FAST-NUCES)

---

## Future Enhancements

* Reinforcement Learning for adaptive traffic management
* Real-world GIS map integration
* Multi-agent emergency response systems
* Predictive traffic congestion analysis
* Cloud-based smart city dashboard

---

## License

This project was developed as an academic semester project for the Artificial Intelligence course and is intended for educational purposes.
