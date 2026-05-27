# AI-Powered E-Commerce Customer Experience Analytics

An end-to-end analytical pipeline that bridges traditional Exploratory Data Analysis (EDA) with modern Natural Language Processing (NLP) and Generative AI (LLMs). 

This project transforms thousands of unstructured customer reviews into structured, quantifiable data, and automatically generates an actionable executive summary for stakeholders.

## Business Objective
In today's e-commerce landscape, manually reading customer reviews is inefficient and prone to bias. The goal of this project is to automate the extraction of actionable insights from customer feedback. By identifying the root causes of negative sentiment, businesses can rapidly allocate resources to fix operational bottlenecks (e.g., faulty logistics, poor customer service, or product quality issues).

## Tech Stack & Architecture
* **Data Manipulation & Visualization:** `pandas`, `matplotlib`, `seaborn`
* **Natural Language Processing (NLP):** `transformers` (Hugging Face)
  * *Sentiment Analysis:* DistilBERT
  * *Zero-Shot Classification (Aspect Extraction):* facebook/bart-large-mnli
* **Generative AI (LLM):** `openai` (Python client)
  * *Model:* meta-llama/Meta-Llama-3-8B-Instruct
  * *API Routing:* Hugging Face Serverless Inference API (Free & Secure)

## Pipeline Overview

1. **Synthetic Data Generation (Mocking):** Automated generation of a realistic e-commerce dataset (`ecommerce_reviews.csv`) to simulate production environments without violating data privacy.
2. **Exploratory Data Analysis (EDA):** Statistical overview and time-series visualization to identify baseline trends in customer ratings.
3. **NLP Aspect Extraction:** Applying pre-trained Transformer models to classify review sentiment and categorize the specific root cause of negative feedback (Shipping, Quality, Sizing, Customer Service) without the need for manual labeling.
4. **LLM Executive Summary:** Aggregating the structured NLP outputs and prompting an advanced Large Language Model (Llama 3) via an OpenAI-compatible API to synthesize a data-driven, C-level executive summary.

## Key Findings (Sample Output)
The project successfully identifies that Customer Service and Product Quality account for the majority of friction points, prompting an automated recommendation for a QA audit and ticketing system improvements.

`Note: This project uses the Hugging Face Inference API to access Llama 3 for free. Generate a Fine-grained token on Hugging Face and export it to your environment.`
