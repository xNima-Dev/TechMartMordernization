# 🛒 TechMart Modernization - Enterprise Distributed E-Commerce Architecture

[![Java 11](https://img.shields.io/badge/Java-11-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![Jakarta EE 10](https://img.shields.io/badge/Jakarta%20EE-10-1B365D?style=for-the-badge&logo=jakartaee&logoColor=white)](https://jakarta.ee/)
[![GlassFish 7](https://img.shields.io/badge/Server-GlassFish%207.x-3A3A3A?style=for-the-badge&logo=eclipseide&logoColor=white)](https://glassfish.org/)
[![Hibernate](https://img.shields.io/badge/ORM-Hibernate%2FJPA-59666C?style=for-the-badge&logo=hibernate&logoColor=white)](https://hibernate.org/)
[![MySQL](https://img.shields.io/badge/Database-MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)

**TechMart Modernization** is an asynchronous, event-driven Enterprise E-Commerce application refactored using **Jakarta EE 10** specifications and **Java 11**. Engineered for high scalability, fault tolerance, and decoupled transaction processing utilizing **EJB**, **JMS (Message Queues)**, and **JAX-RS RESTful Architecture**.

---

## 🎬 Demo & Preview

> **Watch System Demo Video / Interactive Preview:**  
<img width="800" height="536" alt="REC-20260623083418-ezgif com-video-to-gif-converter" src="https://github.com/user-attachments/assets/b6f21a53-3942-4e11-95a9-f88bf254d2a2" />

> 

---

## ⚙️ Enterprise Architecture & Tech Stack

### ⚙️ Backend Frameworks & Core Technologies
* **Language & Edition:** Java 11 / Jakarta EE 10
* **Application Server:** Eclipse GlassFish 7.x (v7.0.25)
* **REST APIs:** Jakarta RESTful Web Services (JAX-RS) — Controller Architecture & Endpoint Routing.
* **Enterprise Beans (EJB):**
  * `Stateful Beans` — Dynamic Session State & `ShoppingCartBean`
  * `Stateless Beans` — High-performance `OrderProcessorBean` & `InventoryManagerBean`
* **Messaging & Asynchronous Processing:**
  * **JMS (Jakarta Messaging) & MDB (Message-Driven Beans):** Non-blocking order checkout queue processing via `jms/OrderQueue` for scalable throughput.

### 🎨 Frontend Technologies
* **Structure & UI:** HTML5 & Modern CSS / Bootstrap (Control Center Dashboard Interface).
* **Scripting & API Consumption:** Vanilla JavaScript (ES6+) utilizing `async / await` and native `fetch()` API for asynchronous JAX-RS REST endpoints communication.

### 🗄️ Database & Resources
* **DBMS:** MySQL Database (Production Relational Storage).
* **ORM Framework:** Hibernate / JPA (Jakarta Persistence API) for Entity-Relational Mapping.
* **Embedded / Driver Engine:** Apache Derby JDBC Driver (Bundled with GlassFish App Server).

### 🛠️ Build & IDE Tools
* **Build Tool:** Apache Maven (`pom.xml` dependency & build management).
* **IDE:** IntelliJ IDEA Ultimate Edition.

---

## 📐 Distributed Enterprise System Architecture
<img width="1224" height="1030" alt="image" src="https://github.com/user-attachments/assets/2ad83e39-b63f-46bd-b482-9aaa11795306" />



---

## ✨ Key Technical Highlights

- ⚡ **Asynchronous Order Processing:** Uses **JMS & MDBs** (`jms/OrderQueue`) to decouple frontend checkout flows from database writes, preventing request timeout during traffic spikes.
- 🏬 **State Management with EJB:** Manages transactional persistence and cart session logic using Stateful & Stateless Enterprise JavaBeans.
- 🔌 **Restful Architecture:** Clean separation of concerns through JAX-RS controllers serving JSON payloads to dynamic JavaScript views.
- 🗃️ **ORM Persistence:** High-performance database mapping using JPA and Hibernate criteria queries over MySQL.

---

## 🚀 Local Installation & Setup Guide

### Prerequisites
* JDK 11 Installed & Configured
* Eclipse GlassFish Server 7.x (7.0.25)
* MySQL Server & Apache Maven
* IntelliJ IDEA Ultimate

### Build & Deployment Steps

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/xNima-Dev/TechMartMordernization.git
Database Setup:

Create a MySQL Database named techmart_db.

Configure JDBC Connection Pool and JDBC Resource (jdbc/TechMartDS) inside the GlassFish Admin Console (http://localhost:4848).

JMS Queue Configuration (GlassFish):

Create a JMS Connection Factory: jms/TechMartQueueConnectionFactory

Create a JMS Destination Resource Queue: jms/OrderQueue

Build & Deploy:

Bash
cd TechMartMordernization
mvn clean package
Deploy the generated .war / .ear file to GlassFish 7.x Application Server.

### 👨‍💻 Developer
Nimsara Kavidu
Enterprise Fullstack & Distributed Systems Engineer
- GitHub: [@xNima-Dev](https://github.com/xNima-Dev)
- LinkedIn: [Nimsara Kavidu](https://www.linkedin.com/in/nimsara-kavindhu-014ba7301)
- 📧 nimsarakavindhu@gmail.com
