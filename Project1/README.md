📃 AI Resume Critiquer

An AI-powered web application built with Streamlit and Groq (llama-3.3-70b-versatile) that reviews your resume and provides structured, constructive feedback tailored to your target job role.

✨ Features

• Multi-Format Upload: Supports both PDF (.pdf) and Plain Text (.txt) resumes.
• Role-Specific Feedback: Optionally enter a target job title to receive customized recommendations.
• Comprehensive Analysis: Evaluates content clarity, impact, skills presentation, and experience descriptions.
• Fast AI Inference: Powered by Groq's ultra-fast LLM API.

🛠️ Tech Stack

• Frontend: Streamlit
• LLM API: Groq API via the openai Python SDK
• PDF Parsing: PyPDF2
• Environment Management: python-dotenv

🚀 Getting Started


1. Clone the Repository

bash
git clone https://github.com/your-username/ai-resume-critiquer.git
cd ai-resume-critiquer
Use code with caution.

2. Install Dependencies

bash
python -m pip install streamlit PyPDF2 openai python-dotenv
Use code with caution.

3. Configure Your Environment Variables

Create a .env file in the root directory of the project and add your Groq API key:
env
GROQ_API_KEY=your_groq_api_key_here
Use code with caution.
(You can generate a free API key from the Groq Console.)

4. Run the Application

bash
python -m streamlit run main.py
Use code with caution.

📁 Project Structure

Show Code
Download diagram SVG

🔒 Security Note

Make sure .env is listed in your .gitignore file so your API key is never uploaded to a public repository.