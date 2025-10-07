# 🧩 Team Decoder — Bengali MCQ Answering with Qwen3-14B

## 🧠 Overview
Team Decoder is a Natural Language Processing (NLP) project that applies **large language models (LLMs)** to **multiple-choice question answering** in **Bengali**.  
The model is based on **Qwen3-14B**, optimized using **Unsloth** for efficient fine-tuning and 4-bit inference.

## 📂 Repository Structure

├── team-decoder.ipynb   # Main notebook with model loading, preprocessing, and prediction
├── train.csv            # Training dataset with questions, options, and answers
├── test.csv             # Test dataset without answers
└── README.md            # Project documentation

## 📊 Dataset
- **Language:** Bengali  
- **Task:** Multiple-choice question answering  
- **Columns:**
  - `id` – Unique identifier for each sample  
  - `question` – The text of the question  
  - `options` – List of answer options (A, B, C, D)  
  - `answer` – Correct label (only in `train.csv`)

## ⚙️ Dependencies
Install the required packages:
```bash
pip install unsloth bitsandbytes accelerate xformers==0.0.29.post3 peft trl triton cut_cross_entropy
pip install sentencepiece protobuf "datasets>=3.4.1" huggingface_hub hf_transfer
````

## 🚀 Usage

1. Open `team-decoder.ipynb` in Jupyter or Google Colab.

2. Run all cells to:

   * Load the **Qwen3-14B** model via Unsloth
   * Preprocess the Bengali MCQ data
   * Predict the correct answer for each test question

3. The notebook outputs predictions for submission or evaluation.

## 🧩 Model

* **Base Model:** Qwen3-14B (by Alibaba Cloud)
* **Framework:** Unsloth (optimized for 4-bit quantization)
* **Sequence Length:** 2048
* **Objective:** Classify the correct answer among 4 options

## 🧠 Example

Input:

```json
{
  "question": "50 kg ভরের কোনো বস্তুর ভরবেগ 200 kgms-1 হলে বস্তুর বেগ কত?",
  "options": ["200 J", "300 J", "400 J", "500 J"]
}
```

Output:

```
Correct answer: "400 J"
```

## 📈 Future Improvements

* Integrate evaluation metrics (accuracy, F1-score)
* Fine-tune on additional Bengali datasets
* Add support for multilingual QA tasks
* Deploy as a REST API using FastAPI

## 🧑‍💻 Author

Developed by **Team Decoder**
For educational and research purposes.

