# 🚀 Case Study: OjolBoost – Automation for Driver Productivity & Data Accuracy

## **Overview**
**OjolBoost** is an experimental automation project designed to help ride-hailing drivers (*ojol*) improve their productivity and optimize income through **data analysis, predictive insights, and workflow automation**.  
The project integrates **QA testing principles**, **API validation**, and **n8n workflow orchestration** to ensure every automation node performs accurately and consistently.

---

## **Objectives**
- Automate repetitive daily reporting tasks such as **trip data collection**, **earnings tracking**, and **performance monitoring**.  
- Validate and test **data synchronization** between APIs and Google Sheets for consistent reporting.  
- Ensure **accuracy**, **stability**, and **maintainability** through continuous testing and detailed logging.

---

## **My Role**
As a **Quality Assurance & Automation Engineer**, I was responsible for:
- Designing **test scenarios** to verify automation workflows within n8n.  
- Performing **API testing and response validation** for integrated services (e.g., Google Sheets API, OpenAI endpoints).  
- Building **error-handling and retry mechanisms** to maintain workflow reliability.  
- Conducting **load and stress testing** to assess workflow stability under daily automation loads.

---

## **QA & Testing Approach**

| **Phase** | **Description** |
|------------|-----------------|
| **1. Workflow Validation** | Verified node configurations (Trigger, HTTP Request, Parser, and Output) for correct input–output mapping. |
| **2. Data Accuracy Testing** | Compared expected vs actual results between API responses and Google Sheets logs. |
| **3. Exception Handling** | Simulated API failures and network interruptions to validate retry logic and notification triggers. |
| **4. Performance & Scalability** | Measured n8n workflow execution time under simulated daily load of 100+ entries. |

---

## **Key Results**
✅ Reduced manual report entry time by **80%**  
✅ Achieved workflow success rate of **98%** after QA-driven optimization  
✅ Implemented automated test logs for full workflow traceability  
✅ Scalable design ready for AI model integration (Gemini / GPT-4o / Qwen)

---

## **Tools & Technologies**
- 🧠 **Automation Platform:** n8n (self-hosted via Docker)  
- 🐍 **Testing Framework:** Python (Qxf2, Requests, PyTest)  
- 🔗 **APIs Used:** Google Sheets API, OpenAI API  
- 📊 **Monitoring:** Google Sheets + custom error-notification workflow  

---

## 🧩 OjolBoost Workflow Architecture

```mermaid
flowchart LR
    subgraph A[Driver's Data Input]
        A1[Trip Data] --> A2[Earnings Data]
        A3[Target Progress] --> A2
    end

    subgraph B[n8n Automation Flow]
        B1[Trigger Schedule (Daily)] --> B2[API Request Node]
        B2 --> B3[Data Validation Node]
        B3 --> B4[Condition Node (If/Else)]
        B4 -->|Valid| B5[Append Data to Google Sheets]
        B4 -->|Invalid| B6[Send Error Notification]
        B5 --> B7[Update Status Log]
    end

    subgraph C[External Systems]
        C1[Google Sheets API]
        C2[OpenAI API (Gemini / GPT-4o)]
    end

    subgraph D[QA Process]
        D1[Test Scenarios & Test Data]
        D2[SQL Validation Queries]
        D3[Automation Logs Review]
    end

    %% Connections
    A --> B1
    B5 --> C1
    B6 --> C1
    B3 --> D1
    B7 --> D3
    C2 --> B2

    style A fill:#FFD580,stroke:#333,stroke-width:1px,color:#000
    style B fill:#8EC5FC,stroke:#333,stroke-width:1px,color:#000
    style C fill:#C3FBD8,stroke:#333,stroke-width:1px,color:#000
    style D fill:#FFCCCB,stroke:#333,stroke-width:1px,color:#000
```

---

## 🧠 Explanation
This diagram illustrates how the **OjolBoost automation workflow** operates:

1. **Driver’s data** (trip details, income, and targets) are automatically processed by **n8n** through a daily scheduler.  
2. The data is **validated**, filtered, and then stored in **Google Sheets** for analysis and monitoring.  
3. If inconsistencies occur, **error notifications** are triggered automatically.  
4. The **QA process** monitors all nodes — ensuring data integrity, system reliability, and full test coverage.  
5. Optional integrations with **AI models (Gemini, GPT-4o)** provide analytical insights or forecast potential income zones.

---

## 🔍 Key QA Insight
Through this project, I demonstrated how **QA validation principles** can be embedded into real-world **automation pipelines** — combining testing discipline with automation flow to create an efficient, self-healing system.

---
