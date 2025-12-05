# **README**


## **Intro**
This is the repository for the second lab in the course ID2223 Scalabel Machine Learning and Deep Learning given by KTH, fall of 2025.


## **Collaborators**
Johannes Arenander and Elmira Mirzaee

## **Overview**
We fine-tuned **Llama-3.2-1B-Instruct** on the **FineTome-100K** conversational dataset and built two HuggingFace Spaces:

- **Main Chatbot:** https://huggingface.co/spaces/id2223-g22/Iris  
- **Side-by-Side Evaluation App:** https://huggingface.co/spaces/id2223-g22/Iris-Evaluation  

The evaluation app compares the **base model** and our **fine-tuned model (“Iris”)** using deterministic generation.

---

## **Why we switched from 3B → 1B**
We initially considered Llama-3B but switched to 1B because:

- 3B is too memory-heavy for CPU-only HuggingFace Spaces  
- 1B loads and evaluates significantly faster  
- FineTome-100K still provides strong improvements even for smaller models  

This made training, deployment, and real-time inference feasible.

---

## **What the fine-tuning should improve**
FineTome-100K contains curated, multi-turn conversational data.  
Based on this, the fine-tuned model is **expected** to improve at:

- instruction following  
- clarity and structure  
- multi-turn coherence  
- polite and aligned assistant behavior  
- less irrelevant or overly long output  
- safer, more context-aware responses  

These behaviors reflect the dataset’s conversational style.

---

## **Model-Centric Improvements**

### ✔️ Implemented  
- switched to a smaller, faster **1B** checkpoint  
- LoRA fine-tuning  
- correct Llama-3.1 chat template  
- deterministic decoding for fair comparison  
- **threaded streaming generation** using `TextIteratorStreamer` on CPU  
  - required on HF Spaces because generation must run in the background while tokens are streamed to the UI

### 🔧 Possible further improvements  
- tune learning rate, LoRA rank, batch size  
- train for more steps or epochs  

---

## **Data-Centric Improvements**

### ✔️ Implemented  
- converted FineTome-100K to standard HF `"role": ..., "content": ..."` format  
- trained **only on assistant responses** to provide clean supervision  

### 🔧 Possible further improvements  
- include more conversational datasets  
- add domain-specific data (math, coding, reasoning)  
- include longer or more complex dialogues  

---

## **Expected Outcome**
Given the dataset and training procedure, the fine-tuned model should show improvements in:

- helpfulness  
- coherence  
- instruction following  
- conversational alignment  

These expected differences can be inspected directly in the evaluation Space:  
https://huggingface.co/spaces/id2223-g22/Iris-Evaluation
