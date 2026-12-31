# Digital Controller Logic Specification

**VLSI Design Internship – Project-Based Learning**  
**Task 01: Specify Logic**

## 1. Project Overview

This project involves specifying and validating the Boolean logic of a simulated digital controller using the supplied practice dataset.

The objective is to derive the Boolean expression, generate the complete truth table, and verify the logic using the provided test cases.

## 2. Tools Used

- LibreOffice Calc – Data analysis, Boolean calculations, truth table generation and validation.
- GitHub – Project documentation and file submission.

## 3. Boolean Logic

The derived Boolean expression is:

### Boolean Expression

$$
Y = \overline{reset} \cdot enable \cdot input\_a \cdot input\_b
$$

The output is HIGH only when reset is LOW and all the other three inputs are HIGH.

## 4. Project Workflow

1. Examined the supplied practice dataset.
2. Derived the Boolean expression.
3. Generated the 16-row truth table.
4. Calculated and compared outputs for all 16 original test cases.
5. Performed normal, missing-input and invalid-input validation.
6. Recorded validation results and supporting screenshots.

## 5. Validation Summary

| Validation | Result |
|---|---|
| Original dataset | 16/16 matched |
| Normal input | PASS |
| Missing input | PASS |
| Invalid input | PASS |

## 6. Assumptions

- Reset is active-HIGH.
- Enable is active-HIGH.
- All inputs are binary (0 or 1).
- Missing and invalid input records are rejected.
- The specified expression represents combinational logic.

## 7. Limitations

- Clock frequency and active clock edge are not specified.
- Synchronous or asynchronous reset behaviour is not specified.
- Verification was performed using spreadsheet-based calculations.
- HDL simulation and hardware implementation were not performed.

## 8. Project Structure

- `01_Input` – Original practice dataset and reference files.
- `02_Working` – Working spreadsheets and validation results.
- `03_Output` – Truth table and final report.
- `04_Evidence` – Screenshots supporting the validation results.
