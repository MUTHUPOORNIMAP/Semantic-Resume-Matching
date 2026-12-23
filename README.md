# NEXUS AI – Intelligent Resume–Job Description Matching System

## 1. Project Overview

NEXUS AI is an AI-powered resume and job description matching system developed to analyse the relevance of a candidate's resume to different job opportunities.

The system uses Natural Language Processing (NLP) and semantic similarity techniques to compare resume content with job descriptions. It evaluates three approaches: TF-IDF with Cosine Similarity, Word Embeddings, and Sentence-BERT (SBERT).

Unlike basic keyword-matching systems, NEXUS AI also performs requirement-level analysis by identifying individual job requirements and finding relevant supporting evidence within the candidate's resume.

## 2. Research Title

**Enhancing Resume–Job Description Matching Using Transformer-Based Semantic Similarity: A Comparative Study**

## 3. Objectives

- Develop an intelligent system for resume and job description matching.
- Compare traditional TF-IDF similarity with word embeddings and transformer-based SBERT.
- Analyse semantic relevance between candidate resumes and job descriptions.
- Identify matched, partially matched, weakly matched, and missing job requirements.
- Compare one resume against multiple job descriptions.
- Provide explainable results using resume evidence and visual comparisons.

## 4. Methodology

The system follows these major stages:

1. **Resume Upload and Text Extraction:** Accepts resumes in supported PDF, DOCX, and TXT formats and extracts their textual content.
2. **Text Preprocessing:** Cleans and prepares resume and job description text for analysis.
3. **TF-IDF Similarity:** Uses Term Frequency–Inverse Document Frequency and cosine similarity to measure textual similarity.
4. **Word Embeddings:** Uses spaCy word vectors to represent and compare textual content.
5. **SBERT Similarity:** Uses the Sentence-BERT model `all-MiniLM-L6-v2` to generate sentence embeddings and calculate semantic similarity.
6. **Requirement-Level Analysis:** Compares individual job requirements against resume sentences and identifies supporting evidence.
7. **Multi-Job Comparison:** Evaluates one resume against multiple job descriptions and displays model-wise scores and rankings.

## 5. Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Frontend and Application Framework | Streamlit |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| NLP | spaCy |
| Transformer Model | Sentence-BERT |
| Visualisation | Plotly, Matplotlib |
| Document Processing | PyMuPDF, python-docx |
| Dataset Processing | PyArrow |

## 6. Key Features

- Resume upload and automatic text extraction.
- Job description-based resume analysis.
- Comparison using three similarity approaches.
- Multi-job description comparison.
- Model-wise similarity scores and rankings.
- Requirement-level matching and evidence identification.
- Classification of requirements as Strong, Moderate, Weak, or Missing.
- Interactive charts and result visualisations.
- Downloadable analysis results in CSV format.

## 7. Project Structure

```text
Resume_Job_Matching/
│
├── app.py
├── check_datasets.py
├── comparison.py
├── prepare_data.py
├── preprocessing.py
├── requirement_analysis.py
├── requirements.txt
├── sbert_matching.py
├── tfidf_matching.py
├── word_embeddings.py
├── README.md
└── .gitignore
```
## Application Screenshots

### 1. Dashboard
![Dashboard](screenshots/dashboard.png)

### 2. Resume Analysis
![Resume Analysis](screenshots/resume_analysis.png)

### 3. Requirement Analysis
![Requirement Analysis](screenshots/requirement_analysis.png)

### 4. Job Description Ranking
![Job Ranking](screenshots/job_ranking.png)

### 5. Model Comparison
![Model Comparison](screenshots/model_comparison.png)

### 6. Overall Insights
![Overall Insights](screenshots/overall_insights.png)

## 8. Installation and Execution

### Prerequisites

- Python 3.11 or compatible version
- Git
- Visual Studio Code (recommended)

### Step 1: Clone the repository

```bash
git clone https://github.com/MUTHUPOORNIMAP/Semantic-Resume-Matching.git
cd Semantic-Resume-Matching
```

### Step 2: Create a virtual environment

```bash
python -m venv venv
```

### Step 3: Activate the environment

For Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### Step 4: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Download the spaCy language model

```bash
python -m spacy download en_core_web_md
```

### Step 6: Run the application

```bash
streamlit run app.py
```

The application will open in your browser.

## 9. Expected Output

NEXUS AI provides:

- Similarity scores from TF-IDF, Word Embeddings, and SBERT.
- Rankings of multiple job descriptions.
- Requirement-level evidence from the uploaded resume.
- Visual comparisons of matching results.
- Downloadable result reports.

## 10. Research Significance

This project explores the use of transformer-based semantic similarity for improving resume–job description matching. It compares traditional statistical text matching with word-vector and sentence-transformer approaches while providing requirement-level evidence to make the matching process more interpretable.

## 11. Future Scope

- Improve automatic job requirement extraction.
- Evaluate the models using manually annotated datasets and ranking metrics.
- Expand testing across different professional domains.
- Explore cross-encoder-based reranking.
- Develop enhanced feedback and recommendation capabilities.

## 12. Important Note

Similarity scores represent textual relevance and do not indicate a candidate's probability of being hired. The system is intended to support resume analysis and job matching, not replace human recruitment decisions.

---

**Project:** NEXUS AI  
**Research Area:** Artificial Intelligence, Natural Language Processing and Semantic Similarity
