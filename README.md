# Portfolio Repository: Production-Grade Project Showcase

> **Professional Note:** Having built and deployed numerous commercial applications, I realized that much of my most impactful work remained locked in private enterprise repositories. To better demonstrate my technical depth and architectural thinking to potential partners and employers, I am publishing these curated portfolio repositories. I have worked on many projects, and I am now consolidating these representations to share my capabilities and open doors for new opportunities.

**Notice:** This repository represents a **Live Production System**. Due to commercial sensitivity and intellectual property agreements, the full source code is not public. However, I have included:
1.  **Architecture Overviews:** Deep dives into the "why" and "how" of the system logic.
2.  **Core Logic Snippets:** Selected high-impact code samples to demonstrate my standards.
3.  **Live Demos:** Fully functional environments to explore the system firsthand.

---

# **Lara ERP: Enterprise Financial ERP and Management**

A high-performance, custom-engineered ERP solution designed for enterprise-level financial accuracy and automated billing. This system was built from the ground up to handle high-stakes financial data, serving as a mission-critical engine for real-world companies where data integrity is the highest priority.

#### *Project Timeline: December May 2024- September 2025*

![frontend_landing](https://raw.githubusercontent.com/Mohit-Hasan/lara-erp-monolithic/refs/heads/main/screenshots/1.png)

---

## **Project Philosophy and Engineering Ethics**

This project is built on a "Zero-Dependency" philosophy for core features. Unlike typical implementations that rely on third-party packages, this system was engineered natively to ensure maximum security, full code ownership, and 100% predictable behavior.

* **Custom-Built RBAC:** Instead of using popular packages like Spatie, I engineered a custom Role-Based Access Control (RBAC) system from scratch. This allows for granular permission management precisely tailored to the system's unique transactional needs.  
* **Data Accuracy First:** Since this system manages significant financial flows, the architecture is focused on atomic operations. Every calculation—from wallet balances to net margins—is handled by custom logic designed to ensure zero rounding errors and perfect financial reconciliation.  
* **Framework-Native Engineering:** Built using the native power of Laravel 10\. By avoiding external feature-packages, the system maintains a minimal attack surface and avoids "dependency hell," making it significantly more stable for enterprise deployment.  
* **Real-World Reliability:** ***This is not a "practice" project;*** the architecture is designed to serve real businesses where every decimal point matters and transactional consistency is mandatory. ***And yes it's serving.***

## **Features and Functionalities**

The system is organized into specialized modules that handle the full lifecycle of enterprise operations, from procurement to final profit analysis.

### **Business and Operations**

* **Sales Management:** Comprehensive workflow including Sales List, Add Sale, Payment In List, Add Payment In, and decoupled Link Generate tools.  
* **Product and Inventory:** Advanced management of Product List, Add Product, and hierarchical Category systems.  
* **Purchase and Supply Chain:** Systematic tracking via Purchase List, Add Purchase, Payment Out List, and Add Payment Out.  
* **TeleSales CRM:** Specialized modules for Remainder List (Today/Upcoming) and Customer Notes to track interaction history.  
* **Expense Manager:** Precise tracking through Add Expense, Expense List, and categorized Expense Reports.  
* **Transactions Ledger:** Distinct, immutable logs for Customer Transactions and Supplier Transactions to maintain a perfect audit trail.  
* **Wallet Manager:** A ground-up implementation of a virtual ledger featuring Wallet Overview and Wallet Logs for 100% accurate balance tracking.

### **User and Access Governance**

* **Admin Management:** Dedicated controls for Admin List and Add Admin tiers.  
* **Customer Management:** Centralized Customer List, Add Customer, and specialized Labels List for segmentation.  
* **Supplier Management:** Comprehensive directory for Supplier List and Add Supplier.  
* **Staff Administration:** Full control over Staff List, Add Staff, and custom-built Roles and Permissions (including Add Roles).

### **Systems and Advanced Analytics**

* **Intelligent Reporting:** A central Reports Overview dashboard for real-time business health monitoring.  
* **Data-Driven Insights:** Specialized analytical engines for Sales Reports, Purchases Reports, and mission-critical Loss | Profit Reports.  
* **System Configuration:** Native interfaces for General Configuration and Payment Gateway (bKash, EPS, UddoktaPay) API integrations.

---

### Live Demonstration & Access
You can explore the live system to test the workflows, UI responsiveness, and administrative capabilities.

* **Live Demo URL:** [https://laraerp.mohithasan.com](https://laraerp.mohithasan.com)

#### **Test Credentials**

| Account Type | Email Address | Password |
| :--- | :--- | :--- |
| **Administrator** | `01700000000` | `password` |
| **Staff** (All Permission) | `0190000001` | `password` |
| **Staff** (Limited Permission) | `0190000002` | `password` |
| **User / Customer** | `0180000001` | `password` |

*Note: Data in the demo environment is reset periodically in every hour (UTC). Please do not use sensitive real-world information during testing.*

---

## **System Previews**

![UI_2](https://raw.githubusercontent.com/Mohit-Hasan/lara-erp-monolithic/refs/heads/main/screenshots/2.png)

![UI_3](https://raw.githubusercontent.com/Mohit-Hasan/lara-erp-monolithic/refs/heads/main/screenshots/3.png)

![UI_4](https://raw.githubusercontent.com/Mohit-Hasan/lara-erp-monolithic/refs/heads/main/screenshots/4.png)

![UI_5](https://raw.githubusercontent.com/Mohit-Hasan/lara-erp-monolithic/refs/heads/main/screenshots/5.png)

![UI_6](https://raw.githubusercontent.com/Mohit-Hasan/lara-erp-monolithic/refs/heads/main/screenshots/6.png)

![UI_7](https://raw.githubusercontent.com/Mohit-Hasan/lara-erp-monolithic/refs/heads/main/screenshots/7.png)

![UI_8](https://raw.githubusercontent.com/Mohit-Hasan/lara-erp-monolithic/refs/heads/main/screenshots/8.png)

![UI_9](https://raw.githubusercontent.com/Mohit-Hasan/lara-erp-monolithic/refs/heads/main/screenshots/9.png)

![UI_10](https://raw.githubusercontent.com/Mohit-Hasan/lara-erp-monolithic/refs/heads/main/screenshots/10.png)

![UI_11](https://raw.githubusercontent.com/Mohit-Hasan/lara-erp-monolithic/refs/heads/main/screenshots/11.png)


## **Tech Stack and Security**

* **Backend Core:** Laravel 10 (Custom Logic Implementation)  
* **Database:** MySQL (Optimized Relational Schema for Financial Auditing)  
* **Security Layer:** Native multi-guard authentication for Admin, Staff, and Customer isolation.  
* **Transactional Logic:** Atomic database operations to ensure data integrity during high-load financial writes.

## **Roadmap to SaaS and Future Evolution**

Currently, this repository represents the high-performance **Standalone Enterprise Foundation**. This version is officially finalized as the commercial deal for this project was successfully closed.

### **Completed SaaS Foundation**

Beyond this standalone version, the architecture was designed for a **Multi-Tenant SaaS Billing Automation** platform. I have already completed the core foundational logic for this, including:

* **Parent-Child & Subdomain Automation:** Fully automated tenant onboarding and isolation.  
* **Automated Billing Logic:** Systems for automated subscription lifecycles, plans, limits, and service suspension.  
* **Enterprise Modules:** Branch-as-module operations, multi-currency support, and complex buy/sell workflows.

While the project deal is closed and I will not be continuing further development on this specific version, the SaaS foundation remains complete and highly functional. I may introduce these automated SaaS components in a separate repository soon.

### **Professional Transition to High-Level System Design**

Simultaneous with the completion of this project and my graduation, I decided to leverage my foundational knowledge of Computer Science, Data Structures, and Algorithms to move into more advanced engineering paths. I am now deep-diving into **FAANG-level System Design** and **Distributed Architectures**, transitioning into the **Spring Boot (Java)** ecosystem to master:

* **Microservices & Decoupling:** Shifting from monolithic architectures toward highly scalable, decoupled service-oriented designs.  
* **Horizontal Scaling & CI/CD:** Engineering systems capable of handling massive traffic with automated deployment pipelines and elastic scaling.  
* **Enterprise Cloud Ecosystems:** Implementing sophisticated shared-database strategies and high-availability global APIs.  

---

### Repository Structure
This repository is a **Portfolio Representation**. To protect commercial intellectual property, the full source code is not public. Instead, core logic implementation is showcased via selected snippets.

```text
├── sample_code/
├── screenshots/
└── README.md
```

---

### Explore Other Projects
I have curated a selection of my work to showcase different architectural patterns and business solutions. Feel free to explore them:

[![GlobalShop](https://img.shields.io/badge/Project-GlobalShop-black?style=for-the-badge&logo=github)](https://github.com/mohit-hasan/globalshop-commerce-platform)
[![Classroom](https://img.shields.io/badge/Project-ClassFlow-black?style=for-the-badge&logo=github)](https://github.com/mohit-hasan/classroom-management-system)
[![WHMCSNexus](https://img.shields.io/badge/Project-WHMCSNexus-black?style=for-the-badge&logo=github)](https://github.com/mohit-hasan/whmcs-nexus-control-plane)
[![JournalAppSpring](https://img.shields.io/badge/Project-JournalApp-black?style=for-the-badge&logo=springboot&logoColor=white)](https://github.com/mohit-hasan/journal-app-spring-boot)
[![LaraERP](https://img.shields.io/badge/Project-LaraERP-6DB33F?style=for-the-badge&logo=github)](https://github.com/mohit-hasan/lara-erp-monolithic)