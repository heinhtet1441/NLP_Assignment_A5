# A5 — Human Preference Optimization & LLM Evaluation
**Student:** HeinMinHtet

## Folder Structure
```
A5_Assignment/
├── A5_Complete.ipynb                  ← Main notebook (run this)
├── .env                               ← API keys (keep private!)
├── .gitignore                         ← Prevents .env from uploading to GitHub
├── requirements.txt                   ← Python libraries needed
├── assets/
│   ├── dpo_loss_curves.png            ← Generated after Task 2
│   └── evaluation_results.png        ← Generated after Task 4
├── exp_beta_01/                       ← Trained model (beta=0.1)
├── exp_beta_02/                       ← Trained model (beta=0.2)
├── exp_beta_03/                       ← Trained model (beta=0.3)
├── alpacaeval_step1_generations.csv   ← Generated after Task 4 Step 1
├── alpaca_eval_judged.csv             ← Generated after Task 4 Step 3
└── judge_prompts_for_manual_eval.csv  ← Generated after Task 4 Step 3
```

## How to Run

### 1. Install libraries
```bash
pip install -r requirements.txt
```

### 2. Open notebook
```bash
jupyter notebook A5_Complete.ipynb
```

### 3. Run cells top to bottom

## Hugging Face Model
After Task 3, model will be at:
https://huggingface.co/HeinMinHtet/qwen2.5-1.5b-dpo-truthy
