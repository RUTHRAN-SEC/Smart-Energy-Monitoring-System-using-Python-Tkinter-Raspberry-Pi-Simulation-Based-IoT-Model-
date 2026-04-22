# Smart Energy Monitor

A Python based GUI application that simulates real time monitoring of household appliance energy consumption.  
This project calculates power usage, estimates electricity cost, stores readings in CSV format, and visualizes consumption trends using charts.

---

## Project Overview

The Smart Energy Monitor is designed to help users understand how much electricity individual appliances consume. Unlike traditional energy meters, this system provides:

- Appliance-wise monitoring
- Real time simulation of voltage & current
- Automatic power calculation
- Energy consumption in kWh
- Cost estimation in ₹
- Graphical visualization of usage trends

This project can be extended for real IoT hardware integration using Raspberry Pi.

---

## Features

- User Authentication (Login System)
- Appliance Selection (TV, Fan, Fridge, Lights)
- Real time Voltage & Current Simulation
- Power Calculation (W = V × I)
- Automatic Cost Estimation
- CSV Data Logging
- Real Time Graph Visualization using Matplotlib
- User Friendly Tkinter GUI

---

## Project Architecture


Login Module
     ↓
Appliance Selection
     ↓
Sensor Simulation
     ↓
Power Calculation
     ↓
CSV Data Storage
     ↓
Visualization & Cost Summary


---

## Technologies Used

- Python 3
- Tkinter (GUI)
- Matplotlib (Visualization)
- Pandas (Data Processing)
- CSV Module (Data Storage)
- Random Module (Sensor Simulation)
- Datetime Module

---

## Installation & Setup

1. Clone the repository
```
git clone https://github.com/ruthran-sec/smart-energy-monitor.git
```

2. Install required libraries
```
pip install matplotlib pandas
```

3. Run the application
```
python main.py
```

---

## How It Works

- User logs in using predefined credentials.
- Selects an appliance.
- System simulates voltage (210–240V) and current (0.5–10A).
- Calculates power consumption.
- Stores readings every 0.5 seconds.
- Displays energy usage graph.
- Calculates total kWh and cost.

---

## Future Enhancements

- Integration with Raspberry Pi & real sensors
- Cloud storage integration (AWS/Firebase)
- Mobile app version
- AI-based consumption prediction
- Email/SMS alert system
- Multi-user role system
- Smart home automation integration

---

## Project Objective

To create awareness about energy consumption and provide an interactive, scalable monitoring solution that can evolve into a real world IoT based energy management system.

---

## Author
### RUTHRAN 
