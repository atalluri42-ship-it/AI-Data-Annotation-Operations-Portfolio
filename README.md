# AI Data Annotation & Quality Operations Portfolio

**Owner:** Amani Talluri | Operations & AI Data Annotation Team Lead  
**LinkedIn:** [linkedin.com/in/amani-t-9b0989447](https://www.linkedin.com/in/amani-t-9b0989447) | **Contact:** atalluri42@gmail.com  

---

## Overview
This repository showcases production-grade operational frameworks, Standard Operating Procedures (SOPs), Quality Assurance (QA) audit, and SLA governance trackers for high-volume **AI Data Annotation, Computer Vision (2D/3D Bounding Boxes), GIS Mapping, and LLM / RLHF Evaluation** workflows.

---

## Repository Contents
1. **Multimodal Annotation SOP & Edge-Case Taxonomy** (2D/3D Bounding Box Drawing, Object Labeling, GIS POI & LLM Evaluation)
2. **Sample QA Gold-Standard Audit Dataset:** [`qa_audit_sample_dataset.csv`](./qa_audit_sample_dataset.csv)
3. **Multi-Pod SLA, Throughput & Shrinkage Governance Model**

---

## 1. Annotation Guidelines & Operational Workflows

### A. Computer Vision: 2D & 3D Bounding Box Annotation (Object of Interest)
* **Objective:** Identify every object of interest (`Vehicle_Car`, `Vehicle_Truck`, `Pedestrian`, `Cyclist_TwoWheeler`, `Traffic_Sign`) across image frames and LiDAR sequences, draw tight bounding boxes/cuboids, and verify class labels.
* **Team Execution & QA Checkpoints:**
  * **Drawing Bounding Boxes:** Annotators draw tight 2D bounding boxes and 3D cuboids around the outermost visible edges of each object of interest without clipping object boundaries or leaving excessive background padding (>5 px / >5 cm tolerance).
  * **Object Label & Attribute Verification:** Annotators and QA reviewers check that every drawn bounding box carries the exact class label, occlusion state (`None`, `Partial <50%`, `Heavy >50%`), and truncation tag.
  * **Missed Object & False Positive Checks:** QA auditors inspect every frame to ensure no valid objects of interest are left unlabeled (False Negatives) and no background reflections/shadows are boxed (False Positives).
  * **Multi-Frame Tracking Consistency:** Verify that each annotated object keeps a consistent Track ID across sequential video/LiDAR frames.

### B. LLM & RLHF Label Checking and Response Evaluation
* **Objective:** Check and validate model-generated labels, prompt-response pairs, and safety classifications to train and fine-tune Large Language Models (LLMs).
* **Team Execution & QA Checkpoints:**
  * **LLM Label & Intent Verification:** Reviewers check whether the assigned topic, intent, sentiment, or safety label accurately matches the user prompt and model output.
  * **Pairwise Response Ranking:** Annotators compare Response A vs. Response B across instruction adherence, factual grounding, safety compliance, and conciseness.
  * **Hallucination & Policy Audit:** QA checks every preferred response claim-by-claim against source context to flag factual hallucinations, policy violations, or formatting errors.

### C. GIS Point-of-Interest (POI) & Mapping Verification
* **Objective:** Validate business existence, rooftop coordinates, category labels, and operating status against ground-truth sources.
* **Decision Rules:**
  * `Verified_Active`: Business name, category label, and rooftop pin match authoritative sources within a 15-meter tolerance.
  * `Pin_Adjusted`: Active business confirmed, but coordinate pin falls on road centerlines or adjacent parcels instead of the primary building rooftop.
  * `Closed_Relocated`: Permanent closure or relocation confirmed via official storefront imagery or municipal records.
  * `Duplicate_Merged`: Multiple listings represent the exact same entity at the same physical coordinate.

---

## 2. Quality Assurance (QA) & Calibration Framework

| Defect Code | Workflow | Severity | Root Cause & Corrective Action |
| :--- | :--- | :--- | :--- |
| `Loose_Or_Clipped_BBox` | 2D/3D Bounding Box | Major | Zoom-level enforcement and refresher coaching on tight bounding box edges around objects of interest |
| `Missed_Object_Of_Interest` | 2D/3D Bounding Box | Critical | Grid-scan frame checklist before submission to eliminate unlabeled objects |
| `Incorrect_Object_Or_LLM_Label` | BBox & LLM Labeling | Critical | Weekly label taxonomy calibration and dual-review on ambiguous edge cases |
| `Hallucination_Overlooked` | LLM | Critical | Mandatory claim-by-claim source verification before approving LLM labels |
| `Rooftop_Pin_Offset` | GIS POI | Major | Refresher coaching |

### Key Quality Metrics Tracked
* **IoU (Intersection over Union) & Box Accuracy:** Measures how tightly annotators draw bounding boxes compared to QA gold-standard boxes.
* **First-Time Right (FTR %):** Percentage of annotated frames and LLM tasks passing initial QA audit without rework.

---

## 3. Multi-Pod Operations & SLA Governance (60+ Headcount Model)

* **Pod Structure:** 3 Delivery Pods (60-66 annotators + 3 Pod Lead + 5 QA SMEs per Pod).
* **Daily Cadence:**
  * **09:30 AM:** Daily standup reviewing prior-day SOP, Work Allocation, HC deployment, throughput, AHT variance, bounding box/label accuracy and rework backlog.
  * **02:00 PM:** Mid-day shrinkage & queue health check with Workforce Management (WFM).
  * **05:30 PM:** End-of-day MIS dashboard publication and client escalation closure log.
* **Weekly / Monthly Governance (WBR & MBR):** Root Cause Analysis (5 Why & Fishbone) on top defect drivers, Training Need Analysis (TNA), and calibration sign-off with client stakeholders.
