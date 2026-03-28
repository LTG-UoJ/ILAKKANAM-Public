# Tamil Question Evaluation Workflow

This repository contains a Tamil question dataset plus Jupyter notebooks for running AbacusAI-based model inference, evaluating the responses, inspecting incorrect answers, generating summary statistics, and producing visualizations.

## What This Repository Does

The workflow in this project is:

1. Start from `questions_for_model.json`.
2. Generate model answers with the AbacusAI notebooks.
3. Compare model outputs against reference answers with the evaluation notebooks.
4. Inspect error cases with the incorrect-answer notebooks.
5. Create summary statistics and charts with the reporting notebooks.

## Requirements

- Python 3.x
- Jupyter Notebook or JupyterLab
- `abacusai`
- `python-dotenv`
- `matplotlib`
- `numpy`

Install the main runtime dependencies used in the notebooks:

```bash
pip install abacusai python-dotenv matplotlib numpy
```

If you plan to run the AbacusAI notebooks, define:

```bash
ABACUS_API_KEY=your_api_key_here
```

## Folder Structure

```text
PUBLIC/
|-- LICENSE
|-- README.md
|-- questions_for_model.json
`-- notebooks/
    |-- DataStatistics.ipynb
    |-- Evaluation.ipynb
    |-- Evaluation-LinguisticCategory.ipynb
    |-- IncorrectAnswers.ipynb
    |-- IncorrectAnswers-Linguistics.ipynb
    |-- RunAbacusAI.ipynb
    |-- RunAbacusAI-LinguisticCategoryTagging.ipynb
    `-- VisualisationSpiderGraph.ipynb
```

## File Guide

`LICENSE`  
License file for the repository.

`README.md`  
Project overview, usage notes, and file descriptions.

`questions_for_model.json`  
Main input dataset containing Tamil questions, paper identifiers, and scores.

`notebooks/DataStatistics.ipynb`  
Builds question-level statistics and exports summary data such as JSON or CSV.

`notebooks/Evaluation.ipynb`  
Evaluates general model responses against reference data and writes evaluation outputs.

`notebooks/Evaluation-LinguisticCategory.ipynb`  
Evaluates model responses for the linguistic-category tagging workflow.

`notebooks/IncorrectAnswers.ipynb`  
Extracts and organizes incorrect cases from the general evaluation results.

`notebooks/IncorrectAnswers-Linguistics.ipynb`  
Extracts and organizes incorrect cases from the linguistic evaluation results.

`notebooks/RunAbacusAI.ipynb`  
Sends the main question set to AbacusAI and saves model responses.

`notebooks/RunAbacusAI-LinguisticCategoryTagging.ipynb`  
Runs AbacusAI for the linguistic-category tagging version of the task.

`notebooks/VisualisationSpiderGraph.ipynb`  
Generates spider/radar-style charts from evaluation outputs.

## Generated Output Directories

These folders are not currently tracked in the repository, but the notebooks create them when run:

- `model_responses/` for raw model outputs from `RunAbacusAI.ipynb`
- `model_linguistic_responses/` for raw outputs from the linguistic tagging run
- `evaluation_results/` for general evaluation results
- `evaluation_results_linguistics/` for linguistic-category evaluation results
- `incorrect_answers/` for filtered general error cases
- `incorrect_answers_linguistics/` for filtered linguistic error cases
- `visualizations/` for spider graph outputs

## Suggested Notebook Order

For the general workflow:

1. `notebooks/RunAbacusAI.ipynb`
2. `notebooks/Evaluation.ipynb`
3. `notebooks/IncorrectAnswers.ipynb`
4. `notebooks/DataStatistics.ipynb`
5. `notebooks/VisualisationSpiderGraph.ipynb`


For the linguistic-category workflow:

1. `notebooks/RunAbacusAI-LinguisticCategoryTagging.ipynb`
2. `notebooks/Evaluation-LinguisticCategory.ipynb`
3. `notebooks/IncorrectAnswers-Linguistics.ipynb`
4. `notebooks/DataStatistics.ipynb`
5. `notebooks/VisualisationSpiderGraph.ipynb`
