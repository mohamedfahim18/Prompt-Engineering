# Prompt Engineering

A hands-on exploration of prompt engineering techniques using **Google Gemini 4 Hydrogen** as part of the AI-2 Internship Task at **Valentius Kryptix**.

## About the Project

This project explores how different prompting techniques influence the quality, accuracy, and structure of AI-generated responses through three practical experiments.

## Experiments

### Experiment 1: Zero-Shot vs Few-Shot Prompting
- **Task:** Customer Review Sentiment Classification.
- Compared zero-shot and few-shot prompting.
- Classified reviews into Positive, Negative, and Neutral categories.
- Evaluated the results using 10 test cases.
- Recorded accuracy: Zero-shot – 90%, Few-shot – 100%.

### Experiment 2: Chain-of-Thought Prompting
- **Task:** Mathematical Problem Solving.
- Compared direct prompting with Chain-of-Thought (CoT) prompting.
- Evaluated the accuracy and quality of responses across 10 problems.
- Both approaches achieved 100% accuracy.
- CoT provided detailed calculation steps.

### Experiment 3: Structured Output (JSON)
- **Task:** Customer Review Sentiment Classification.
- Generated structured JSON responses.
- Defined and evaluated a JSON schema with four fields:
  - `review`
  - `sentiment`
  - `confidence`
  - `reason`
- Manually validated 10 model responses.
- Validation success rate: 100%.

## Technologies Used

- Google AI Studio
- Gemini 4 Hydrogen
- Prompt Engineering
- Markdown
- JSON

## Project Structure

```text
Prompt-Engineering/
│
├── Experiment-1/
│   ├── zero-shot.txt
│   ├── few-shot.txt
│   └── results.txt
│
├── Experiment-2/
│   ├── direct-prompt.txt
│   ├── cot-prompt.txt
│   └── results.txt
│
├── Experiment-3/
│   ├── json-prompt.txt
│   └── results.txt
│
└── Final-Report.md
```

## Key Learnings

- Understanding zero-shot and few-shot prompting.
- Exploring Chain-of-Thought prompting for multi-step problems.
- Generating structured JSON responses using prompts.
- Comparing model outputs and evaluating accuracy.
- Understanding the importance of prompt design in influencing AI responses.

## Note

All experiments were conducted manually using Google AI Studio. JSON responses were validated manually. API-based implementation was not performed.

## Author

**Mohamed Fahim U**

B.Tech – Information Technology  
St. Joseph's Institute of Technology

---

*AI-2 Prompt Engineering Internship Task | Valentius Kryptix | 2026*
