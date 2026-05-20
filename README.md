# SQL-Swiftship-Logistics-Database-Analytics
## Database Management and Business Analysis Using SQL

---

##  Table of Contents

- [Project Overview](#project-overview)
- [Business Problem](#business-problem)
- [Project Objectives](#project-objectives)
- [Database Description](#database-description)
- [Database Schema Overview](#database-schema-overview)
- [Data Dictionary](#data-dictionary)
- [SQL Concepts and Techniques Used](#sql-concepts-and-techniques-used)
- [Business Questions and SQL Solutions](#business-questions-and-sql-solutions)
- [Data Analysis and Findings](#data-analysis-and-findings)
- [Key Insights](#key-insights)
- [Recommendations](#recommendations)
- [Challenges Encountered](#challenges-encountered)
- [Conclusion](#conclusion)
- [Skills Demonstrated](#skills-demonstrated)
- [Author](#author)


## Project Overview

The **SwiftShip Logistics SQL Project** focused on designing and managing a logistics database for a fictional logistics company named **SwiftShip Logistics**.

The project involved creating a structured relational database to manage logistics operations such as client registration, shipment tracking, and item information. SQL queries were then used to answer business-related questions and generate operational insights.

This project demonstrates practical SQL skills in database creation, data management, querying, and business analysis.



## Business Problem

Logistics companies manage large volumes of shipment and customer information daily. Without a properly designed database, it becomes difficult to:

- Monitor shipment costs
- Track delivery performance
- Identify customer distribution
- Analyze shipment patterns
- Understand item and category costs
- Generate business insights for decision-making

SwiftShip Logistics required a database system capable of organizing operational data and supporting business intelligence through SQL analysis.

## Project Objectives

The objectives of this project were to:

- Design a logistics database using SQL
- Create and manage relational tables
- Store shipment, client, and item information
- Perform business analysis using SQL queries
- Answer logistics-related business questions
- Generate insights to support business decisions

## Database Description

The database was created using SQL Data Definition Language (DDL).

### Database Creation

```sql
DROP DATABASE IF EXISTS swiftship_logistics;
CREATE DATABASE swiftship_logistics;
USE swiftship_logistics;
```

The project contains three major tables:

1. `client_informations`
2. `shipment_records`
3. `items_records`

---

## Database Schema Overview

The database follows a relational structure.

### Tables

### `client_informations`
Stores client registration information.

### `shipment_records`
Stores shipment details including delivery status, shipment cost, pickup and delivery locations, and shipment weight.

### `items_records`
Stores shipment item details such as item category and cost.

### Relationship Structure

```text
client_informations
        |
        | client_id
        |
shipment_records
        |
        | shipment_id
        |
items_records
```

---

## Data Dictionary
**1. client_informations**

| Column | Data Type | Description |
|----------|----------|-------------|
| client_id | INT | Unique client identifier |
| client_type | ENUM | Sender, Receiver or Both |
| first_name | VARCHAR | Client first name |
| last_name | VARCHAR | Client last name |
| email | VARCHAR | Client email |
| gender | VARCHAR | Gender |
| date_of_birth | DATE | Client birth date |
| city | VARCHAR | Client city |

---
**2. shipment_records**

| Column | Data Type | Description |
|----------|----------|-------------|
| shipment_id | INT | Unique shipment identifier |
| client_id | INT | Linked client identifier |
| pickup_location | VARCHAR | Pickup location |
| delivery_location | VARCHAR | Delivery location |
| total_weight_lbs | DECIMAL | Shipment weight |
| delivery_status | VARCHAR | Shipment status |
| cost | DECIMAL | Shipping cost |

---

 **3. items_records**

| Column | Data Type | Description |
|----------|----------|-------------|
| item_id | INT | Unique item identifier |
| shipment_id | INT | Linked shipment identifier |
| item_name | VARCHAR | Item name |
| category | VARCHAR | Product category |
| cost | DECIMAL | Item cost |

---

## SQL Concepts and Techniques Used

This project demonstrates the use of:

- Database Creation (DDL)
- Table Creation
- Aggregate Functions
- Filtering using `WHERE`
- `GROUP BY`
- `ORDER BY`
- `HAVING`
- `INNER JOIN`
- `LEFT JOIN`
- `LIKE`
- Data Analysis Queries


## Business Questions and SQL Solutions


### 1. Total Shipping Cost for Successfully Delivered Shipments**

**Business Question**
What is the total shipping cost for all successfully delivered shipments?
**SQL Query**

```sql
SELECT SUM(cost) AS total_shipping_cost
FROM shipment_records
WHERE delivery_status = 'delivered';
```

**Explanation**
This query calculates the total cost of shipments that were successfully delivered.

---

### 2. Pickup Location with Highest Average Shipment Weight

**Business Question**
Which pickup location has the highest average shipment weight?

**SQL Query**

```sql
SELECT pickup_location,
AVG(total_weight_lbs) AS average_shipment_weight
FROM shipment_records
GROUP BY pickup_location
ORDER BY average_shipment_weight DESC
LIMIT 1;
```
**Explanation**
The query identifies the pickup location handling the heaviest shipments on average.

---

### 3. Minimum, Maximum and Average Item Cost for Each Product Category

**Business Question**
What are the minimum, maximum and average item costs across product categories?

**SQL Query**

```sql
SELECT category,
MIN(cost) AS min_cost,
MAX(cost) AS max_cost,
AVG(cost) AS avg_cost
FROM items_records
GROUP BY category
ORDER BY category;
```
**Explanation**
This query compares pricing patterns across product categories.

---

### 4. City with Highest Number of Registered Clients

**Business Question**
Which city has the highest number of registered clients?

**SQL Query**

```sql
SELECT COUNT(*) AS total_clients,
city
FROM client_informations
GROUP BY city
ORDER BY total_clients DESC
LIMIT 1;
```
**Explanation**
This query identifies the city with the largest customer base.

---

### 5. Items Containing "Bag" and Shipment Locations

**Business Question**
Which items contain the word "bag" and where are they being shipped from and delivered to?

**SQL Query**

```sql
SELECT i.item_id,
i.item_name,
s.pickup_location,
s.delivery_location
FROM items_records i
JOIN shipment_records s
ON i.shipment_id = s.shipment_id
WHERE i.item_name LIKE '%bag%';
```

**Explanation**
This query tracks bag-related items and their shipment routes.

---

### 6. High-Value Shipments Above 10,000

**Business Question**
Which shipments have total item costs exceeding 10,000?

**SQL Query**

```sql
SELECT shipment_id,
SUM(cost) AS total_item_cost
FROM items_records
GROUP BY shipment_id
HAVING SUM(cost) > 10000
ORDER BY total_item_cost DESC;
```
**Explanation**
The query identifies shipments with high-value items.

---

### 7. Clients and Shipment IDs Including Clients Without Shipments

**Business Question**
Which clients have shipments and which do not?

**SQL Query**

```sql
SELECT c.client_id,
c.first_name,
c.last_name,
s.shipment_id
FROM client_informations c
LEFT JOIN shipment_records s
ON c.client_id = s.client_id
ORDER BY c.client_id, s.shipment_id;
```

**Explanation**
The `LEFT JOIN` ensures that all clients are displayed, including those without shipment records.

## Data Analysis and Findings

The analysis focused on:

- Delivery cost performance
- Shipment weight patterns
- Product category pricing
- Client geographic distribution
- Shipment routing
- High-value shipments
- Customer shipment activity

These findings provide operational and customer-level insights.

---

## Key Insights

1. Delivery Cost Monitoring is Essential
Successfully delivered shipments directly contribute to logistics expenses.

2. Shipment Weight Differs Across Locations
Certain pickup locations manage heavier shipments, indicating demand or warehouse specialization.

3. Product Categories Have Different Pricing Patterns
Minimum, maximum and average costs vary across product categories.

4. Client Distribution is Uneven
Some cities contribute significantly more clients than others.

5. Shipment Patterns Can Be Tracked Through Item Types
Bag-related items reveal route and demand patterns.

6. High-Value Shipments Need Closer Attention
Shipments exceeding 10,000 represent high-value operations requiring monitoring.

7. Some Clients Have No Shipment Activity
Customer registration does not always lead to shipment transactions.


## Recommendations

Based on the findings:

- Monitor delivery costs regularly
- Allocate resources to high-weight pickup locations
- Track high-value shipments carefully
- Develop strategies to engage inactive clients
- Study high-performing cities for expansion opportunities
- Use shipment patterns for operational planning


## Challenges Encountered

Some challenges during the project included:

- Designing relational database structures
- Writing accurate JOIN conditions
- Aggregating shipment data correctly
- Aligning SQL logic with business questions

These challenges strengthened SQL and database management skills.

## Conclusion

The SwiftShip Logistics SQL Project demonstrates how SQL can be used not only for data storage but also for business analysis and operational decision-making.

Through database design, relational modeling, and analytical querying, the project generated meaningful insights into logistics operations and customer activity.

---

## Skills Demonstrated

- SQL
- Database Design
- Relational Databases
- Data Analysis
- Data Querying
- Aggregate Functions
- JOIN Operations
- Business Intelligence
- Problem Solving
- GitHub Documentation

### Author

**Balqess Oladimeji**  
**Data Analyst | SQL Enthusiast**



