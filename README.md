# AI Data Annotation & Global Operations Portfolio

**Owner:** Amani Talluri | Operations & AI Data Annotation Team Lead  
**LinkedIn:** [linkedin.com/in/amani-t-9b0989447](https://www.linkedin.com/in/amani-t-9b0989447) | **Contact:** atalluri42@gmail.com  

---

## Overview
This repository showcases production-grade operational frameworks, Standard Operating Procedures (SOPs), Quality Assurance (QA) audit rubrics, and global governance models built over **8+ years** of leading multi-pod AI/ML data annotation and service delivery teams across **India, EMEA, Poland, Costa Rica, and Romania**.

---

## Repository Contents
1. **Multi-Domain AI/ML Data Annotation Workflows** (Computer Vision, 3D LiDAR, Hardware Defect Detection, Smart Home & Monodomain Classification)
2. **Global Operations, WFM & Client Governance Model** (WBRs, Change Management, Cross-Regional Training, Cab Rostering & Shrinkage Control)
3. **Sample QA Gold-Standard Audit Dataset:** [`qa_audit_sample_dataset.csv`](./qa_audit_sample_dataset.csv)

---

## 1. Multi-Domain AI/ML Annotation & QA Workflows

### A. Autonomous Driving & 3D LiDAR / 2D Vision
* **3D LiDAR Cuboid & Sensor Fusion:** Annotated dynamic road agents (`Vehicles`, `Pedestrians`, `Cyclists`) across sequential point-cloud frames with strict bounding tightness and multi-frame Track ID consistency.
* **2D Bounding Box & Vehicle Indicator Detection:** Drew tight bounding boxes around objects of interest and annotated granular vehicle states, including **turn signals, brake lights, hazard indicators**, occlusion levels, and truncation tags.

### B. Hardware & Device Defect Annotation
* **iPad / iPhone Screen Defect Detection:** Identified, localized, and classified display anomalies (dead pixels, backlight bleed, micro-scratches, mura defects, and touch-sensor artifacts) using standardized severity rubrics.
* **HomeKit & HomeLab Electronics:** Annotated smart-home devices, sensor triggers, hardware states, and IoT interaction logs for device-recognition and automation models.

### C. Monodomain & Human-Centric Classification Workflows
* **Human Annotation & Pose/Attribute Tagging:** Annotated human subjects, body keypoints, gestures, demographic/attribute tags, and interaction states under strict privacy and policy guidelines.
* **Monodomain Object Taxonomies:** Built and audited domain-specific annotation guidelines across **Human Monodomain**, **Animal Monodomain**, and **Sculpture Monodomain** datasets—resolving fine-grained visual edge cases and inter-class ambiguities.

### D. LLM / RLHF & GIS Mapping Workflows
* **LLM Label & Response Evaluation:** Validated model-generated intent, safety, and topic labels alongside pairwise response ranking for factual accuracy and hallucination control.
* **GIS Point-of-Interest (POI) Verification:** Verified rooftop coordinates, business status, and address accuracy against ground-truth sources.

---

## 2. End-to-End Operations, WFM & Global Team Leadership

### Global Cross-Regional Delivery & Training
* **Regions Supported:** Managed cross-functional alignment, ramp-ups, and new AI/ML project onboarding across **EMEA, Poland, Costa Rica, and Romania**.
* **Training & SOP Development:** Authored end-to-end Standard Operating Procedures (SOPs), visual edge-case guides, and Training Need Analysis (TNA) modules to certify new regional teams on complex AI/ML guidelines.
* **Calibration & Change Management:** Led weekly client and internal QA calibration sessions to align global teams on guideline updates, edge-case rulings, and change management rollouts.

### Client Governance & WBR Reporting
* **Client & Stakeholder Management:** Acted as primary operational point of contact for global Program Managers and client stakeholders.
* **Weekly Business Reviews (WBRs):** Designed executive PowerPoint (PPT) presentations and MIS dashboards covering throughput, quality trends, root cause analysis (5 Why & Fishbone), and corrective action plans.

### Workforce Management (WFM) & People Operations
* **Floor & Transport Logistics:** Took full ownership of shift scheduling, attendance tracking, **shrinkage control**, and **cab scheduling & transport rostering** to guarantee uninterrupted SLA coverage.
* **Quality Audits & 1-on-1 Coaching:** Conducted daily quality checks, facilitated structured **1-on-1 feedback sessions**, and drafted **Key Performance Indicator (KPI) scorecards** to drive accountability, skill growth, and attrition reduction.

---

## 3. Quality Assurance (QA) & Defect Taxonomy

| Defect Code | Project Domain | Severity | Root Cause & Corrective Action |
| :--- | :--- | :--- | :--- |
| `Loose_Or_Clipped_BBox` | Vehicles / Pedestrians / 3D LiDAR | Major | Zoom-level enforcement and bounding tightness calibration |
| `Indicator_State_Missed` | Vehicle Indicators | Major | Frame-by-frame temporal verification before finalizing state labels |
| `Screen_Defect_Misclassified` | iPad / iPhone Screen Defects | Critical | Reference gallery calibration on subtle mura vs. scratch artifacts |
| `Monodomain_Edge_Case_Error` | Human / Animal / Sculpture Monodomain | Major | SOP visual decision-tree updates and regional refresher training |
| `Wrong_Object_Or_LLM_Label` | Human Annotation & LLM Eval | Critical | Dual-review audit sampling and claim-by-claim verification |
