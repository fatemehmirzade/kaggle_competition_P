# Kaggle Competition Project

This repository contain the code, inputs and outputs for extracting annotations from scientific papers using [DocETL](https://github.com/ucbepic/docetl). We ran two setups on the same input: a baseline pipeline and a per field extraction pipeline.

## Baseline

The baseline is the DocETL pipeline from the CompOmics text mining project ([`ncems-compliance` branch](https://github.com/CompOmics/textmining/tree/ncems-compliance)). 

- **Input:** the abstract and methods text files in [`Inputs/ABS_Meth_Only`](https://github.com/fatemehmirzade/kaggle_competition_P/tree/main/Inputs/ABS_Meth_Only)
- **Outputs:** [`Baseline/Outputs`](https://github.com/fatemehmirzade/kaggle_competition_P/tree/main/Baseline/Outputs)

## Per field extraction

In the per field setup, each run extracts only one or two annotation types instead of all of them at once. 

- **Input:** the same abstract and methods text files in [`Inputs/ABS_Meth_Only`](https://github.com/fatemehmirzade/kaggle_competition_P/tree/main/Inputs/ABS_Meth_Only), so the comparison with the baseline is fair.
- **Code and prompts:** [`per_field_extraction/Pipeline`](https://github.com/fatemehmirzade/kaggle_competition_P/tree/main/per_field_extraction/Pipeline)
- **Outputs:** [`per_field_extraction/Outputs`](https://github.com/fatemehmirzade/kaggle_competition_P/tree/main/per_field_extraction/Outputs), organized by agent (`BiologicalAgent`, `ExperimentalDesignAgent`, `TechnicalAgent`) and `per_group`

## LLM as a judge

[`LLm_as_judge.py`](https://github.com/fatemehmirzade/kaggle_competition_P/blob/main/LLm_as_judge.py) is an evaluation step. If you provide the input text of the pipeline together with the SDRF files, the judge evaluates the extracted values. 


## Repository structure

```
Inputs/
  ABS_Meth_Only/          #abstract + methods text files (input for both runs)
  Full_text_files/        #full text
Baseline/
  Outputs/                #baseline DocETL outputs
per_field_extraction/
  Pipeline/               #per field code and prompts
  Outputs/                #per field outputs
LLm_as_judge.py           #judge for evaluating pipeline outputs
```
