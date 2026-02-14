# MS4 – Week4

## 1. Problem & Solution Description
### Problem Description

The selected problem is food waste in Bogotá, specifically at the household level. According to data from the National Planning Department (DNP), 34% of the food produced in Colombia is lost, which is equivalent to almost 10 million tons per year. This issue not only threatens food security but also has a significant environmental impact, as food loss and waste generate approximately 8% of the country’s greenhouse gas emissions, according to the Ministry of Environment and Sustainable Development.

In the context of households, food waste is often caused by poor planning, overbuying, and inadequate food management. Addressing and minimizing this problem would not only contribute to environmental sustainability by reducing emissions and resource waste, but would also have a positive economic impact on users, helping households save money by making more efficient use of the food they purchase.

Desperdicio de alimentos en Colombia: nuevo plan para reducirlo. (2025, September 10). Minambiente.gov.co. https://www.minambiente.gov.co/minambiente-lanza-estrategia-para-frenar-desperdicio-de-10-millones-de-toneladas-de-alimentos/
### Proposed Solution Description
The proposed solution is a mobile application that combats household food waste by integrating a digital inventory system with proactive consumption tools. By allowing users to track their groceries and receive automated expiration alerts, the app ensures that food is consumed before it spoils, directly addressing the common problem of forgotten items. To drive long-term behavioral change, the platform translates wasted food into financial loss reports, using economic motivation and personalized storage tips to encourage more responsible habits. Finally, the app optimizes resource use by analyzing waste patterns and suggesting creative recipes based on ingredients nearing their end-of-life, turning potential waste into sustainable, cost-effective meals.

## 2. Analytics Persona
<img width="862" height="934" alt="image" src="https://github.com/user-attachments/assets/47f8654b-15ac-429e-b172-b6fd0e75ff84" />

## 3. Problems – Alternatives – Solutions (PAS)

![PAS - Marco 1](https://github.com/user-attachments/assets/ccb3b689-9046-4d75-b592-d4a9c96abf12)



https://miro.com/app/board/uXjVGCzK6sA=/?share_link_id=548353244355

## 4. Context Canvas (ZOOM IN 🔍)
The Context Canvas presents a comprehensive view of the mobile application designed to reduce household food waste in Bogotá by integrating personas, app interactions, and backend services within a real-world usage environment. The canvas connects the identified behavioral problem—poor planning, overbuying, and limited food visibility—with four representative personas whose motivations range from environmental responsibility to economic savings. It defines top features aligned with each persona’s needs, explicitly detailing user interactions such as barcode scanning, notification management, and routine configuration. The app column outlines how the system interacts with device components (camera, local storage, notifications, GPS), what data is stored locally to ensure offline functionality, and how it differentiates itself from existing solutions by combining inventory tracking, financial waste visualization, and predictive analytics. The backend services section specifies cloud storage, analytics engines, and machine learning components required to process consumption patterns and automate food recognition, while also acknowledging technical, regulatory, and performance constraints. Overall, the canvas demonstrates how the solution operates within technological, environmental, and human limitations, ensuring that the proposed app is context-aware, feasible, and aligned with the behavioral realities of its target users.
![Empathy Map - v](https://github.com/user-attachments/assets/d7ac4ca2-bdb9-4f52-a667-541a8b550ae2)


## 5. Business Questions

### Type 1 – App's telemetry
This type of questions is related to crashes, bugs, performance, stability issues, etc.

| ID | Business Question | Purpose / Decision Supported | Data Source |
|----|-------------------|------------------------------|-------------|
| T1.1 | What is the average response time of the expiration alert system when generating notifications after a product is registered by the user? | Monitor app performance and reliability of alerts to ensure they are delivered in real-time. | App telemetry logs |
| T1.2 | What is the crash rate of the application when the user attempts to scan a barcode using the camera? | Identify stability issues in the scanning module to prioritize bug fixes. | Crashlytics / Error logs |

---

### Type 2 – Direct user experience improvement
This type of questions is focused on improving the user experience in the daily usage/interaction.

| ID | Business Question | Purpose / Decision Supported | Data Source |
|----|-------------------|------------------------------|-------------|
| T2.1 | How many days remain before each registered food item in the user’s inventory expires? | Help users prioritize food consumption to reduce waste. | User inventory data |
| T2.2 | How much money has the user saved this month by consuming food before its expiration date instead of wasting it? | Motivate users through financial feedback displayed on the dashboard. | Purchase price + consumption records |
| T2.3 | How much time does the average new user take to complete the onboarding process and log their first item? | Measure the learning curve to simplify the interface for new users. | Session time logs |
| T2.4 | Which specific screen in the food logging flow has the highest abandonment rate? | Identify UI friction points to redesign the navigation and improve data entry. | Screen flow / Drop-off analytics |

---

### Type 3 – Features analysis
This type of questions helps the business to decide about the implementation of a new feature or removal/update of an existing one.

| ID | Business Question | Purpose / Decision Supported | Data Source |
|----|-------------------|------------------------------|-------------|
| T3.1 | Which app features are used less than three times per week on average by users? | Decide which features (e.g., social sharing) should be deprecated or improved. | Feature usage analytics |
| T3.2 | Which recipe recommendation feature generates the highest reduction in reported food waste among active users over a one-month period? | Evaluate effectiveness of the recipe recommendation feature to justify further development. | Waste reports + recipe usage logs |
| T3.3 | What is the accuracy rate of the automatic expiration date recognition feature compared to manual user corrections? | Determine if the AI model needs retraining or if the feature should be removed due to low trust. | AI prediction logs vs. User edits |

---

### Type 4 – Benefits from data
This type of questions help the business to understand how they can make profit or take advantage from its data with third party companies.

| ID | Business Question | Purpose / Decision Supported | Data Source |
|----|-------------------|------------------------------|-------------|
| T4.1 | What behavioral patterns distinguish 'Passive' users (who ignore expiration alerts) from 'Proactive' users (who use suggested recipes)? | Segment users to sell aggregated consumer behavior insights to supermarkets or food producers. | User interaction history / Notification response logs |

---

### Type * – Impact (Mixed)
This type of questions is meant to answer more than one topic from the other four types (User Benefit + Business Benefit).

| ID | Business Question | Purpose / Decision Supported | Data Source |
|----|-------------------|------------------------------|-------------|
| T5.1 | How can the app determine the optimal time to remind users to consume a specific food item based on their historical consumption speed? | Improve user experience with personalized notifications and optimize server push notification schedules. | Historical consumption data |
| T5.2 | How can the conversion of suggested recipes into inventory consumption be used to predict product repurchase cycles for the placement of targeted third-party advertising? | Generate revenue by selling timed ad slots to brands while helping users restock efficiently. | Inventory depletion rates + Recipe conversion data |

## 6. Value–Data (VD) Map

The Visualization Data Map (VD Map) presented below illustrates the complete data flow designed to answer the key business questions that drive the proposed solution for reducing household food waste in Bogotá. Following a top-down approach, each business question—classified by type (telemetry, user experience, feature analysis, data benefits, and mixed impact)—is traced backward through its required visual representation and the necessary data aggregations, until reaching the raw data sources that must be collected by the mobile application. The map clearly distinguishes between the six core databases (Users, Inventory, Consumption, Waste, Recipes, and Activity Logs) and shows how they are filtered, joined, or aggregated to generate the insights that will be presented to users via dashboards, notifications, charts, and internal reports. By making explicit the relationship between what the app collects and what it delivers, this VD Map ensures that every analytical feature is both feasible and aligned with the goal of minimizing food waste while maximizing economic and environmental impact for Colombian households.

<img width="900" alt="vdmap drawio (1)" src="https://github.com/user-attachments/assets/68929146-1c06-4ab3-afe6-e5ea8174412b" />

https://drive.google.com/file/d/1GoQJw6BWN7gntwxgKJMgLfEVGYoWFLqt/view?usp=sharing
