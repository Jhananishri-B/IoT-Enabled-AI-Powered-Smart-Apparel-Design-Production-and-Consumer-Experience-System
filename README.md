# IoT-Enabled AI-Powered Smart Apparel Design, Production and Consumer Experience System

\<div align="center">

&#x20; \<img src="[https://img.shields.io/badge/AI-Powered-blue?style=for-the-badge](https://img.shields.io/badge/AI-Powered-blue?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/IoT-Enabled-green?style=for-the-badge](https://img.shields.io/badge/IoT-Enabled-green?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Industry-4.0-orange?style=for-the-badge](https://img.shields.io/badge/Industry-4.0-orange?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Textile-Innovation-purple?style=for-the-badge](https://img.shields.io/badge/Textile-Innovation-purple?style=for-the-badge)" />

&#x20; \<h3>Connecting Textile Manufacturing with AI, IoT and Intelligent Automation\</h3>

&#x20; \<p>
&#x20;   An integrated digital platform for textile manufacturers, buyers, designers and consumers.
&#x20; \</p>

&#x20; \<img src="[https://img.shields.io/badge/Status-In%20Development-yellow?style=flat-square](https://img.shields.io/badge/Status-In%20Development-yellow?style=flat-square)" />
&#x20; \<img src="[https://img.shields.io/badge/Domain-Textile%20Technology-8A2BE2?style=flat-square](https://img.shields.io/badge/Domain-Textile%20Technology-8A2BE2?style=flat-square)" />
&#x20; \<img src="[https://img.shields.io/badge/Team-MindSparks-blue?style=flat-square](https://img.shields.io/badge/Team-MindSparks-blue?style=flat-square)" />

\</div>

---

## Problem Statement

The textile and apparel manufacturing industry involves multiple interconnected processes, including fabric sourcing, design customization, material selection, sample approval, production planning, quality inspection and product delivery. However, many small and medium-scale textile manufacturers still depend on manual records, disconnected communication channels and repeated physical visits to buyer companies for presenting fabric samples, collecting feedback and obtaining design approvals.

These fragmented workflows lead to delays in approvals, inefficient coordination, limited visibility into production activities, inventory management difficulties and challenges in identifying potential buyers and suppliers. Additionally, manufacturers often lack access to real-time machine monitoring and automated fabric quality inspection systems, making it difficult to identify production abnormalities and defects at an early stage.

There is a need for an integrated digital platform that connects textile manufacturers, buyers, designers and consumers while combining Artificial Intelligence, Internet of Things (IoT) and computer vision to improve efficiency, collaboration, production monitoring and quality management across the textile value chain.

## Description

The **IoT-Enabled AI-Powered Smart Apparel Design, Production and Consumer Experience System** is a centralized web-based platform designed to digitalize and connect textile manufacturing workflows, from fabric discovery and design customization to production monitoring, quality inspection and finished-product delivery.

The platform provides manufacturers with digital catalogs to showcase fabrics, materials, product specifications and manufacturing capabilities. Buyers and designers can explore available materials, connect with manufacturers, submit design requirements, request quotations and collaborate digitally through a sample and approval management system. An AI-powered Design Studio assists users with design suggestions, fabric recommendations and material alternatives based on their requirements.

The platform integrates IoT hardware to collect real-time manufacturing data. ESP32-based sensor modules monitor machine parameters such as vibration, temperature and current consumption. RFID-based inventory tracking, environmental monitoring and QR-based product tracking support other stages of the manufacturing workflow. Camera-based computer vision enables automated fabric defect identification.

Collected data is transmitted to the backend for storage, visualization and analysis. AI and machine learning capabilities support predictive maintenance, production forecasting, anomaly detection and quality inspection. A Retrieval-Augmented Generation (RAG) based Textile Intelligence Assistant provides information from textile catalogs, fabric specifications, quality guidelines and manufacturing documentation.

The platform also includes a manufacturer networking system for business collaboration and an optional consumer marketplace that enables finished apparel products to reach a wider audience.

### System Architecture and Workflow

```mermaid
flowchart TD
    A["Textile Manufacturers"] --> B["Digital Fabric Catalog"]
    C["Buyers and Designers"] --> D["AI Design Studio"]

    B --> E["Manufacturer-Buyer Collaboration"]
    D --> E

    E --> F["Sample Submission and Approval"]
    F --> G["Quotation and Order Management"]
    G --> H["Production Planning"]

    H --> I["IoT Hardware and Sensors"]
    I --> J["Real-Time Data Collection"]
    J --> K["Backend and Database"]

    K --> L["AI Analytics and Predictive Maintenance"]
    K --> M["Production Dashboard"]

    H --> N["Camera-Based Fabric Inspection"]
    N --> O["Computer Vision Defect Detection"]

    O --> P["Quality Management"]
    L --> P
    P --> Q["Finished Product Tracking"]
    Q --> R["Delivery and Consumer Marketplace"]

    S["Textile Knowledge Documents"] --> T["RAG-Based Textile Assistant"]
    T --> D

    classDef users fill:#DCEBFF,stroke:#2563EB,color:#172554,stroke-width:2px
    classDef platform fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:2px
    classDef hardware fill:#FCE7F3,stroke:#DB2777,color:#831843,stroke-width:2px
    classDef ai fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:2px
    classDef output fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95,stroke-width:2px

    class A,C users
    class B,D,E,F,G,H,K,M,Q platform
    class I,J,N hardware
    class L,O,T ai
    class P,R output
```

## Key Features

\<table> \<tr> \<td width="50%">

### AI Design Studio

AI-assisted apparel design suggestions, design customization and fabric recommendations.

\</td>
\<td width="50%">

### Digital Fabric Explorer

Digital catalogs with fabric images, composition, GSM, pricing and availability.

\</td>
\</tr>
\<tr>
\<td>

### Manufacturer Network

Connects manufacturers, buyers, garment companies, designers and exporters.

\</td>
\<td>

### Sample and Approval Room

Digital sample submission, design revisions, feedback and approval management.

\</td>
\</tr>
\<tr>
\<td>

### Quotation and Order Management

Quotation requests, price estimation, order placement and order tracking.

\</td>
\<td>

### IoT Machine Monitoring

ESP32-based monitoring of vibration, temperature and current consumption.

\</td>
\</tr>
\<tr>
\<td>

### AI Fabric Defect Detection

Camera-based computer vision to identify holes, stains, tears and weaving irregularities.

\</td>
\<td>

### Smart Inventory Tracking

RFID-based fabric inventory tracking and QR-based finished-product identification.

\</td>
\</tr>
\<tr>
\<td>

### Environmental Monitoring

Temperature and humidity monitoring in textile storage and production environments.

\</td>
\<td>

### Production Control Tower

Centralized visibility into machine status, production progress, sensor readings and alerts.

\</td>
\</tr>
\<tr>
\<td>

### Predictive Analytics

Machine learning for abnormal-condition detection, production delay prediction and demand forecasting.

\</td>
\<td>

### Textile Intelligence Assistant

RAG-based assistant for textile catalogs, specifications, certifications and manufacturing documents.

\</td>
\</tr>
\</table>

### Additional Capabilities

- **Consumer Marketplace:** Enables finished apparel products to reach consumers through a B2C platform.
- **Business Collaboration:** Supports communication and collaboration between textile industry stakeholders.
- **Product Traceability:** Tracks materials and finished products across manufacturing and dispatch stages.

## Technologies Used

\<div align="center">

| Category              | Technologies                               |
| --------------------- | ------------------------------------------ |
| Frontend              | React.js, Tailwind CSS, Recharts           |
| Backend               | Python, FastAPI                            |
| Database              | PostgreSQL                                 |
| Machine Learning      | Python, Scikit-learn, TensorFlow / PyTorch |
| Generative AI and RAG | LLMs, LangChain, Vector Database           |
| Computer Vision       | OpenCV, YOLO / CNN                         |
| IoT Hardware          | ESP32, Sensors, RFID Reader, Camera        |
| Communication         | MQTT, HTTP, REST APIs                      |
| Data Visualization    | Recharts, Real-Time Dashboard Components   |

\</div>

## Tools Used

| Tool               | Purpose                           |
| ------------------ | --------------------------------- |
| Visual Studio Code | Development environment           |
| Git and GitHub     | Version control and collaboration |
| Figma              | UI/UX design and prototyping      |
| Postman            | Backend API testing               |
| Arduino IDE        | ESP32 programming                 |
| MQTT Explorer      | IoT message monitoring            |
| Jupyter Notebook   | ML experimentation                |
| pgAdmin            | PostgreSQL database management    |

## Team Members

\<div align="center">

### Team MindSparks

\</div>

| Name                 | Roll Number  | Responsibility                                       |
| -------------------- | ------------ | ---------------------------------------------------- |
| JHANANISHRI B        | 7376242AD192 | Team Lead, System Architecture and AI Integration    |
| AKALYA S             | 7376242AD113 | Frontend Development and Dashboard Implementation    |
| SHARMILA M           | 7376242CB152 | Backend Development and Database Management          |
| TABITHA MERIN CLITUS | 7376242CB156 | IoT Hardware Integration and Sensor Data Acquisition |
| SUBHIKSHA KODIBASS   | 7376241CS415 | Computer Vision and Fabric Defect Detection          |
| YUVASHRI M           | 7376241CS476 | Machine Learning, RAG Integration and Testing        |

## How to Run

The project is currently in the development and implementation planning stage. Detailed setup instructions will be added as the frontend, backend, AI modules and hardware components are implemented.

```bash
# Clone the repository
git clone <your-github-repository-url>

# Navigate into the project
cd <your-project-folder>

# Setup instructions will be added during implementation
```

**Current Status:** To be added.

---

\<div align="center">

### Team MindSparks

**Reimagining Textile Manufacturing Through Intelligent Technology**

\<sub>AI • IoT • Computer Vision • Smart Manufacturing • Digital Collaboration\</sub>

\</div>
