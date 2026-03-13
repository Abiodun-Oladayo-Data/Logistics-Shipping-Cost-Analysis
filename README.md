# Logistics Shipping Cost and Delivery Performance Analysis

## Project Overview

Transportation and logistics operations generate large volumes of operational data that can be analyzed to improve efficiency, reduce costs, and enhance delivery performance. This project analyzes shipment data to understand the key factors influencing transportation cost, shipment delays, and delivery times.

Using Python and data analysis libraries, the project explores how shipment characteristics such as transportation mode, shipment distance, weight, and carrier performance impact operational outcomes. The goal of the analysis is to identify patterns and insights that could support better transportation planning and operational decision-making.

---

## Objectives

The main objectives of this project are to:

• Identify the key drivers of shipping cost  
• Analyze delivery performance across transportation modes  
• Evaluate carrier reliability and delay patterns  
• Explore relationships between shipment distance, weight, and cost  
• Generate actionable insights that could support logistics optimization

---

## Dataset

The dataset contains simulated shipment records representing transportation operations. Each record includes shipment characteristics and delivery performance metrics.

### Key Variables

- **shipment_id** – Unique shipment identifier  
- **origin** – Shipment origin location  
- **destination** – Shipment destination location  
- **shipment_mode** – Transportation mode (Parcel, LTL, Truckload, Air, Ocean)  
- **carrier** – Logistics carrier handling the shipment  
- **distance_miles** – Distance between origin and destination  
- **weight_lb** – Shipment weight  
- **ship_date** – Date the shipment was sent  
- **delivery_date** – Date the shipment was delivered  
- **promised_delivery_days** – Expected delivery time  
- **actual_delivery_days** – Actual delivery time  
- **delayed** – Indicator of whether the shipment was delayed  
- **shipping_cost_usd** – Total cost of shipment

---

## Technologies Used

Python  
Pandas  
NumPy  
Matplotlib  
Seaborn  
Scikit-learn (optional modeling)

---

## Data Preparation

Data preprocessing included:

- Converting date columns to datetime format
- Creating a **transit_days** feature by calculating the difference between delivery date and shipment date
- Inspecting the dataset for missing values and inconsistencies
- Preparing variables for analysis and visualization

---

## Exploratory Data Analysis

The analysis focuses on several key operational metrics:

### Cost Analysis
Average shipping cost is analyzed across transportation modes to determine which shipping methods are most expensive.

### Carrier Performance
Delay rates are evaluated by carrier to understand differences in reliability.

### Delivery Time Analysis
Average delivery times are compared across shipment modes to identify speed differences between transportation methods.

### Cost Drivers
Correlation analysis is conducted to evaluate how shipment distance and weight influence shipping cost.

---

## Key Visualizations

The project includes several charts that highlight operational patterns:

- Average Shipping Cost by Transportation Mode  
- Delay Rate by Carrier  
- Average Delivery Time by Shipment Mode  
- Shipping Cost vs Distance Relationship  
- Correlation Heatmap of Shipment Variables

These visualizations help illustrate cost drivers, operational performance differences, and transportation patterns within the dataset.

---

## Key Insights

Some insights from the analysis include:

- Shipment distance shows a moderate positive relationship with shipping cost.
- Air shipments tend to have the highest transportation cost but the fastest delivery times.
- Ocean shipments provide lower cost options but typically involve longer transit times.
- Carrier performance varies, with some carriers showing higher delay rates than others.

---

## Business Recommendations

Based on the analysis, several operational recommendations can be considered:

• Optimize transportation mode selection to balance cost and delivery speed.  
• Monitor carrier delay rates to identify reliability issues.  
• Analyze high-cost routes to identify potential efficiency improvements.  
• Use shipment data analytics to support data-driven transportation planning.

---

## Conclusion

This project demonstrates how shipment and logistics data can be analyzed to uncover operational insights and improve transportation decision-making. By applying Python-based data analysis techniques, organizations can better understand cost drivers, evaluate carrier performance, and optimize logistics operations.

---

## Author

Abiodun Oladayo
