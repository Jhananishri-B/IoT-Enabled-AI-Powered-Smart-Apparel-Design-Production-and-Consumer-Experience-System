# IoT-Enabled AI-Powered Smart Apparel Design, Production and Consumer Experience System

![AI Powered](https://img.shields.io/badge/AI-Powered-blue?style=for-the-badge)
![IoT Enabled](https://img.shields.io/badge/IoT-Enabled-green?style=for-the-badge)
![Industry 4.0](https://img.shields.io/badge/Industry-4.0-orange?style=for-the-badge)
![Textile Innovation](https://img.shields.io/badge/Textile-Innovation-purple?style=for-the-badge)

**Connecting Textile Manufacturing with AI, IoT and Intelligent Automation**

An integrated digital platform for textile manufacturers, buyers, designers and consumers.

![Status](https://img.shields.io/badge/Status-In_Development-yellow?style=flat-square)
![Domain](https://img.shields.io/badge/Domain-Textile_Technology-8A2BE2?style=flat-square)
![Team](https://img.shields.io/badge/Team-MindSparks-blue?style=flat-square)

---

## 1. Problem Statement

The textile and apparel manufacturing industry involves multiple interconnected processes, including fabric sourcing, design customization, material selection, sample approval, production planning, quality inspection and product delivery. However, many small and medium-scale textile manufacturers still depend on manual records, disconnected communication channels and repeated physical visits to buyer companies for presenting fabric samples, collecting feedback and obtaining design approvals.

These fragmented workflows lead to delays in approvals, inefficient coordination, limited visibility into production activities, inventory management difficulties and challenges in identifying potential buyers and suppliers. Additionally, manufacturers often lack access to real-time machine monitoring and automated fabric quality inspection systems, making it difficult to identify production abnormalities and defects at an early stage.

There is a need for an integrated digital platform that connects textile manufacturers, buyers, designers and consumers while combining Artificial Intelligence, Internet of Things (IoT) and computer vision to improve efficiency, collaboration, production monitoring and quality management across the textile value chain.

## 2. Description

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

## 3. Key Features

### AI-Powered Design and Discovery

- **AI Design Studio:** Provides AI-assisted apparel design suggestions, design customization and fabric recommendations based on buyer requirements.
- **Digital Fabric Explorer:** Enables manufacturers to publish digital fabric catalogs containing fabric images, composition, GSM, specifications, pricing and availability.
- **Manufacturer Network:** Connects textile manufacturers, buyers, garment companies, designers and exporters through a dedicated business networking and collaboration platform.

### Business and Production Management

- **Sample and Approval Room:** Enables buyers and manufacturers to exchange sample designs, submit modifications, review revisions and approve designs digitally, reducing repeated physical visits.
- **Quotation and Order Management:** Supports quotation requests, price estimation, order placement, order status tracking and business transactions.
- **Production Control Tower:** Provides centralized production visibility through machine status, production progress, sensor readings, quality information and alerts.

### IoT and Smart Manufacturing

- **IoT-Based Machine Monitoring:** Uses ESP32 and connected sensors to monitor machine vibration, temperature and current consumption, enabling real-time machine status monitoring and abnormal-condition alerts.
- **Smart Inventory Tracking:** Integrates RFID-based fabric inventory tracking to improve material identification and stock movement monitoring.
- **Environmental Monitoring:** Uses temperature and humidity sensors to monitor textile storage and production environments.
- **Finished Product Tracking:** Uses QR codes to identify and track finished products during packaging, warehouse storage and dispatch.

### AI and Intelligent Analytics

- **AI-Based Fabric Defect Detection:** Uses camera-based computer vision to identify fabric defects such as holes, stains, tears and weaving irregularities.
- **Predictive Analytics:** Applies machine learning to identify abnormal machine behaviour, estimate production delays and support demand forecasting.
- **Textile Intelligence Assistant:** Uses Retrieval-Augmented Generation (RAG) to answer textile-related queries using manufacturer catalogs, fabric specifications, quality guidelines, certifications and manufacturing documents.

### Consumer Experience

- **Consumer Marketplace:** Provides a B2C platform where finished apparel products can be showcased and made available to consumers.
- **Business Collaboration:** Supports communication and collaboration between textile industry stakeholders.
- **Product Traceability:** Tracks materials and finished products across manufacturing and dispatch stages.

## 4. Technologies Used

| Category | Technologies |
|---|---|
| Frontend | React.js, Tailwind CSS, Recharts |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| Machine Learning | Python, Scikit-learn, TensorFlow / PyTorch |
| Generative AI and RAG | Large Language Models, LangChain, Vector Database |
| Computer Vision | OpenCV, YOLO / CNN |
| IoT Hardware | ESP32, Vibration Sensor, Temperature Sensor, Current Sensor, RFID Reader, Camera |
| Communication Protocols | MQTT, HTTP, REST APIs |
| Data Visualization | Recharts, Real-Time Dashboard Components |

## 5. Tools Used

| Tool | Purpose |
|---|---|
| Visual Studio Code | Development environment |
| Git and GitHub | Version control and project collaboration |
| Figma | UI/UX design and prototyping |
| Postman | Backend API testing |
| Arduino IDE | ESP32 programming and hardware integration |
| MQTT Explorer | IoT communication and message monitoring |
| Jupyter Notebook | Machine learning experimentation |
| pgAdmin | PostgreSQL database management |

## 6. Team Members

### Team MindSparks

| Name | Roll Number | Responsibility |
|---|---|---|
| JHANANISHRI B | 7376242AD192 | Team Lead, System Architecture and AI Integration |
| AKALYA S | 7376242AD113 | Frontend Development and Dashboard Implementation |
| SHARMILA M | 7376242CB152 | Backend Development and Database Management |
| TABITHA MERIN CLITUS | 7376242CB156 | IoT Hardware Integration and Sensor Data Acquisition |
| SUBHIKSHA KODIBASS | 7376241CS415 | Computer Vision and Fabric Defect Detection |
| YUVASHRI M | 7376241CS476 | Machine Learning, RAG Integration and Testing |

## 7. How to Run

The project is currently in the development and implementation planning stage. Detailed setup instructions will be added as the frontend, backend, AI modules and hardware components are implemented.

**Setup instructions: To be added.**

---

### Team MindSparks

**Reimagining Textile Manufacturing Through Intelligent Technology**

![AI](https://img.shields.io/badge/AI-Intelligence-blue?style=flat-square)
![IoT](https://img.shields.io/badge/IoT-Connectivity-green?style=flat-square)
![CV](https://img.shields.io/badge/Computer_Vision-purple?style=flat-square)
![Smart Manufacturing](https://img.shields.io/badge/Smart_Manufacturing-orange?style=flat-square)
