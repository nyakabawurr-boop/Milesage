# 🚚 Milesage – Last-Mile Optimizer

> A web-based route optimization assistant for delivery, field service, and logistics teams who plan routes from spreadsheets.

---

## 🎯 The Problem

Most last-mile delivery and field-service operations still start in Excel. A dispatcher gets a large file of orders, a fixed number of vehicles, and a few hours to “make it work.” Routes are usually built by sorting on postcode or distance and assigning stops by gut feel.

This leads to avoidable extra kilometres, higher fuel and labour costs, and unbalanced routes where some drivers are overloaded while others are under-used. It’s also hard for analysts and managers to test “what-if” scenarios or justify routing decisions with numbers, not just experience.

Milesage tackles this problem by turning a messy orders spreadsheet into a transparent, optimized routing plan that can be explored, compared, and exported in minutes.

---

## 💡 The Solution

Milesage is a **prescriptive analytics** app focused on the **Vehicle Routing Problem (VRP)**.

- It accepts **any CSV/Excel**: you simply map which columns are stop IDs, latitude/longitude, demand (e.g. weight or quantity), and optional time windows.
- It builds **two routing plans**:
  - A **naive baseline** that mimics simple manual routing.
  - An **optimized plan** using Google **OR-Tools** to solve a capacitated VRP, with optional time windows and clustering.
- It then **compares them** side by side:
  - total distance, total driving time, and total cost  
  - percentage savings  
  - vehicle utilisation and route balance.

An **Automatic Configuration** mode scans the dataset, estimates demand and stop density, and proposes reasonable parameters (fleet size, capacity, route duration, depot hours). If the first optimisation attempt is infeasible, the app automatically relaxes constraints within safe bounds instead of just failing.

This combination of optimisation modeling, smart defaults, and business KPIs turns Milesage into a practical decision-support tool, not just a math demo.

---

## 🚀 Live Demo

**[Try it here →](https://drive.google.com/file/d/1DuYUAjJLWbvH37KeRyAUw4fWn3ZNesD0/view?usp=sharing)**

<img width="1917" height="1078" alt="Screenshot 2025-12-13 233724" src="https://github.com/user-attachments/assets/2c5a0477-12c0-4652-baa6-9e26d9de10ee" />

---

## ⚙️ How It Works

1. **Upload & Map Data**  
   Upload a delivery dataset (CSV/Excel), then map columns:  
   - Stop ID / Order ID  
   - Latitude & Longitude  
   - Optional: demand, depot flag, time windows, service time  

2. **Configure the Model**  
   Choose **Automatic** or **Manual** configuration:  
   - Number of vehicles, vehicle capacity  
   - Maximum route duration, depot opening/closing hours  
   - Cost per vehicle, per km, and per hour  
   - Optional clustering by region or K-means on coordinates  

3. **Optimize & Review**  
   Milesage builds a naive and an OR-Tools-optimized routing plan, then:  
   - calculates distance, time, cost, and utilisation metrics  
   - visualises routes on an interactive map  
   - lets you save scenarios, compare them, and export route manifests.

### The Analytics Behind It

- **Data**
  - Order-level data with location (lat/lon), demand, and optional timestamps.
  - Large datasets are supported: the app can load hundreds of thousands of rows and intelligently sample or cluster stops for optimisation.

- **Optimization Model**
  - **Vehicle Routing Problem (VRP)** with:
    - distance-based objective (minimise total distance or time)
    - optional vehicle capacity constraints (using demand)
    - optional time windows (earliest/latest service time)
    - optional clustering into regions or depots.
  - Implemented with **Google OR-Tools** routing solver.

- **Decision Logic**
  - Generate a **naive route** (e.g. greedy nearest-neighbour) as baseline.
  - Run an **optimized route plan** with chosen constraints.
  - Compute KPIs and utilisation/fairness metrics:
    - per-vehicle distance, time, load
    - route balance across the fleet
    - on-time performance when time windows are active.
  - Support **scenario saving and comparison** to answer “what if we changed X?”

---

## 📊 Example Output
Xe dù (Umbrella delivery service) is a startup enterprise in Ho Chi Minh City, Vietnam, which focus on providing delivery service with agility, cost-effective and oriented towards people. The dataset was created aiming to provide basic needs for routing optimization algorithms research, which play a crucial role in the company core value.

A typical optimisation run produces:
<img width="1878" height="760" alt="Screenshot 2025-12-13 234645" src="https://github.com/user-attachments/assets/4be921a3-06f5-4b63-a347-4e46e346864d" />

- **Summary KPIs**
  - Naive vs Optimized:
    - Total distance (km)  
    - Total drive time (hours)  
    - Total cost ($)  
    - % reduction in distance and cost  
    - Vehicles used  

- **Per-Vehicle Route Table**
  <img width="1829" height="735" alt="Screenshot 2025-12-13 234748" src="https://github.com/user-attachments/assets/bfdbc377-f599-492b-ac29-3a0ebd9db14b" />
  
  - Vehicle ID  
  - Number of stops  
  - Route distance & duration  
  - Total load carried  
  - Optional: on-time delivery stats  

- **Interactive Route Map**
  <img width="1919" height="826" alt="Screenshot 2025-12-13 235028" src="https://github.com/user-attachments/assets/4ee3dd00-36f8-4b67-a706-67068f45b7d2" />

  - Real basemap (OpenStreetMap / Carto tiles)  
  - Depot highlighted  
  - One colour per vehicle route  
  - Full-screen mode and zoom to inspect neighbourhoods.

- **Exports**
  https://drive.google.com/file/d/1QlSsH5ZH9upf6wTzsiqCDbqWL8jpLOCu/view?usp=sharing
  [milesage_report_20251214_045130.pdf](https://github.com/user-attachments/files/24147654/milesage_report_20251214_045130.pdf)

  - CSV: per-vehicle “driver manifest” with ordered stops.  
  - (Optional) PDF summary report with KPIs and route overview.

---

## 🛠️ Technology Stack

- **Frontend / UI:** Streamlit  
- **Routing & Optimization:** Google OR-Tools (VRP / VRPTW)  
- **Data Handling:** pandas, NumPy  
- **Mapping & Visualisation:** Folium, streamlit-folium  
- **Clustering (optional):** scikit-learn (e.g. K-means on coordinates)  
- **Reporting & Export:** CSV exports; optional PDF via Python reporting library  

**Data Sources (examples used for testing):**

- Public last-mile and supply-chain datasets (e.g. Kaggle delivery and supply chain geospatial datasets).  
- Synthetic order data generated for scenario testing.

---

## 🎓 About This Project

Built as part of **ISOM 839 – Prescriptive Analytics**  
**Program:** M.S. in Business Analytics, Suffolk University.

**Author:** Raymond Royal Nyakabawu  
**LinkedIn:** _[www.linkedin.com/in/raymond-royal]_  
**Email:** _[nyakabawurr@gmail.com]_

---

## 🔮 Future Possibilities

With more time and real-world integration, Milesage could evolve into:

- A **multi-depot, multi-shift routing tool** with driver breaks and vehicle types.
- A full **TMS-style module** with live traffic feeds and API integration to WMS/ERP systems.
- A **SaaS product** for SMEs that don’t have in-house data science:
  - user accounts, saved projects, and scheduled daily route runs  
  - richer reporting (CO₂ emissions, service-level scorecards)  
  - integration with mobile apps for live driver navigation and proof-of-delivery.

The core engine is already there; the next step is plugging it into real operations.

---

## 🎬 Demo Video

[Watch the 3-minute walkthrough →](https://drive.google.com/file/d/1DuYUAjJLWbvH37KeRyAUw4fWn3ZNesD0/view?usp=sharing)
