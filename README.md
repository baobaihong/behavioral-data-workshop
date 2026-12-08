# Behavioral Data Analysis Workshop

Materials for the workshop: from raw behavioral logs to an answer to a research question, following the 8 steps of data modelling.

## What is in here

```
behavioral-data-workshop/
├── coauthor_data/
│   ├── events/              # 93 writing sessions, one JSON file each
│   ├── arg_meta.csv         # essays: information about each session
│   ├── cre_meta.csv         # stories: information about each session
│   ├── arg_perc.csv         # essays: survey answers
│   └── cre_perc.csv         # stories: survey answers
├── requirements.txt
└── workshop_student.ipynb   # your notebook
```

## Set up in VS Code

You need Python 3.11 or newer, Git, and VS Code with the **Python** and **Jupyter** extensions from Microsoft.

1. **Clone the repository.** Command Palette (`Ctrl+Shift+P`, on macOS `Cmd+Shift+P`) → **Git: Clone** → paste `https://github.com/baobaihong/behavioral-data-workshop.git` → choose a folder → **Open**.
2. **Create a virtual environment.** Command Palette → **Python: Create Environment** → **Venv** → pick Python 3.11 or newer → tick `requirements.txt`.
3. **Choose the kernel.** Open `workshop_student.ipynb` → **Select Kernel** (top right) → **Python Environments** → `.venv`.
4. **Check.** Run the first code cell with `Shift+Enter`. No error means you are ready.

The same in a terminal:

```bash
git clone https://github.com/baobaihong/behavioral-data-workshop.git
cd behavioral-data-workshop
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Data

A subset of the CoAuthor dataset (Lee, Liang & Yang, CHI 2022): 93 sessions by 8 writers. See https://coauthor.stanford.edu for the full dataset.
