# AI-Powered Crop Yield Prediction & Recommendation System

### **Authors**
**Rudra Patel (25MCE023)** & **Keyur Surti (25MCE026)**  
Department of Computer Science and Engineering  
Nirma University, India  
**Emails:** 25mce023@nirmauni.ac.in, 25mce026@nirmauni.ac.in  

---

## **1. Project Overview**
Agriculture is the backbone of the Indian economy. However, farmers often face challenges in selecting the right crop for their soil type and predicting yields due to fluctuating weather conditions. 

This project, **AI-Powered Crop Yield Prediction & Recommendation System**, solves these problems using Machine Learning. It provides a user-friendly web interface where farmers can:
1.  **Predict Crop Yield**: Estimate production (in tonnes/hectare) based on historical data and weather parameters.
2.  **Get Crop Recommendations**: Receive scientific suggestions on which crop to grow based on soil nutrients (N, P, K) and environmental factors.

The system is designed to be robust, handling real-world scenarios including uncertain conditions where model confidence might be low.

---

## **2. System Architecture**
The project follows a modern **Microservices-based Architecture** to ensure scalability and separation of concerns.

```mermaid
graph TD
    User[User / Farmer] -->|Access via Browser| Frontend[React.js Frontend]
    Frontend -->|HTTP Requests (Axios)| Node[Node.js Middleware Server]
    Node -->|Forward Request| Python[Python Flask ML Server]
    Python -->|Load .joblib| Models[(ML Models)]
    
    subgraph "Machine Learning Layer"
    Models -->|Random Forest| Rec[Recommendation Engine]
    Models -->|XGBoost| Yield[Yield Prediction Engine]
    end
    
    Python -->|JSON Response| Node
    Node -->|JSON Response| Frontend
    Frontend -->|Display Result| User
```

### **Tech Stack**
*   **Frontend**: React.js, Bootstrap (Glassmorphism UI)
*   **Middleware**: Node.js, Express.js
*   **ML Backend**: Python, Flask
*   **Algorithms**: Random Forest Classifier, XGBoost Regressor

---

## **3. Project Workflow & Features**

### **3.1 Dashboard (Landing Page)**
The application opens with a clean, visually appealing dashboard. It offers two clear paths for the user:
*   **Crop Prediction**: For estimating yield.
*   **Crop Recommendation**: For suggesting the best crop.

### **3.2 Crop Yield Prediction**
*   **Input**: The user selects the **State**, **District**, **Season**, and **Crop**. They also input dynamic weather parameters like **Temperature**, **Humidity**, and **Soil Moisture**.
*   **Process**: The system uses the **XGBoost Regressor** model to process these inputs.
*   **Output**: The model predicts the expected yield in **tonnes per hectare**.
    *   *Example Result*: For a farm in Assam growing Groundnut during Kharif season, the system predicted a yield of **11.32 tonnes/ha**.

### **3.3 Crop Recommendation**
*   **Input**: Users enter soil nutrient data (**Nitrogen, Phosphorus, Potassium**) and environmental data (**Temperature, Humidity, pH, Rainfall**).
*   **Validation**: The system includes smart validation (e.g., pH must be between 3-10) to ensure accurate inputs.
*   **Process**: The **Random Forest Classifier** analyzes these 7 parameters to find the best matching crop.
*   **Output**:
    *   **High Confidence**: Displays the best crop (e.g., **Rice**) with high probability (e.g., 100%) and alternative options.
    *   **Low Confidence (Edge Cases)**: If the conditions are extreme (e.g., very low temp of 2°C, high rainfall), the system intelligently warns the user: *"Prediction may be inaccurate due to low model confidence"* and suggests the closest match (e.g., Papaya) with a lower probability score.

---

## **4. Model Analysis & Accuracy**

To ensure the highest reliability, we compared multiple Machine Learning algorithms. The comparison was conducted between **Random Forest** and **XGBoost**.

### **Accuracy Comparison**
| Model | Accuracy |
| :--- | :--- |
| **Random Forest** | **99.55%** (0.9955) |
| XGBoost | 99.32% (0.9932) |

### **Conclusion**
*   **Random Forest** was selected for the **Crop Recommendation** module as it achieved the highest accuracy of **99.55%**.
*   **XGBoost** was selected for the **Yield Prediction** module due to its superior performance in regression tasks and handling of tabular data.

---

## **5. References**

The following research papers and resources were referred to during the development of this project:

1.  *Add your first reference paper here (e.g., Author Name, "Paper Title", Journal/Conference, Year).*
2.  *Add your second reference paper here.*
3.  *Add your third reference paper here.*
4.  *Scikit-learn Documentation: https://scikit-learn.org/*
5.  *XGBoost Documentation: https://xgboost.readthedocs.io/*

---
*Generated for AI-Powered Crop Yield & Recommendation System Project.*
