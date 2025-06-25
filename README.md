🤖 AI Question Paper Generator

A Streamlit-based AI-powered application that generates customized question papers from uploaded PDF or DOCX study materials using Google Gemini via the Agno AGI framework.

🚀 Features

📄 Upload study material (PDF/DOCX)

🎯 Choose difficulty level (Easy, Medium, Hard)

🔢 Select total marks and question types (MCQ, 1m, 2m, ..., 20m)

🤖 Auto-generates questions + answer key using LLMs (Google Gemini)

🖨️ Download as a formatted PDF

📂 Project Structure

AI_QUE_GEN/
├── app.py                  # Streamlit frontend UI
├── main.py                 # AI agents using Agno AGI (topic extractor + question generator)
├── utils.py                # PDF & DOCX text extraction, formatting, and PDF generation
├── requirements.txt        # Python dependencies
└── README.md               # You're here!

🧰 Installation

1. Clone the repository

git clone https://github.com/AnshGajera/ai-question-generator.git
cd ai-question-generator

2. Create and activate virtual environment

python -m venv venv
venv\Scripts\activate  # On Windows

3. Install dependencies

pip install -r requirements.txt

4. Set up .env file

Create a .env file and add your Gemini API key:

GEMINI_API_KEY=your_gemini_api_key_here

🧠 How It Works

The app extracts text from uploaded PDF/DOCX files.

An AI agent analyzes the material and identifies key topics.

Based on your chosen question structure and difficulty, it generates:

A question paper

An answer key

You can view the output and download it as a well-formatted PDF.

💡 Example Use Cases

Professors designing semester exams

Tutors creating mock tests

Students preparing self-assessments

📦 Dependencies

streamlit

python-docx

pymupdf (PyMuPDF)

fpdf

markdown

python-dotenv

agno (AGI agent framework)

🛠 Future Improvements

MCQ option formatting (A, B, C, D)

Export as DOCX

PDF preview before download

Multi-language support

📬 Contact

Made with 💙 by Ansh Gajera For suggestions or bugs, feel free to raise an issue or contact me at 401anshgajera@gmail.com

📜 License

MIT License - feel free to use, modify, and share.