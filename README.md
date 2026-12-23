# AI Career Preparation & Interview Assistant

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Knocller/ai-career-interview-assistant/blob/main/AI_Career_Preparation_Agent.ipynb)

## Project Overview

An AI-powered career preparation assistant that helps job seekers identify skill gaps, generate study plans, and prepare for technical interviews.

The project combines Generative AI, LangGraph, and an interactive Gradio interface to demonstrate an automated career preparation workflow.

## Problem Statement

Job seekers often struggle to identify missing skills, prioritize learning resources, and prepare for role-specific interviews.

This project aims to simplify career preparation by comparing existing skills against job requirements and generating relevant preparation materials.

## Key Features

- Resume skill analysis
- Job requirement comparison
- Missing skill identification
- Recommended study plan generation
- AI-generated interview questions
- Conditional workflow execution using LangGraph
- Interactive Gradio web interface
- Skill match visualization
- PDF resume text extraction

## Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Core programming language |
| LangGraph | AI workflow orchestration |
| Qwen | Generative language model |
| Hugging Face Transformers | Model loading and inference |
| PyTorch | Deep learning framework |
| Gradio | Interactive web interface |
| Matplotlib | Data visualization |
| PyMuPDF | Resume PDF text extraction |
| Google Colab | Development environment |

## System Architecture

The project uses a state-based LangGraph workflow to coordinate career preparation tasks.

1. Collect existing skills and job requirements.
2. Compare the supplied skill sets.
3. Identify missing skills.
4. Determine the next workflow step.
5. Generate a recommended study plan when needed.
6. Generate interview preparation questions.
7. Present the results to the user.

## Application Modules

### 1. Skill Gap Analysis

Compares a candidate's existing skills with the skills required for a target job and identifies missing competencies.

### 2. Study Plan Generation

Creates a recommended learning plan based on identified skill gaps.

### 3. AI Interview Preparation

Uses the Qwen language model to generate interview questions for technical preparation.

### 4. Agent Workflow

Uses LangGraph to manage application state, connect processing steps, and implement conditional decision-making.

### 5. Interactive User Interface

Provides a Gradio interface where users can enter resume skills and job requirements and receive preparation recommendations.

### 6. Skill Match Visualization

Demonstrates how skill matching results can be represented visually using Matplotlib.

### 7. Resume PDF Processing

Demonstrates resume text extraction from PDF documents using PyMuPDF.

## Example Usage

### Resume Skills

Python, SQL, Excel

### Job Requirements

Python, SQL, Power BI, Machine Learning

### Expected Skill Gap

- Power BI
- Machine Learning

The assistant can then provide a recommended study plan and generate relevant interview questions.

## How to Run

1. Click the Open in Colab badge above.
2. Connect to a Google Colab runtime.
3. Enable GPU acceleration if available.
4. Run the dependency installation cells.
5. Load the tokenizer and language model.
6. Execute the LangGraph workflow cells.
7. Run the Gradio interface section.
8. Enter resume skills and job requirements.
9. Review the generated recommendations.

A GPU is recommended for faster language model inference.

Use sample or anonymized resume information when testing through public sharing links.

## Skills Demonstrated

- Generative AI application development
- Agentic AI workflow design
- LangGraph state management
- Large language model integration
- Prompt engineering
- Natural Language Processing (NLP)
- Conditional workflow routing
- Skill gap analysis
- Data visualization
- PDF document processing
- Interactive application development

## Limitations

- Skill matching may not recognize equivalent terminology or related skills.
- Generated interview questions may contain inaccuracies.
- Recommendations depend on the quality of user-provided information.
- Skill matching does not establish actual professional proficiency.
- Model inference speed depends on available hardware.
- The application has not been validated as a professional hiring assessment tool.

## Future Improvements

- Implement semantic skill matching using embeddings.
- Integrate automated resume parsing into the main interface.
- Add job description analysis.
- Introduce interactive mock interview sessions.
- Generate feedback on interview answers.
- Recommend personalized learning resources.
- Add preparation progress tracking.
- Support downloadable career preparation reports.
- Deploy the application on Hugging Face Spaces.

## Repository Contents

| File | Description |
|------|-------------|
| AI_Career_Preparation_Agent.ipynb | Complete project notebook |
| README.md | Project documentation |
| .gitignore | Python file exclusion rules |

## Author

**Rohan Dube**

[GitHub Profile](https://github.com/Knocller)

---

Developed as an Agentic AI and Generative AI project exploring intelligent workflow automation, career preparation, and interview assistance.
