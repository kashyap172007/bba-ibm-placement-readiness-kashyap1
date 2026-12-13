# IBM SPSS Modeler — Step-by-step Node Guide
## Student Placement Readiness Prediction

**Submitted by:** Kashyap Senapati | **Roll No.:** 23441925057  
**Submitted to:** Robin Tyagi | **Course:** BBA 2nd Year

### Objective
Build a classification stream that predicts the simulated `Placement_Readiness` category (`Ready` or `Not_Ready`) from student-related indicators.

### Node 1 — Var. File (CSV Source)
**Purpose:** Imports the new dataset into Modeler.  
**Steps:** Drag Var. File from Sources; browse to `placement_readiness_dataset.csv`; confirm the first row is field names and comma is the delimiter; preview records.  
**Expected output:** The ten dataset fields appear in the source node.

### Node 2 — Type
**Purpose:** Defines each field's role and measurement level.  
**Steps:** Connect Type after the source; set `Placement_Readiness` to Target and Nominal; set all predictor fields to Input; set `Student_ID` to None/Record ID; set `Internship_Completed` to Flag/Nominal.  
**Expected output:** Modeler knows which field is to be predicted and which fields are predictors.

### Node 3 — Data Audit
**Purpose:** Checks data quality and summarizes distributions.  
**Steps:** Connect Data Audit after Type; include all fields; run the node; review missing values, unusual values, distributions and target class counts.  
**Expected output:** A data audit report. Record any observations in your final discussion.

### Node 4 — Partition
**Purpose:** Separates records into training and testing groups.  
**Steps:** Connect Partition after the audit/source preparation branch; set 70% training and 30% testing; set a fixed seed if available.  
**Expected output:** A partition indicator used by the model node to keep testing records separate from training.

### Node 5 — C5.0
**Purpose:** Builds a decision-tree classification model.  
**Steps:** Connect C5.0 after Partition; confirm `Placement_Readiness` is the target; exclude `Student_ID`; run the node.  
**Expected output:** A model nugget representing the fitted decision-tree model.

### Node 6 — Analysis
**Purpose:** Evaluates model predictions.  
**Steps:** Connect Analysis to the model nugget; run it; note the accuracy and other metrics actually displayed by your Modeler version.  
**Expected output:** An evaluation report. Use the values from your own run only.

### Optional Node 7 — Table
**Purpose:** Displays scored records.  
**Steps:** Connect Table to the model nugget and run it. Inspect the actual predicted class and confidence columns.  
**Expected output:** A table containing model predictions.

### Conclusion template
The project demonstrates how IBM SPSS Modeler can prepare data, define a target, audit records, partition data, build a C5.0 classification model and evaluate predictions. The final conclusion should mention the actual metrics and important model findings obtained from the student's own run. Since the dataset is synthetic, the results are educational and should not be used to make real placement decisions.

### Important
Take screenshots of your own IBM SPSS Modeler stream, Data Audit report, model nugget and Analysis output after running the project. The guide does not claim that a stream has already been executed in your local Modeler installation.
