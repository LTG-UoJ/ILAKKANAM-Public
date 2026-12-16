# ILAKKANAM Evaluation Workflow

Large Language Models (LLMs) have shown strong generalization across tasks in high-resource languages; however, their linguistic competence in low-resource and morphologically rich languages such as Tamil remains largely unexplored. Existing multilingual benchmarks often rely on translated English datasets, failing to capture the linguistic and cultural nuances of the target language. To address this gap, we introduce ILAKKANAM, the first Tamil-specific linguistic evaluation benchmark manually curated using 820 questions from Sri Lankan school-level Tamil subject examination papers. Each question is annotated by trained linguists under five linguistic categories and a factual knowledge category, spanning Grades 1–13 to ensure broad linguistic coverage. We evaluate both closed-source and open-source LLMs using a standardized evaluation framework.  Our results show that Gemini 2.5 achieves the highest overall performance, while open-source models lag behind, highlighting the gap in linguistic grounding. Category- and grade-wise analyses reveal that all models perform well on lower-grade questions but show a clear decline as linguistic complexity increases. Further, no strong correlation is observed between a model’s overall performance and its ability to identify linguistic categories, suggesting that performance may be driven by exposure rather than genuine understanding. The code and dataset used in this study are publicly available in our repository, where the dataset consists only of extracted examination questions to mitigate potential data leakage.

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
|-- LICENSE.md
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

## Citation

Paper: [From Phonemes to Meaning: Evaluating Large Language Models on Tamil](https://arxiv.org/abs/2511.12387)

```bibtex
@misc{varsha2025phonemesmeaningevaluatinglarge,
      title={From Phonemes to Meaning: Evaluating Large Language Models on Tamil},
      author={Jeyarajalingam Varsha and Menan Velayuthan and Sumirtha Karunakaran and Rasan Nivethiga and Kengatharaiyer Sarveswaran},
      year={2025},
      eprint={2511.12387},
      archivePrefix={arXiv},
      primaryClass={cs.CL},
      url={https://arxiv.org/abs/2511.12387},
}
```
