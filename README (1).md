# Student Placement Readiness Prediction (IBM SPSS Modeler)

**Course:** BBA 2nd Year — IBM SPSS Modeler  
**Submitted by:** Kashyap Senapati  
**Roll No.:** 23441925057  
**Submitted to:** Robin Tyagi

## Project overview
This project uses a newly generated, fully synthetic dataset to classify whether a student is `Ready` or `Not_Ready` for placement preparation, based on academic, aptitude, communication, technical, internship, project and backlog indicators.

> **Important:** The dataset is synthetic and created specifically for this project. It does not contain real student records and must not be presented as actual institutional data. The target is generated using a transparent simulated scoring rule; results are for learning/demo purposes only, not real hiring decisions.

## Repository contents
- `data/placement_readiness_dataset.csv` — 1,200 synthetic records.
- `data/data_dictionary.csv` — field descriptions and measurement guidance.
- `docs/problem_statement.pdf` — printable project problem statement.
- `docs/ibm_modeler_node_guide.pdf` — node-by-node workflow guide.
- `docs/ibm_modeler_node_guide.md` — editable guide.
- `stream/stream_build_specification.md` — exact stream layout and settings to recreate in IBM SPSS Modeler.
- `docs/dataset_profile.txt` — quick dataset summary.

## Problem statement
Educational institutions and students need a structured way to identify areas that may require additional placement preparation. The project explores whether academic performance, attendance, aptitude, communication, technical skills, internship experience, project work and backlogs can be used to classify a student's simulated placement-readiness category.

## Suggested IBM SPSS Modeler stream
`Var. File (CSV) → Type → Data Audit → Partition → C5.0 → Analysis`

Connect the generated C5.0 model nugget to an Analysis node and optionally a Table node. Exact node labels and property tabs can vary slightly by Modeler version.

## How to use
1. Extract this ZIP.
2. Open IBM SPSS Modeler and create a new stream.
3. Add a **Var. File** source node and select `data/placement_readiness_dataset.csv`.
4. Set `Placement_Readiness` as the Target; set the remaining predictors as Input. Set `Student_ID` to None (or Record ID if your version offers that role).
5. Run a Data Audit node to inspect distributions and missing values.
6. Add a Partition node (70% training / 30% testing).
7. Add a C5.0 node and build the classification model.
8. Connect the model nugget to an Analysis node to inspect model performance. Add a Table node if you want to view predictions.
9. Save the finished stream from IBM SPSS Modeler as `stream/placement_readiness_modeler.str`.
10. Take genuine screenshots of your completed stream and outputs and add them to the repository if your instructor expects evidence.

## Important note about the `.str` file
The ZIP includes a precise build specification, not a fabricated `.str` file. IBM SPSS Modeler creates its native `.str` stream when you build and save the flow in the application. Open the supplied dataset, follow the stream specification, then use **File → Save Stream As** and save it as `placement_readiness_modeler.str` in the `stream` folder. A genuine native stream must be saved and checked in your installed Modeler version.

## Dataset snapshot
- Records: 1,200
- Fields: 10
- Target: `Placement_Readiness`
- Classes: `Ready`, `Not_Ready`
- Data source: synthetic, generated with a fixed random seed for reproducibility.

## GitHub upload
Create a new public or private repository with a distinct name, for example `bba-ibm-placement-readiness-kashyap`. Upload the extracted folder contents (not just the ZIP). Copy the repository URL for your own submission form. Team members should create their own repositories/links if required by the class instruction.

## Academic integrity
This is a ready-to-build project package. You must run the stream in your own IBM SPSS Modeler installation, save the native `.str`, and report the actual evaluation output produced by your run. Do not invent accuracy or claim that a screenshot shows a run that you did not perform.
