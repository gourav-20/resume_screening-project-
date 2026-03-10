Writing
AI-Based Resume Scoring System

Project Title
AI-Based Resume Scoring System

Project Overview
This project is a simple AI-based Resume Screening System developed to assist HR teams in evaluating candidate resumes automatically.
The system analyzes resumes and compares them with a given Job Description (JD) to calculate a similarity score. Based on the score, the system decides whether the candidate should be shortlisted or rejected.

The goal of this project is to demonstrate the use of Natural Language Processing (NLP) and machine learning techniques to automate the resume screening process.

Business Problem
HR teams often receive a large number of resumes for a single job opening. Manually reviewing each resume is time-consuming and inefficient.
This system helps automate the screening process by comparing resumes with the job description and generating a score that indicates how well a resume matches the job requirements.

Project Objective
The objective of this project is to build a prototype resume scoring system using Python and NLP techniques that can:

• Read resumes in different formats (PDF, DOCX, TXT)
• Extract text from resumes
• Clean and preprocess the text
• Convert text into numerical vectors using TF-IDF
• Calculate similarity between resume and job description
• Generate a score between 0–100
• Automatically decide whether a resume should be shortlisted or rejected

Technology Stack
The following technologies were used to build this project:

Programming Language
Python

Libraries Used
Pandas – data processing
NumPy – numerical operations
Scikit-learn – TF-IDF vectorization and cosine similarity
pdfplumber – reading PDF resumes
python-docx – reading DOCX resumes
re (Regular Expressions) – text cleaning