# ⚡ Power System Fault Detection and Classification

This project uses machine learning to detect and classify various types of electrical faults in a power distribution system, helping improve grid reliability, reduce downtime, and support proactive maintenance.

## 🚀 Features

- **Fault Type Detection**  
  Classifies faults such as line-to-ground, line-to-line, and three-phase faults.

- **Cloud-Based Deployment**  
  Built and deployed using IBM Watsonx AI Studio with AutoAI and visual low-code tools.

- **Real-Time Ready**  
  Supports integration with live sensor data (voltage, current, etc.) for real-time predictions.

- **Scalable & Modular**  
  Easily extendable to new fault types or additional input sources like weather data.

## 🧠 Tech Stack

- IBM Cloud
- Watsonx AI Studio (AutoAI)
- Python (for API consumption)
- CSV-based structured dataset
- Multiclass Classification Model (e.g., Logistic Regression)

## 📦 Dataset Structure

| Feature             | Description                    |
|---------------------|--------------------------------|
| Voltage (V)         | Line voltage value             |
| Current (A)         | Line current value             |
| Power Load (MW)     | Load on the system             |
| Temperature (°C)    | Ambient temperature            |
| Wind Speed (km/h)   | Weather condition              |
| Fault Type          | Target label (classification)  |

## 📈 Model Output

- Predicts the fault type based on input sensor readings.
- Provides probability scores for each class.
- Accessible via REST API endpoint.

## 📍 End Users

- Maintenance Teams  
- Operations Managers  
- OEMs (Original Equipment Manufacturers)  
- Grid Engineers

## 🔮 Future Scope

- Multi-label classification  
- Time series forecasting  
- Automatic model retraining  
- IoT device integration  
- Expansion to broader failure types
