# Enhancing Resume–Job Description Matching Using Transformer-Based Semantic Similarity: A Comparative Study

## 1. Project Overview

This project develops a resume–job description matching system using Natural Language Processing (NLP) and semantic similarity techniques.

The system analyses resumes and compares them with job descriptions using three approaches:

- TF-IDF with Cosine Similarity
- Word Embeddings using spaCy
- Sentence-BERT (SBERT)

It also performs requirement-level analysis by identifying individual job requirements and finding relevant supporting evidence from the resume.

## 2. Research Objectives

- Develop a system for matching resumes with job descriptions.
- Compare TF-IDF, Word Embeddings and SBERT approaches.
- Analyse semantic similarities between resumes and job descriptions.
- Identify Strong, Moderate, Weak and Missing requirements.
- Compare one resume against multiple job descriptions.
- Display matching scores and supporting resume evidence.

## 3. Methodology

The system follows these stages:

1. **Resume Upload and Text Extraction:** Accepts PDF, DOCX and TXT resumes and extracts their text.
2. **Text Preprocessing:** Cleans and prepares resume and job description text.
3. **TF-IDF Similarity:** Converts text into numerical vectors and calculates cosine similarity.
4. **Word Embeddings:** Uses spaCy word vectors to represent and compare text.
5. **SBERT Similarity:** Uses the `all-MiniLM-L6-v2` model to generate sentence embeddings and calculate semantic similarity.
6. **Requirement-Level Analysis:** Compares individual job requirements with resume sentences and identifies supporting evidence.
7. **Multi-Job Comparison:** Compares one resume against multiple job descriptions and displays model-wise scores and rankings.

## 4. Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Application Framework | Streamlit |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| NLP | spaCy |
| Transformer Model | Sentence-BERT |
| Visualisation | Plotly, Matplotlib |
| Document Processing | PyMuPDF, python-docx |
| Dataset Processing | PyArrow |

## 5. Key Features

- Resume upload and automatic text extraction.
- Support for PDF, DOCX and TXT formats.
- Resume analysis against job descriptions.
- Comparison of three similarity approaches.
- Multi-job description comparison.
- Model-wise similarity scores and rankings.
- Requirement-level matching and evidence identification.
- Classification into Strong, Moderate, Weak and Missing.
- Interactive charts and result visualisations.
- Downloadable analysis results in CSV format.

## 6. Project Structure

```text
Semantic-Resume-Matching/
│
├── screenshots/
│   ├── dashboard.png
│   ├── resume_analysis.png
│   ├── requirement_analysis.png
│   ├── job_ranking.png
│   ├── model_comparison.png
│   └── overall_insights.png
│
├── app.py
├── check_datasets.py
├── comparison.py
├── prepare_data.py
├── preprocessing.py
├── requirement_analysis.py
├── sbert_matching.py
├── tfidf_matching.py
├── word_embeddings.py
├── requirements.txt
├── README.md
└── .gitignore
```

## 7. Application Screenshots

### 7.1 Dashboard

![Dashboard](screenshots/dashboard.png)

### 7.2 Resume Analysis

![Resume Analysis](screenshots/resume_analysis.png)

### 7.3 Requirement Analysis

![Requirement Analysis](screenshots/requirement_analysis.png)

### 7.4 Job Description Ranking

![Job Description Ranking](screenshots/job_ranking.png)

### 7.5 Model Comparison

![Model Comparison](screenshots/model_comparison.png)

### 7.6 Overall Insights

![Overall Insights](screenshots/overall_insights.png)

## 8. Installation and Execution

### Prerequisites

- Python 3.11 or a compatible version
- Git
- Visual Studio Code (recommended)

### Step 1: Clone the Repository

```bash
git clone https://github.com/MUTHUPOORNIMAP/Semantic-Resume-Matching.git
cd Semantic-Resume-Matching
```

### Step 2: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 3: Activate the Environment

For Windows PowerShell:

```bash
.\venv\Scripts\Activate.ps1
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Download the spaCy Language Model

```bash
python -m spacy download en_core_web_md
```

### Step 6: Run the Application

```bash
streamlit run app.py
```

The application will open in your web browser.

## 9. Expected Output

The application provides:

- Similarity scores from TF-IDF, Word Embeddings and SBERT.
- Rankings of multiple job descriptions.
- Requirement-level matching results.
- Supporting evidence from resume sentences.
- Visual comparisons of matching results.
- Downloadable analysis reports.

## 10. Research Significance

This project explores transformer-based semantic similarity for resume–job description matching. It compares traditional TF-IDF, word-vector and sentence-transformer approaches.

The requirement-level analysis also provides supporting resume evidence, making the matching results easier to understand.

## 11. Future Scope

- Improve automatic job requirement extraction.
- Use larger and more diverse resume datasets.
- Fine-tune transformer models for domain-specific matching.
- Explore cross-encoder-based reranking.
- Evaluate models using manually annotated data and ranking metrics.
- Improve matching and recommendation capabilities.

## 12. Important Note

Similarity scores represent textual relevance and do not indicate a candidate's probability of being hired. The system is intended to support resume analysis and job matching, not replace human recruitment decisions.

---

**Research Area:** Artificial Intelligence, Natural Language Processing and Semantic Similarity.
