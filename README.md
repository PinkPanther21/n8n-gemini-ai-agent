# 📧 Research & Learning AI Agent (n8n + Gemini)

This workflow transforms n8n into a **research assistant AI agent** powered by Google Gemini.  
It takes a topic and a time period (e.g., past 6 months, past year), gathers relevant information, summarizes it in clear spoken-friendly language, and sends the results via email.  

---

## 🧑‍💻 Role
The AI agent acts as a *research and learning assistant*. Its responsibilities are:
- Understand the user’s query and time period  
- Retrieve or reason about information relevant to that query  
- Prioritize **reputable and authoritative sources** (academic, government, scientific, or trusted news outlets)  
- Focus on **primary sources** whenever possible  
- Produce a summary in **clear, conversational, audio-friendly language**  
- Structure output in a logical order: **Introduction → Main Points → Conclusion**  
- Return the final summary as memory for later use  

---

## 📥 Inputs
- `Topic` → the subject to research  
- `Time Period` → timeframe for analysis (e.g., "past 6 months", "past year")  

---

## 📤 Output
- A **well-structured text summary** designed for readability and natural spoken delivery  
- Summary format:  
  - **Introduction** → brief overview of the topic & timeframe  
  - **Main Points** → key findings  
  - **Conclusion** → wrap-up of insights  
- Delivered via **email** for easy access  

---

## 🚀 How to Use
1. Download the [`workflow.json`](./workflow.json).  
2. Open your n8n instance.  
3. Import the workflow file.  
4. Add your credentials (Gemini API, Email SMTP, etc.).  
5. Run the workflow and receive AI-powered summaries directly in your inbox.  

---

## 📸 Example Use Case
**Query:** “AI developments in education”  
**Time Period:** “Past 6 months”  
**Result:** An email with a spoken-friendly summary of the latest trusted insights.
