# AI Resume Analyzer

This app compares a PDF resume with a job description and shows how well they match. It is built with Python, LangGraph, Groq (called directly, without LangChain), Streamlit and pypdf.

## Screenshots

The screenshots use a made-up sample resume.

### Home
![Home page with resume upload and job description box](screenshots/home.png)

### Match score and skill match
![Results dashboard with match score, score breakdown and skill match](screenshots/results.png)

### Candidate profile
![Candidate profile extracted from the resume](screenshots/candidate-profile.png)

### Job requirements
![Requirements extracted from the job description](screenshots/job-requirements.png)

### Recommendations
![Strengths, skill gap advice and resume improvements](screenshots/recommendations.png)

## Workflow (LangGraph, sequential)

```
START -> extract_text -> analyze_resume -> analyze_jd -> compare_skills -> calculate_score -> recommend -> END
```

| Node | What it does | Uses |
|---|---|---|
| extract_text | Reads text from the uploaded PDF | pypdf |
| analyze_resume | Extracts name, education, experience, projects, certifications and skills as JSON | Groq LLM |
| analyze_jd | Extracts required and preferred skills, qualifications and experience as JSON | Groq LLM |
| compare_skills | Splits the job's skills into matched and missing | Python |
| calculate_score | Works out the match % | Python |
| recommend | Suggests how to fill skill gaps and improve the resume | Groq LLM |

**Score weights:** required skills 50%, preferred skills 20%, experience 20%, education 10%.

## Setup

```bash
git clone https://github.com/Indra-Rudraraju/ai-resume-analyzer.git
cd ai-resume-analyzer
pip install -r requirements.txt
copy .env.example .env      # then put your GROQ_API_KEY in .env
streamlit run app.py
```

You can also enter the API key in the app's sidebar.
