# MLOPs-Production-Ready-Deep-Learning-Project

## Project template structure

```
MLOPs-Production-Ready-Deep-Learning-Project/
├── dvc.yaml
├── LICENSE
├── params.yaml
├── README.md
├── requirements.txt
├── setup.py
├── template.py
├── config/
│   └── config.yaml
├── logs/
├── research/
│   ├── 01_data_ingestion.ipynb
│   └── trials.ipynb
├── src/
│   └── cnnClassifier/
│       ├── __init__.py
│       ├── components/
│       │   ├── __init__.py
│       │   ├── data_ingestion.py
│       │   ├── prepare_base_model.py
│       │   ├── model_trainer.py
│       │   └── evaluation.py
│       ├── config/
│       │   └── configuration.py
│       ├── constants/
│       ├── entity/
│       │   └── config_entity.py
│       ├── pipeline/
│       │   ├── stage_01_data_ingestion.py
│       │   ├── stage_02_prepare_base_model.py
│       │   ├── stage_03_model_trainer.py
│       │   ├── stage_04_evaluation.py
│       │   └── predict.py
│       └── utils/
│           └── common.py
└── templates/
    └── index.html
```