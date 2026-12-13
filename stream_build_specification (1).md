# IBM SPSS Modeler stream build specification

## Stream name
`placement_readiness_modeler`

## Node sequence
`Var. File → Type → Data Audit → Partition → C5.0 → Analysis`

Optional second branch: connect the generated model nugget to a Table node to inspect predicted class and confidence.

## 1. Var. File (Sources)
- Browse to `data/placement_readiness_dataset.csv`.
- File type: Delimited / CSV.
- First row contains field names.
- Confirm comma delimiter and that text fields are read as strings.

## 2. Type (Field Ops)
Set roles:
- `Placement_Readiness`: Target; measurement Nominal.
- `Student_ID`: None (or Record ID, depending on the installed version).
- All other fields: Input.
Measurement levels:
- `Internship_Completed`: Flag or Nominal.
- `Placement_Readiness`: Nominal.
- Numeric scores and counts: Continuous (counts may be set to Continuous).
- Ensure the target has the two values `Ready` and `Not_Ready`.

## 3. Data Audit (Output)
- Connect after Type.
- Keep all fields selected.
- Run and inspect distributions, missing values, outliers and target balance.
- The supplied dataset is generated without missing values, but verify this in the report.

## 4. Partition (Record Ops)
- Connect after Data Audit (or directly after Type if your Modeler version does not permit the audit output to feed the modeling branch).
- Training: 70%.
- Testing: 30%.
- Use a fixed/random seed if the node exposes that option, so repeat runs are easier to compare.
- Ensure partitioning occurs before model training and the partition field is used by the modeling node.

## 5. C5.0 (Modeling)
- Connect after Partition.
- Target: `Placement_Readiness`.
- Inputs: all predictors, excluding `Student_ID`.
- Build the model using the default settings initially.
- Run the node; Modeler creates a model nugget.

## 6. Analysis (Output)
- Connect the model nugget to Analysis.
- Run Analysis and record the actual accuracy and class-wise results shown by your version.
- Do not copy example values from another dataset or report a guessed accuracy.

## 7. Table (optional Output)
- Connect the model nugget to a Table node.
- Run it to inspect actual records, predicted class and confidence fields created by the model nugget.

## Save native stream
After the stream is built and tested, use **File → Save Stream As** and save:
`stream/placement_readiness_modeler.str`

The native `.str` file is produced by IBM SPSS Modeler itself. This text file is a reproducible construction plan and is not a substitute for the saved native stream.

## Stream diagram (logical)
```text
[Var. File: CSV]
       |
     [Type]
       |
  [Data Audit]
       |
  [Partition 70/30]
       |
     [C5.0]
       |
   [Model Nugget]
      /       \
[Analysis]  [Table - optional]
```

## Version note
Node names, tabs and available measurement-level labels can differ between IBM SPSS Modeler releases. If `Var. File` is not available, use the CSV/Delimited source node offered in your installation. Use the equivalent partition and C5.0 nodes available in your palette.
