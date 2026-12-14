# AI-2: Prompt Engineering
## Internship Experiment Report

**Internship Organization:** Valentius Kryptix  
**Task:** AI-2 – Prompt Engineering  
**Model Used:** Gemini 4 Hydrogen  
**Platform:** Google AI Studio  
**Submission Date:** 14 December 2026

---

# 1. Introduction

Prompt engineering is the process of designing and improving instructions given to Large Language Models (LLMs) to obtain accurate, relevant, and structured responses.

This assignment explores three prompt engineering techniques:

1. Zero-shot vs Few-shot Prompting
2. Chain-of-Thought Prompting
3. Structured Output Prompting

All experiments were conducted using Gemini 4 Hydrogen through Google AI Studio. The same model was used throughout the experiments to maintain consistency.

# 2. Experiment 1: Zero-shot vs Few-shot Prompting

## 2.1 Objective

To compare zero-shot and few-shot prompting by evaluating how effectively the model classifies customer reviews into Positive, Negative, and Neutral categories.

## 2.2 Model and Task

- **Model:** Gemini 4 Hydrogen
- **Platform:** Google AI Studio
- **Task:** Customer Review Sentiment Classification
- **Test Cases:** 10

## 2.3 Zero-shot Prompt

```text
You are a customer review sentiment classifier.

Classify the following review into exactly one category:

- Positive: Expresses satisfaction or appreciation.
- Negative: Expresses dissatisfaction or criticism.
- Neutral: Provides factual information without clear positive or negative sentiment.

Return only one category name. Do not provide explanations.
```

## 2.4 Few-shot Prompt

```text
# EXPERIMENT 1: FEW-SHOT PROMPTING

Model: Gemini 4 Hydrogen
Task: Customer Review Sentiment Classification

Role:
You are a customer review sentiment classification assistant.

Task:
Classify the sentiment of the given customer review into exactly one of these categories:
1. Positive
2. Negative
3. Neutral

Classification Rules:
- Positive: The review expresses satisfaction, happiness, or appreciation.
- Negative: The review expresses dissatisfaction, disappointment, or criticism.
- Neutral: The review provides factual information without expressing a clear positive or negative opinion.

Examples:
Example 1:
Review: "The product is amazing. I absolutely love it."
Sentiment: Positive

Example 2:
Review: "The product stopped working after two days."
Sentiment: Negative

Example 3:
Review: "The package arrived yesterday."
Sentiment: Neutral

Example 4:
Review: "Excellent customer support. I am very satisfied."
Sentiment: Positive

Example 5:
Review: "The service was disappointing and the staff were rude."
Sentiment: Negative

Output Requirements:
1. Return only one category name.
2. Do not provide explanations.
3. Do not include additional text.

Input:
Review: "The delivery was late, but the product quality is excellent."
```

## 2.5 Test Cases and Results

| Test | Customer Review (Summary) | Zero-shot | Few-shot |
|---|---|---|---|
| 1 | Late delivery, excellent product quality | Positive | Positive |
| 2 | Loves product, works perfectly | Positive | Positive |
| 3 | Product stopped working after two days | Negative | Negative |
| 4 | Package arrived yesterday | Neutral | Neutral |
| 5 | Excellent customer support, issue resolved quickly | Negative | Positive |
| 6 | Disappointing service and rude staff | Negative | Negative |
| 7 | Laptop has 16GB RAM and 512GB storage | Neutral | Neutral |
| 8 | Extremely satisfied with purchase | Positive | Positive |
| 9 | Battery drains quickly and screen freezes | Negative | Negative |
| 10 | Order contains two notebooks and one pen | Neutral | Neutral |

## 2.6 Accuracy Comparison

| Prompting Technique | Correct Predictions | Accuracy |
|---|---:|---:|
| Zero-shot | 8/10 | 80% |
| Few-shot | 10/10 | 100% |

Accuracy was calculated by comparing the model's predictions against the expected sentiment labels for the ten test cases.

## 2.7 Analysis

The zero-shot prompt classified most reviews correctly but misclassified the customer support review in Test 5.

The few-shot prompt included examples of Positive, Negative, and Neutral reviews. It correctly classified all ten test cases.

The examples helped the model understand the expected classification pattern and achieved higher accuracy in this particular test set.

## 2.8 Conclusion

Few-shot prompting performed better than zero-shot prompting in this experiment. Providing examples helped the model classify customer reviews more accurately.

---

# 3. Experiment 2: Chain-of-Thought Prompting

## 3.1 Objective

To compare direct prompting with Chain-of-Thought prompting and evaluate their ability to solve multi-step mathematical problems.

## 3.2 Model and Task

- **Model:** Gemini 4 Hydrogen
- **Platform:** Google AI Studio
- **Task:** Mathematical Problem Solving
- **Test Cases:** 10

## 3.3 Direct Prompt

The direct prompt instructed Gemini to solve the given mathematical problems and return only the final numerical answers without explanations.

The exact prompt is available in `Experiment-2/direct-prompt.txt`.

## 3.4 Chain-of-Thought Prompt

The Chain-of-Thought prompt instructed Gemini to show the provided information, relevant formula or operation, essential calculation steps, and final answer.

The exact prompt is available in `Experiment-2/cot-prompt.txt`.

## 3.5 Direct Prompt – Actual Output

The following is the actual output returned by Gemini:

```text
1. 165
2. 60
3. 82.5
4. 720
5. 3
6. 150
7. 1800
8. 96
9. 100
10. 10
```

**Correct Answers:** 10/10

## 3.6 Chain-of-Thought Prompt – Actual Output

Gemini generated detailed responses for all ten mathematical problems.

The responses included:

- Information provided in each problem.
- Relevant formulas and mathematical operations.
- Intermediate calculations.
- Final answers.

The complete recorded response is available in `Experiment-2/results.txt`.

**Correct Answers:** 10/10

## 3.7 Accuracy Comparison

| Metric | Direct Prompt | Chain-of-Thought |
|---|---:|---:|
| Correct Answers | 10/10 | 10/10 |
| Accuracy | 100% | 100% |
| Calculation Steps | Not provided | Provided |
| Output Style | Final answers only | Detailed calculations |

## 3.8 Analysis

Both prompting techniques correctly solved all ten mathematical problems.

The direct prompt produced concise numerical answers, making the output easy to read.

The Chain-of-Thought prompt produced detailed calculations and intermediate steps. This made the answers easier to inspect and verify.

Although both techniques achieved the same accuracy in this experiment, Chain-of-Thought prompting provided greater visibility into the calculations.

## 3.9 Conclusion

Both direct prompting and Chain-of-Thought prompting achieved 100% accuracy in the tested problems.

Chain-of-Thought prompting was more useful for understanding and verifying the calculations, while direct prompting was more suitable when only final answers were required.

---

# 4. Experiment 3: Structured Output Prompting (JSON)

## 4.1 Objective

To evaluate whether the model can consistently generate structured JSON responses that follow a predefined schema.

## 4.2 Model and Task

- **Model:** Gemini 4 Hydrogen
- **Platform:** Google AI Studio
- **Task:** Customer Review Sentiment Classification
- **Test Cases:** 10

## 4.3 Defined JSON Schema

Each response was required to contain the following four fields:

```json
{
  "review": "Original customer review",
  "sentiment": "Positive, Negative, or Neutral",
  "confidence": 0.95,
  "reason": "A short explanation of the classification."
}
```

### Field Description

| Field | Data Type | Description |
|---|---|---|
| review | String | Original customer review |
| sentiment | String | Positive, Negative, or Neutral |
| confidence | Number | Confidence value between 0 and 1 |
| reason | String | Short explanation for the classification |

## 4.4 Prompt Used

The prompt defined the required JSON structure and instructed the model to:

1. Classify each customer review into Positive, Negative, or Neutral.
2. Return exactly one JSON object.
3. Include all four required fields.
4. Use the specified data types.
5. Keep the confidence value between 0 and 1.
6. Return valid JSON without Markdown code fences or additional explanations.

The complete prompt is available in `Experiment-3/json-prompt.txt`.

## 4.5 Actual Model Outputs

All ten actual Gemini JSON responses were recorded during the experiment.

Each response contained the four required fields:

- review
- sentiment
- confidence
- reason

The complete original JSON responses are available in `Experiment-3/results.txt`.

## 4.6 Validation Results

The ten responses were manually checked against the defined schema.

| Test | All Required Fields Present | Correct Data Types | Confidence Between 0 and 1 |
|------|-----------------------------|--------------------|----------------------------|
| 1    | Yes                         | Yes                | Yes                        |
| 2    | Yes                         | Yes                | Yes                        |
| 3    | Yes                         | Yes                | Yes                        |
| 4    | Yes                         | Yes                | Yes                        |
| 5    | Yes                         | Yes                | Yes                        |
| 6    | Yes                         | Yes                | Yes                        |
| 7    | Yes                         | Yes                | Yes                        |
| 8    | Yes                         | Yes                | Yes                        |
| 9    | Yes                         | Yes                | Yes                        |
| 10   | Yes                         | Yes                | Yes                        |

**Manual Schema Validation Success Rate: 10/10 (100%).**

Note: This result is based on manual inspection. An independent JSON parser was not used to verify machine-level parsing.

## 4.7 Analysis

The model generated responses containing all four required fields across the ten test cases.

The sentiment field used the specified categories, and the confidence field contained numerical values between 0 and 1.

One interesting result occurred in Test 10, where the review expressed both positive and negative opinions. The model classified it as Neutral with a confidence value of 0.60 and explained that the review contained mixed sentiment.

This demonstrates that structured prompts can help produce consistent, machine-readable response formats. However, the mixed-sentiment classification also shows that some cases may require more specific classification rules.

## 4.8 Conclusion

The structured output prompt successfully generated responses that manually matched the predefined JSON schema in all ten test cases.

Clearly defining the required fields, data types, and output restrictions helped maintain a consistent response format.

---

# 5. Overall Comparison of Experiments

| Experiment | Technique | Main Observation |
|---|---|---|
| Experiment 1 | Zero-shot vs Few-shot | Few-shot achieved higher accuracy in the tested cases. |
| Experiment 2 | Direct vs Chain-of-Thought | Both achieved 100% accuracy, but CoT provided calculation steps. |
| Experiment 3 | Structured Output | All ten outputs passed manual schema inspection. |

# 6. Key Learnings

Through these experiments, I learned:

1. **Zero-shot Prompting:** A model can perform a task using instructions alone, without examples.
2. **Few-shot Prompting:** Providing examples can help the model understand the expected response pattern.
3. **Chain-of-Thought Prompting:** Asking for intermediate calculations can make mathematical answers easier to inspect and verify.
4. **Structured Output Prompting:** Defining a clear schema helps the model generate consistent JSON responses.
5. **Prompt Clarity:** Specific instructions and output restrictions are important for obtaining predictable results.
6. **Evaluation:** Comparing actual outputs against expected results helps identify the strengths and limitations of different prompting techniques.

# 7. Limitations

- The experiments were conducted using a limited set of ten test cases each.
- Results may vary with different prompts, inputs, or models.
- Some sentiment classifications, particularly mixed reviews, can be subjective.
- JSON outputs were manually inspected rather than independently validated using a JSON parser.
- All experiments were conducted manually through Google AI Studio; API-based replication was not performed.

# 8. Final Conclusion

This assignment provided practical experience with three important prompt engineering techniques: few-shot prompting, Chain-of-Thought prompting, and structured output prompting.

The experiments demonstrated that prompt design can influence the accuracy, clarity, and structure of model responses.

Few-shot prompting achieved higher accuracy than zero-shot prompting in the sentiment classification experiment. Chain-of-Thought prompting provided more detailed calculations, even though both approaches achieved the same accuracy in the mathematical experiment. Structured output prompting generated consistent JSON responses that matched the defined schema during manual inspection.

Overall, these experiments improved my understanding of how to design, test, evaluate, and refine prompts for Large Language Models.

---

**End of Report**