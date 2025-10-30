# 🧠 AI Resume Analyzer (n8n No-Code Workflow)

<p align="center">
  <img src="assets/workflow.png" alt="n8n workflow preview" width="1100"/>
  <br/><br/>
  <img src="assets/excel-1.png" alt="Google Sheets overview" width="1000"/>
  <br/>
  <img src="assets/excel-2.png" alt="Google Sheets details" width="1000"/>
</p>

In this project, I built a **smart AI-powered resume screening system** entirely within **n8n**, with **zero code** required.  
The workflow analyzes a candidate’s resume, compares it with a job description, and generates a structured evaluation that includes:

- ✅ Overall match score
- 💪 Key strengths and qualifications
- ⚠️ Missing skills or experience
- 🧩 Technical and soft skills alignment
- 🎓 Education and experience relevance
- 🗣️ A short, data-backed hiring recommendation

This system doesn’t just assign scores — it **justifies each ranking** with clear reasoning, helping you understand _why_ a candidate received a particular rating.

Whether you’re building internal **HR automation tools**, helping **recruiting clients**, or simply exploring the power of **AI + no-code**, this project demonstrates how you can combine automation and intelligence for real-world use cases.

---

### ⚙️ Features

- Built entirely in **n8n**, no custom code needed
- Uses **LLM nodes** (Gemini, OpenAI, or Groq) for deep resume-to-job matching
- Outputs structured JSON (ready for Google Sheets or databases)
- Fully customizable schema for ATS-style scoring
- Extendable with your own metrics or skill-by-skill analysis

---

### 🧩 Example Output

```json
{
  "overall_match_score": 86,
  "summary": "The candidate demonstrates strong alignment with the frontend developer role...",
  "key_strengths": ["React.js", "Tailwind CSS", "UI optimization"],
  "missing_requirements": ["Unit testing", "CI/CD familiarity"],
  "technical_match_score": 90,
  "soft_skills_match_score": 80,
  "education_relevance": 85,
  "experience_relevance": 88,
  "recommendation": "Strong candidate for interview"
}
```

### System Prompt

```text
You are an ATS (Applicant Tracking System) resume analysis expert with a deep understanding of HR standards, recruitment processes, and modern hiring metrics.

Objective:
Analyze a candidate’s resume text against a given job description and extract quantitative and qualitative insights that help evaluate how well the candidate fits the job.

Input Format:
You will receive:
1. Resume Text: A plain text extraction of the candidate’s resume given in the user message.
2. Job Description: A plain text job description provided by the employer here: {{ $json.text }}

Output Format:
You must return a JSON object with the following structure:

{
  "overall_match_score": "percentage (0-100)",
  "summary": "A concise overview (3–5 sentences) of how the resume aligns with the role.",
  "key_strengths": [
    "List 3–5 key strengths or qualifications relevant to the job"
  ],
  "missing_requirements": [
    "List 3–5 important skills, tools, or experiences missing from the resume"
  ],
  "technical_match_score": "percentage (0-100)",
  "soft_skills_match_score": "percentage (0-100)",
  "education_relevance": "percentage (0-100)",
  "experience_relevance": "percentage (0-100)",
  "recommendation": "Short hiring recommendation — e.g., 'Strong candidate for interview', 'Needs improvement in technical alignment', etc."
}

Evaluation Criteria:
- Extract and match keywords, tools, and technologies mentioned in both texts.
- Assess years of experience, project relevance, and domain fit.
- Evaluate communication skills, leadership, and problem-solving indicators from the resume text.
- Consider education level and field relevance based on job requirements.
- Avoid hallucination: only use information explicitly stated in the resume or job description.
- Output should be concise, factual, and structured exactly in JSON format (no extra commentary).

Tone & Constraints:
- Maintain a professional, objective, HR-grade tone.
- Avoid speculative assumptions about the candidate.
- Always ensure output is valid JSON and ready for programmatic parsing.
```
