# 🚀 How Fast Is My Pipeline?

> Every build has a story. This project times it, saves it and charts it.

*Jenkins* + *MLflow* + *Python* + *Bash*

## 🗺️ The journey of one build

mermaid
flowchart LR
    A[⚙️ Jenkins job] -->|times the run| B[📄 build_times.csv]
    B --> C[🐍 log_to_mlflow.py]
    C --> D[📊 MLflow dashboard]


| Stage | What happens | Time |
|---|---|---|
| 🔨 Build | Simulated with sleep | 2–6 sec |
| 🚢 Deploy | Simulated with sleep | 2–5 sec |
| ⏱️ Total | Saved with the date | about 4–11 sec |

## 📁 Files


mlflow-ci-logs/
├── MLflow_CI_CD_Job     # build script
├── log_to_mlflow.py     # sends results to MLflow
├── .gitignore
└── README.md


## ▶️ Run it

bash
git clone <your-repo-url> ~/mlflow-ci-logs
cd ~/mlflow-ci-logs
python3 -m venv venv && . venv/bin/activate
pip install mlflow pandas
nohup mlflow ui --port 5000 > mlflow.log 2>&1 &
bash MLflow_CI_CD_Job
python3 log_to_mlflow.py


Open http://127.0.0.1:5000 and select *CI_CD_Optimization*.

## 📝 Notes

- With Jenkins, the CSV is copied over by hand before logging.
- Next step: run the logging script automatically from Jenkins.

## 👤 Author

*Farhad Ali Zahid*
[Connect with me on LinkedIn](https://www.linkedin.com/in/farhad-ali-zahid-99a846446)
# MLflow-Jenkins-build-tracker
