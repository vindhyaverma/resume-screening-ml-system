# Resume Screening & Ranking System (ML + NLP)

## 📌 Project Overview
Hiring teams receive hundreds of resumes for a single job role.
Manually reviewing them is slow, inconsistent, and error-prone.

This project implements a **Machine Learning–based Resume Screening System**
that automatically analyzes resumes, compares them with a job description,
ranks candidates based on role fit, and highlights missing skills.

This project simulates how **Applicant Tracking Systems (ATS)** work in real
HR-tech and recruitment platforms.

---

## 🎯 Objective
The system aims to:
- Parse unstructured resume text
- Extract relevant skills using NLP
- Compare resumes with a job description
- Score and rank candidates automatically
- Identify missing or weak skills for each candidate

---

## 🧠 Approach & Methodology

### 1. Data Loading
- Resume text files are loaded from a structured folder
- Job description is read as a reference document

### 2. Text Preprocessing
- Lowercasing
- Removal of special characters
- Stopword removal using NLTK

### 3. Skill Extraction
- A predefined skill set is used
- Skills are extracted from resumes and job description using keyword matching

### 4. Resume–Job Matching
- TF-IDF vectorization converts text into numerical form
- Cosine similarity measures how closely each resume matches the job role

### 5. Candidate Ranking
- Resumes are ranked based on similarity scores
- Higher score = better job fit

### 6. Skill Gap Analysis
- Missing skills are identified for each candidate
- Helps recruiters understand training or rejection reasons

---

## 🛠 Technologies Used
- **Python**
- **Google Colab**
- **NLTK** – text preprocessing
- **Scikit-learn** – TF-IDF & cosine similarity
- **Pandas** – data handling
- **NLP techniques**

---

## 📊 Output
The final output includes:
- Ranked list of candidates
- Resume similarity scores
- Matched skills per candidate
- Missing skills per candidate

This output is designed to be **recruiter-friendly and explainable**.

---

## 📁 Project Structure
