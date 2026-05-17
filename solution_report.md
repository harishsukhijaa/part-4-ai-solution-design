# AI Solution Design Report

**Name:** Harish Sukhija  
**Student ID:** bitsom_ba_2511153

## Task 1: Business Domain
**Healthcare**

## Task 2: Define the Business Problem
* **Problem:** Radiologists are overwhelmed with the high volume of chest X-rays, leading to fatigue, delayed diagnoses, and potential human error in detecting anomalies like Pneumonia or Lung Cancer.
* **Stakeholders:** Radiologists, Hospital Administration, Patients.
* **Current Manual Process:** Radiologists visually inspect each X-ray scan on a monitor, compare it with medical guidelines, and write a manual report. 
* **Limitations:** It is highly time-consuming (taking 5-10 minutes per scan). During peak hours or pandemics, the backlog grows massively, delaying critical treatments for severe patients.

## Task 3: Identify the AI Task Type
* **Task Type:** Image Classification
* **Justification:** We need to input an image (X-ray) and assign it a specific label (e.g., 'Normal' or 'Pneumonia'). Since the output is a discrete category based on visual patterns, Image Classification is the exact fit.

## Task 4: Data Requirement Plan
* **Type of Data:** Unstructured (Images) and Structured (Labels).
* **Input Features:** High-resolution digital Chest X-ray images (DICOM or JPEG format).
* **Target Variable:** Binary label (0 = Normal, 1 = Pneumonia).
* **Data Collection:** Sourced from hospital PACS (Picture Archiving and Communication Systems) databases, consisting of historical scans already verified by senior doctors.
* **Data Quality Risks:** Poor image lighting, incorrect angles, or mislabeled historical data could confuse the model.

## Task 5: Model Recommendation
* **Model:** Transfer Learning Model (based on a CNN architecture like ResNet50 or VGG16).
* **Justification:** Training a CNN from scratch on medical images requires millions of samples. By using Transfer Learning, we start with a model that already understands basic shapes and edges. We just fine-tune its final layers on our specific X-ray dataset, achieving high accuracy with less data and computing power.

## Task 6: Evaluation Plan
* **Technical Metrics:** - Recall (Sensitivity): Crucial in healthcare. We want to minimize False Negatives (sending a sick patient home).
  - Precision: To ensure we don't alarm too many healthy patients (False Positives).
* **Business Metrics:** Average reduction in turnaround time per scan and reduction in radiologist overtime hours.
* **Failure Cases:** Images with pacemakers or severe chest deformities might be misclassified.
* **Human Validation:** The AI will act as a 'first reader' or 'triage system'. All AI-flagged anomalous scans must be reviewed and confirmed by a human doctor before final diagnosis.

## Task 7: Responsible AI Considerations
* **Bias:** If the training data only contains X-rays from one demographic group, the model might perform poorly on patients of different ages or ethnicities.
* **Incorrect Predictions:** A False Negative could be fatal. 
* **Over-reliance:** Doctors might blindly trust the AI over time, losing their own diagnostic sharpness.
* **Privacy:** X-rays contain sensitive medical data. All images must be completely anonymized (removing names, IDs) before being fed to the AI.
* **Oversight:** Human-in-the-loop is mandatory. The AI is an assistant, not a replacement.

## Task 8: Final Solution Summary
* **Problem:** Overworked radiologists causing delayed X-ray diagnoses.
* **Proposed AI Solution:** A Transfer Learning CNN system to automatically pre-screen chest X-rays and highlight potential anomalies.
* **Required Data:** Historical, anonymized, and expert-labeled chest X-rays.
* **Model Recommendation:** CNN with Transfer Learning (e.g., ResNet50).
* **Expected Impact:** 40% reduction in reporting time, faster treatment for critical patients, and reduced doctor burnout.
* **Risks & Mitigation:** Risk of False Negatives and privacy breaches. Mitigated by enforcing strict human-in-the-loop protocols and robust data anonymization pipelines.