# **AI-Enhanced Cybersecurity Threat Detection**

This project applies **machine learning** and **NLP** techniques to detect potential cybersecurity threats by analyzing **network traffic data** and **system logs**. It uses an **Isolation Forest algorithm** to detect anomalies in network traffic and a **Logistic Regression classifier** with **TF-IDF vectorization** to identify threats in system logs. The project is designed with a simple **Flask web interface** for easy interaction and visualization.

## **Project Features**:
- **Network Traffic Anomaly Detection**: Detects anomalies in network traffic data using the **Isolation Forest** algorithm.
- **System Log Threat Classification**: Classifies log entries as normal or potential threats using **Logistic Regression** with **TF-IDF** vectorization.
- **Web Interface**: A user-friendly web interface that allows users to upload data files and perform analyses with a few clicks.
- **Pre-trained Models**: Includes pre-trained models for both **network traffic anomaly detection** and **log file classification**.

---

## **Project Structure**

```
AI-Cybersecurity-Threat-Detection/

├── app.py                          # Main Flask application
├── model.py                        # Machine learning models for anomaly detection and log classification
├── requirements.txt                # Python dependencies
├── README.md                       # Project documentation
├── templates/
│   ├── index.html                  # Web interface
├── utils/
│   ├── data_loader.py              # Utility to load and preprocess network traffic data and system logs
├── data/
│   ├── network_traffic.csv         # Sample dataset for network traffic analysis
│   ├── system_logs.txt             # Sample log entries for threat detection
├── models/
│   ├── anomaly_detector.pkl        # Pre-trained Isolation Forest model for anomaly detection
│   ├── log_classifier.pkl          # Pre-trained Logistic Regression model for log file classification

```

### **Key Files Explained**:
- **`app.py`**: The main application file that runs the Flask server and handles the user interface for analyzing network traffic and system logs.
- **`model.py`**: Contains the code for anomaly detection and log classification models.
- **`requirements.txt`**: Specifies the dependencies required for the project, such as `Flask`, `pandas`, `scikit-learn`, and `transformers`.
- **`static/style.css`**: Basic CSS for styling the web interface.
- **`templates/index.html`**: The HTML file that provides the structure of the web interface for file upload and displaying results.
- **`utils/data_loader.py`**: Helper functions for loading and preprocessing network traffic data and log entries.
- **`data/network_traffic.csv`**: Sample network traffic data used for anomaly detection.
- **`data/system_logs.txt`**: Sample system logs used for detecting security threats.
- **`models/anomaly_detector.pkl`**: Pre-trained **Isolation Forest** model for detecting anomalies in network traffic data.
- **`models/log_classifier.pkl`**: Pre-trained **Logistic Regression** model with **TF-IDF** vectorization for classifying log file entries as normal or threats.

---

## **Data**

The project includes two sample data files:
1. **`network_traffic.csv`**:
   - A sample dataset containing network traffic records with columns like `source_ip`, `destination_ip`, `port`, `protocol`, `packet_size`, etc.
   - This data is used to detect anomalies in network traffic that might indicate security threats.

2. **`system_logs.txt`**:
   - A file containing sample system log entries, such as login attempts, error messages, and suspicious activity.
   - The log classifier analyzes these entries to detect potential security breaches or threats.

---

## **Models**

1. **`anomaly_detector.pkl`**:
   - This is a pre-trained **Isolation Forest** model used to identify unusual patterns in the network traffic dataset that may indicate anomalies or security breaches.
   - If the model file is not present, the system will train the model using the dataset provided in **`network_traffic.csv`**.

2. **`log_classifier.pkl`**:
   - A pre-trained **Logistic Regression** model with **TF-IDF vectorization** to classify system logs as normal or threats.
   - It analyzes textual log data and identifies potential security threats based on past patterns.
   - If the model file is not present, the system will train the model using predefined log samples.

---

## **License**

This project is open-source and available under the **MIT License**. Feel free to use and modify it for your own purposes.

---
