
<div align="center">

<img src="./banner.png" width="100%" alt="Vilas Sonawane | SailPoint ISC and IdentityNow" />

# VILAS SONAWANE

### SailPoint ISC / IdentityNow | IAM & IGA

**Identity Lifecycle • Application Onboarding • Access Governance • REST APIs**

</div>

---

## 👨‍💻 About Me

I'm **Vilas Sonawane**, focused on **Identity and Access Management (IAM)**, **Identity Governance and Administration (IGA)**, and **SailPoint Identity Security Cloud (ISC) / IdentityNow**.

My technical interests include identity lifecycle automation, enterprise application onboarding, access governance, access certification, provisioning, deprovisioning and IAM production support.

This GitHub portfolio showcases independent demonstration projects, technical documentation, sample configurations, automation scripts and reproducible test scenarios.

| Area | Focus |
|---|---|
| 🎯 Primary Focus | SailPoint ISC / IdentityNow |
| 🔐 Identity Security | IAM, IGA, RBAC and Least Privilege |
| 🔄 Identity Lifecycle | Joiner-Mover-Leaver Automation |
| 🧩 Integrations | Workday, Active Directory, Microsoft Entra ID and ServiceNow concepts |
| ⚙️ Automation | REST APIs, JSON Transforms and Workflows |
| 📊 Governance | Access Certifications and SoD Policies |
| 🛠️ Technical Support | Troubleshooting and Health Monitoring |
| 📂 Portfolio | Independent IAM and IGA Demonstration Projects |

---

## 🛠️ Technologies & Tools

### Identity Governance and Administration

| Technical Area | Skills and Portfolio Topics |
|---|---|
| IAM Platform | SailPoint ISC / IdentityNow |
| Identity Lifecycle | Identity Profiles, Lifecycle States, JML Automation |
| Access Management | Access Profiles, Roles, RBAC, Access Requests |
| Access Governance | Certifications, SoD Policies, Least Privilege |
| Application Onboarding | JDBC, Delimited File, SCIM, Web Services |
| Enterprise Integrations | Workday, Active Directory, Microsoft Entra ID, ServiceNow |
| Customization | JSON Transforms, Cloud Rules, Connector Rules, Workflows |
| APIs and Tools | REST APIs, Postman, SailPoint CLI, SP-Config, Git |
| Connectivity | Virtual Appliance (VA), IQService |
| Programming and Data | Java, BeanShell, Python, PowerShell, SQL, JSON |
| Monitoring and Support | Aggregation, Correlation, Provisioning, Troubleshooting |

---

## 🏗️ Identity Governance Architecture

The following diagram illustrates a conceptual SailPoint ISC identity governance architecture.

```mermaid
flowchart TD

    HR["Workday / HR Source"]
    ISC["SailPoint Identity Security Cloud"]
    IP["Identity Profiles"]
    LS["Lifecycle States"]
    JML["JML Automation"]
    RBAC["Roles and Access Profiles"]
    CERT["Access Certification"]
    SOD["SoD Policy Checks"]
    VA["Virtual Appliance / IQService"]
    AD["Active Directory"]
    ENTRA["Microsoft Entra ID"]
    SNOW["ServiceNow"]
    APP["Enterprise Applications"]
    AUDIT["Audit and Compliance"]

    HR --> ISC
    ISC --> IP
    IP --> LS
    LS --> JML
    ISC --> RBAC
    ISC --> CERT
    ISC --> SOD
    JML --> VA
    VA --> AD
    ISC --> ENTRA
    ISC --> SNOW
    ISC --> APP
    CERT --> AUDIT
    SOD --> AUDIT

    classDef primary fill:#17365d,stroke:#38bdf8,color:#fff;
    classDef integration fill:#2563eb,stroke:#1d4ed8,color:#fff;
    classDef governance fill:#047857,stroke:#059669,color:#fff;

    class ISC,IP,LS,JML primary;
    class HR,VA,AD,ENTRA,SNOW,APP integration;
    class RBAC,CERT,SOD,AUDIT governance;
```

---

## 🚀 SailPoint ISC Project Portfolio

This portfolio focuses on SailPoint ISC identity lifecycle management, application onboarding, access governance, enterprise integration, configuration management and technical support.

All projects are independent educational demonstrations using synthetic data and simulated integration scenarios.

| No. | Project | Technical Focus | Status |
|:-:|---|---|:-:|
| 01 | [Workday-Driven Joiner-Mover-Leaver Automation](https://github.com/vilassonawaneit-wq/sailpoint-isc-jml-automation) | Identity Lifecycle, JML, Transforms | ✅ Published |
| 02 | [Application Onboarding at Scale](https://github.com/vilassonawaneit-wq/sailpoint-isc-application-onboarding) | Aggregation, Correlation, Connectors | ✅ Published |
| 03 | Role Mining and Access Model Rationalization | RBAC, Roles, Access Profiles | Planned |
| 04 | Access Certification and Compliance Reporting | Certifications, SoD, Audit Reporting | Planned |
| 05 | ServiceNow and SailPoint ISC Integration | REST APIs, Workflows, Ticketing | Planned |
| 06 | Sandbox-to-Production Migration and Release Management | CLI, SP-Config, Configuration Management | Planned |
| 07 | L2/L3 Production Support and VA Health Monitoring | Troubleshooting, VA, IQService | Planned |

---

<details>
<summary><b>01 — Workday-Driven Joiner-Mover-Leaver Automation</b></summary>

### Project Overview

An independent demonstration of automated identity lifecycle management based on SailPoint ISC concepts and synthetic Workday-style HR data.

The project simulates Joiner, Mover and Leaver events to demonstrate identity creation, access modification, access revocation and lifecycle reporting.

### Technical Scope

- Workday authoritative source concepts
- Identity profiles and lifecycle states
- Account aggregation and identity correlation
- JSON transforms
- Username and email generation
- Joiner, Mover and Leaver scenarios
- Provisioning and deprovisioning
- Active Directory and Entra ID integration concepts
- Role-based access assignment
- Lifecycle event reporting

### Architecture

```mermaid
flowchart LR

    A["HR Data"] --> B["Identity Profile"]
    B --> C["Lifecycle State"]
    C --> D{"JML Event"}

    D --> E["Joiner"]
    D --> F["Mover"]
    D --> G["Leaver"]

    E --> H["Create Access"]
    F --> I["Update Access"]
    G --> J["Revoke Access"]

    H --> K["Audit Report"]
    I --> K
    J --> K

    classDef primary fill:#17365d,stroke:#38bdf8,color:#fff;
    classDef joiner fill:#047857,stroke:#059669,color:#fff;
    classDef mover fill:#2563eb,stroke:#1d4ed8,color:#fff;
    classDef leaver fill:#b91c1c,stroke:#dc2626,color:#fff;

    class A,B,C,D,K primary;
    class E,H joiner;
    class F,I mover;
    class G,J leaver;
```

### Project Deliverables

- Python JML Automation Simulator
- Synthetic Employee Data
- JSON Configuration Examples
- Architecture Diagrams
- Automated Test Cases
- Expected Output Reports
- Implementation Documentation

**Technologies:** SailPoint ISC concepts, Workday concepts, JSON, Python, REST API concepts.

**Project Type:** Independent Educational Demo

**Repository:** [View Complete Project](https://github.com/vilassonawaneit-wq/sailpoint-isc-jml-automation)

**Status:** Published

</details>

---

<details>
<summary><b>02 — Application Onboarding at Scale</b></summary>

### Project Overview

An independent application onboarding demonstration covering source configuration, account validation, entitlement mapping and identity correlation using SailPoint ISC concepts.

The project simulates application onboarding through JDBC, SCIM and delimited file connector concepts using synthetic account data.

### Technical Scope

- JDBC connector concepts
- Delimited File integrations
- SCIM and Web Services connectors
- Account schema configuration
- Entitlement mapping
- Account aggregation
- Identity correlation
- Provisioning policies
- Duplicate account detection
- Source configuration validation
- Exception handling
- Onboarding reports

### Architecture

```mermaid
flowchart TD

    JDBC["JDBC Source"]
    SCIM["SCIM Source"]
    CSV["Delimited File Source"]

    JDBC --> A["Schema Validation"]
    SCIM --> A
    CSV --> A

    A --> B["Account Aggregation"]
    B --> C["Identity Correlation"]
    C --> D["Entitlement Mapping"]
    D --> E{"Validation Result"}

    E -->|Success| F["Onboarding Report"]
    E -->|Exception| G["Exception Queue"]

    classDef primary fill:#17365d,stroke:#38bdf8,color:#fff;
    classDef source fill:#2563eb,stroke:#1d4ed8,color:#fff;
    classDef success fill:#047857,stroke:#059669,color:#fff;
    classDef error fill:#b91c1c,stroke:#dc2626,color:#fff;

    class JDBC,SCIM,CSV source;
    class A,B,C,D,E primary;
    class F success;
    class G error;
```

### Project Deliverables

- Python Application Onboarding Simulator
- Synthetic Account and Identity Data
- Schema Validation Examples
- Account Correlation Logic
- Entitlement Mapping Examples
- Duplicate Account Detection
- Architecture Diagrams
- Automated Test Cases
- Expected Output Reports
- Implementation Documentation

**Technologies:** SailPoint ISC concepts, JDBC, SCIM, JSON, Python, REST API concepts.

**Project Type:** Independent Educational Demo

**Repository:** [View Complete Project](https://github.com/vilassonawaneit-wq/sailpoint-isc-application-onboarding)

**Status:** Published

</details>

---

<details>
<summary><b>03 — Role Mining and Access Model Rationalization</b></summary>

### Project Overview

Demonstration of entitlement analysis, role recommendations, access model rationalization and least privilege access management.

### Technical Scope

- Role-Based Access Control (RBAC)
- Birthright access
- Business roles
- Access profiles
- Entitlement analysis
- Role mining
- Excessive access identification
- Least privilege recommendations
- Access model optimization

### Architecture

```mermaid
flowchart LR

    A["Identity Data"] --> B["Entitlement Analysis"]
    B --> C["Role Mining"]
    C --> D["Role Recommendations"]
    D --> E["Access Profiles"]
    E --> F["Least Privilege Review"]

    classDef primary fill:#17365d,stroke:#38bdf8,color:#fff;
    class A,B,C,D,E,F primary;
```

**Technologies:** SailPoint ISC concepts, RBAC, Python, JSON.

**Project Type:** Independent Educational Demo

**Repository:** Publication pending.

**Status:** Planned

</details>

---

<details>
<summary><b>04 — Access Certification and Compliance Reporting</b></summary>

### Project Overview

Independent demonstration of identity governance, certification campaigns, access reviews, access remediation and compliance reporting.

### Technical Scope

- Manager certification
- Source owner certification
- User access reviews
- Segregation of Duties (SoD)
- Access revocation
- Remediation scenarios
- Compliance reports
- Audit evidence concepts
- Certification decision tracking

### Architecture

```mermaid
flowchart LR

    A["Access Snapshot"] --> B["Certification Review"]
    B --> C{"Access Decision"}

    C --> D["Approve"]
    C --> E["Revoke"]

    E --> F["Remediation"]
    D --> G["Audit Report"]
    F --> G

    classDef primary fill:#17365d,stroke:#38bdf8,color:#fff;
    classDef approved fill:#047857,stroke:#059669,color:#fff;
    classDef revoked fill:#b91c1c,stroke:#dc2626,color:#fff;

    class A,B,C,G primary;
    class D approved;
    class E,F revoked;
```

**Technologies:** SailPoint ISC concepts, SoD, RBAC, Python, JSON.

**Project Type:** Independent Educational Demo

**Repository:** Publication pending.

**Status:** Planned

</details>

---

<details>
<summary><b>05 — ServiceNow and SailPoint ISC Integration</b></summary>

### Project Overview

Simulation of access request processing, approval workflows and ServiceNow ticket creation using identity governance concepts.

### Technical Scope

- REST API payload examples
- Access request workflows
- Approval routing
- Automated ticket creation
- Duplicate ticket prevention
- Manual fulfillment scenarios
- Provisioning status tracking
- Error handling
- Integration reporting

### Architecture

```mermaid
flowchart LR

    A["Access Request"] --> B["Approval Workflow"]
    B --> C{"Approved?"}

    C -->|Yes| D["Mock ServiceNow Ticket"]
    C -->|No| E["Request Rejected"]

    D --> F["Fulfillment"]
    F --> G["Status Tracking"]

    classDef primary fill:#17365d,stroke:#38bdf8,color:#fff;
    classDef approved fill:#047857,stroke:#059669,color:#fff;
    classDef rejected fill:#b91c1c,stroke:#dc2626,color:#fff;

    class A,B,C,G primary;
    class D,F approved;
    class E rejected;
```

**Technologies:** SailPoint ISC concepts, ServiceNow concepts, REST APIs, JSON, Python.

**Project Type:** Independent Educational Demo

**Repository:** Publication pending.

**Status:** Planned

</details>

---

<details>
<summary><b>06 — Sandbox-to-Production Migration and Release Management</b></summary>

### Project Overview

Simulation of configuration comparison, dependency validation, environment migration and release planning for SailPoint ISC.

### Technical Scope

- Configuration export and import concepts
- SailPoint CLI
- SP-Config
- Source and transform configuration
- Identity profiles
- Access profiles and roles
- Git version control
- Deployment validation
- Dependency validation
- Rollback planning
- Release documentation

### Architecture

```mermaid
flowchart LR

    A["Sandbox Configuration"] --> B["Export"]
    B --> C["Dependency Validation"]
    C --> D["Configuration Comparison"]
    D --> E["Migration Plan"]
    E --> F["Target Validation"]
    F --> G["Release Report"]

    classDef primary fill:#17365d,stroke:#38bdf8,color:#fff;
    class A,B,C,D,E,F,G primary;
```

**Technologies:** SailPoint ISC concepts, CLI concepts, SP-Config concepts, JSON, Git, Python.

**Project Type:** Independent Educational Demo

**Repository:** Publication pending.

**Status:** Planned

</details>

---

<details>
<summary><b>07 — L2/L3 Production Support and VA Health Monitoring</b></summary>

### Project Overview

Simulation of IAM infrastructure monitoring, incident classification, health reporting and troubleshooting using synthetic operational logs.

### Technical Scope

- Virtual Appliance health
- IQService connectivity
- Aggregation failures
- Identity correlation issues
- Provisioning errors
- Incident classification
- Root cause analysis
- SLA monitoring
- Troubleshooting runbooks
- Incident reporting
- Health monitoring dashboards

### Architecture

```mermaid
flowchart LR

    A["Simulated Health Events"] --> B["Log Analysis"]
    B --> C["Severity Classification"]
    C --> D["Incident Triage"]
    D --> E["Troubleshooting"]
    E --> F["Health Report"]

    classDef primary fill:#17365d,stroke:#38bdf8,color:#fff;
    class A,B,C,D,E,F primary;
```

**Technologies:** SailPoint ISC concepts, VA concepts, IQService concepts, Python, REST APIs.

**Project Type:** Independent Educational Demo

**Repository:** Publication pending.

**Status:** Planned

</details>

---

## 📚 Additional IAM Projects

| Project | Technical Focus | Status |
|---|---|---|
| [Microsoft Entra ID - User Lifecycle Management](https://github.com/vilassonawaneit-wq/iam-user-lifecycle-management) | JML, Security Groups, PowerShell, Python | In Progress |

---

## 🗺️ SailPoint ISC Technical Roadmap

```mermaid
flowchart TD

    A["IAM Fundamentals"] --> B["SailPoint ISC"]
    B --> C["Application Onboarding"]
    B --> D["Identity Lifecycle"]
    C --> E["Aggregation and Correlation"]
    D --> F["JML Automation"]
    E --> G["Access Profiles and Roles"]
    F --> G
    G --> H["Access Certifications"]
    H --> I["SoD and Compliance"]
    I --> J["REST APIs and Workflows"]
    J --> K["Configuration Migration"]
    K --> L["Monitoring and Troubleshooting"]

    classDef roadmap fill:#17365d,stroke:#38bdf8,color:#fff;
    class A,B,C,D,E,F,G,H,I,J,K,L roadmap;
```

---

## 🎯 Career Interests

- SailPoint ISC Engineer
- SailPoint IdentityNow Engineer
- IAM Engineer
- IGA Engineer
- SailPoint Developer
- Identity Governance Consultant
- IAM Production Support Engineer

---

## 🎓 Education

| Qualification | Duration |
|---|---|
| M.Sc. Computer Science | 2020 - 2022 |
| Bachelor of Computer Applications (BCA) | 2017 - 2020 |

---

## 📫 Connect With Me

<div align="center">

**[LinkedIn](https://www.linkedin.com/in/vilas-sonawane-2405v) • [Email](mailto:sonawanev4479@gmail.com) • [GitHub](https://github.com/vilassonawaneit-wq)**

</div>

**Email:** sonawanev4479@gmail.com

**Location:** Maharashtra, India

---

## 🔒 Portfolio Disclaimer

The SailPoint ISC projects in this portfolio are independent educational demonstrations using synthetic data, sample configurations and simulated integrations.

They do not represent confidential client implementations or verified production deployments.

No employer credentials, production data, API tokens or proprietary configurations are included.

---

<div align="center">

### Identity Security | Access Governance | Automation

**SailPoint ISC • IdentityNow • IAM • IGA**

⭐ Learning, building, testing and documenting identity security solutions.

</div>
