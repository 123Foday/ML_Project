# ML_Project

Concise collection of machine-learning notebooks and datasets used for experiments in anomaly detection and natural language processing.

## Repository Structure

- `Anomaly_Detection_ML/` — Notebooks and datasets for anomaly detection tasks
	- `cpu_dataset/` — EC2 CPU utilization time series, labels, and related notebooks
		- `ec2_cpu_utilization.csv`
		- `combined_labels.json`
		- `cpu_anomaly_detection_time_series.ipynb`
	- `healthcare_dataset/` — Healthcare dataset and an isolation-forest notebook
		- `healthcare.csv`
		- `Isolation Anamoly Detection.ipynb`

- `NLP_ML/` — Natural language processing experiments
	- `reviews.csv` — Raw review data used for classification and sentiment tasks
	- `nlp-in-python/` — Step-by-step NLP notebooks and `requirements.txt`
		- `0-Hello-World.ipynb` through `5-Text-Generation.ipynb`

## Prerequisites

- Python 3.8+ recommended
- Jupyter or JupyterLab to open and run the notebooks
- Create and activate a virtual environment:

```
python -m venv .venv
.\.venv\Scripts\activate
pip install --upgrade pip
```

- Install dependencies for the NLP notebooks:

```
pip install -r NLP_ML/nlp-in-python/requirements.txt
```

If other notebooks require additional packages, open the notebook and follow the imports (or ask me to generate a consolidated `requirements.txt`).

## How to run

1. Start Jupyter Lab or Notebook in the repository root:

```
jupyter lab
```

2. Open the notebook you want to run from the file browser:
	 - Example: `Anomaly_Detection_ML/cpu_dataset/cpu_anomaly_detection_time_series.ipynb`
	 - Example: `NLP_ML/nlp-in-python/3-Sentiment-Analysis.ipynb`

3. Follow the notebook cells; update dataset paths if you move files.

## Datasets

- `Anomaly_Detection_ML/cpu_dataset/` — EC2 CPU utilization time series with labels for anomaly detection experiments.
- `Anomaly_Detection_ML/healthcare_dataset/` — Healthcare records used for testing isolation-forest based anomaly detection.
- `NLP_ML/reviews.csv` — Text reviews used for sentiment analysis and topic modeling.

## Notes & Tips

- Notebooks are intended to be readable experiments rather than production pipelines.
- If a cell fails due to a missing package, install it into the active environment and re-run the kernel.
- Consider exporting final models/code into scripts if you want reproducible CLI runs.

## Contributing

Feel free to open issues or submit PRs. Suggested workflow:

1. Create a branch for your change
2. Add/modify notebooks or scripts
3. Run the notebooks and ensure any added dependencies are listed in a `requirements.txt`

## License & Contact

This repository contains experimental work — add a license file if you want to share it publicly. For questions or help, contact the repo owner.

