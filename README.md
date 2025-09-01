# 🤖 AI Question Paper Generator

A Streamlit-based AI-powered application that generates customized question papers from uploaded PDF or DOCX study materials using Google Gemini via the Agno AGI framework.

[![Deploy to Streamlit Cloud](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://share.streamlit.io/)

## 🚀 Features

- 📄 **Upload study material** (PDF/DOCX)
- 🎯 **Choose difficulty level** (Easy, Medium, Hard)
- 🔢 **Select total marks** and question types (MCQ, 1m, 2m, ..., 20m)
- 🤖 **Auto-generates questions + answer key** using LLMs (Google Gemini)
- 🖨️ **Download as a formatted PDF**

## 🌐 Live Demo

[Try the live app here](https://ai-question-generator.streamlit.app/) *(Coming soon)*

## 📂 Project Structure

```
AI_QUE_GEN/
├── app.py                  # Streamlit frontend UI
├── main.py                 # AI agents using Agno AGI (topic extractor + question generator)
├── utils.py                # PDF & DOCX text extraction, formatting, and PDF generation
├── requirements.txt        # Python dependencies
├── Dockerfile              # Docker container configuration
├── docker-compose.yml      # Docker Compose setup
├── Procfile               # Heroku deployment configuration
├── runtime.txt            # Python runtime version
├── setup.sh               # Linux/Mac setup script
├── setup.bat              # Windows setup script
├── .streamlit/config.toml # Streamlit configuration
└── README.md              # You're here!
```

## 🧰 Quick Start

### Option 1: Automated Setup (Recommended)

**For Windows:**
```bash
./setup.bat
```

**For Linux/Mac:**
```bash
chmod +x setup.sh
./setup.sh
```

### Option 2: Manual Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/AnshGajera/ai-question-generator.git
   cd ai-question-generator
   ```

2. **Create and activate virtual environment**
   ```bash
   python -m venv venv
   
   # On Windows
   venv\Scripts\activate
   
   # On Linux/Mac
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables**
   ```bash
   cp .env.example .env
   # Edit .env and add your GEMINI_API_KEY
   ```

5. **Run the application**
   ```bash
   streamlit run app.py
   ```

6. **Open your browser** to `http://localhost:8501`

## 🐳 Docker Deployment

### Using Docker Compose (Recommended)
```bash
# Create .env file with your GEMINI_API_KEY
cp .env.example .env
# Edit .env file

# Run with Docker Compose
docker-compose up -d
```

### Using Docker directly
```bash
# Build the image
docker build -t ai-question-generator .

# Run the container
docker run -p 8501:8501 -e GEMINI_API_KEY=your_key_here ai-question-generator
```

## ☁️ Cloud Deployment

### Streamlit Cloud
1. Fork this repository
2. Go to [share.streamlit.io](https://share.streamlit.io/)
3. Connect your GitHub account
4. Deploy from your forked repository
5. Add `GEMINI_API_KEY` in the secrets section

### Heroku
```bash
# Install Heroku CLI
# Login to Heroku
heroku login

# Create new app
heroku create your-app-name

# Set environment variables
heroku config:set GEMINI_API_KEY=your_key_here

# Deploy
git push heroku main
```

### Railway
1. Connect your GitHub repository to [Railway](https://railway.app/)
2. Add `GEMINI_API_KEY` environment variable
3. Deploy automatically

## 🔑 API Key Setup

1. Go to [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Create a new API key
3. Add it to your `.env` file:
   ```
   GEMINI_API_KEY=your_actual_api_key_here
   ```

## 🧠 How It Works

1. **Upload**: The app extracts text from uploaded PDF/DOCX files
2. **Analyze**: An AI agent analyzes the material and identifies key topics
3. **Generate**: Based on your chosen question structure and difficulty, it generates:
   - A question paper
   - An answer key
4. **Download**: You can view the output and download it as a well-formatted PDF

## 💡 Example Use Cases

- 👨‍🏫 **Professors** designing semester exams
- 👩‍💼 **Tutors** creating mock tests
- 👨‍🎓 **Students** preparing self-assessments
- 🏫 **Educational institutions** standardizing assessments

## 📦 Dependencies

- `streamlit` - Web app framework
- `python-docx` - DOCX file processing
- `PyMuPDF` - PDF file processing
- `fpdf2` - PDF generation
- `markdown` - Text formatting
- `python-dotenv` - Environment variable management
- `agno` - AGI agent framework

## 🛠 Development

### Running Tests
```bash
python -c "from utils import extract_text_from_pdf, extract_text_from_docx, generate_pdf"
python -c "import app"
echo "All imports successful!"
```

### Contributing
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 🛠 Future Improvements

- [ ] MCQ option formatting (A, B, C, D)
- [ ] Export as DOCX
- [ ] PDF preview before download
- [ ] Multi-language support
- [ ] Question difficulty analysis
- [ ] Bulk question generation
- [ ] Custom templates

## 📊 Performance

- ⚡ **Fast processing** - Optimized PDF generation
- � **Secure** - No data stored on servers
- 🌐 **Scalable** - Ready for cloud deployment
- 📱 **Responsive** - Works on all devices

## 🆘 Troubleshooting

### Common Issues

**Import Error with PyMuPDF:**
```bash
pip uninstall fitz PyMuPDF pymupdf
pip install PyMuPDF==1.24.10
```

**Streamlit Port Error:**
```bash
streamlit run app.py --server.port 8502
```

**Environment Variables Not Loading:**
- Ensure `.env` file is in the root directory
- Check that `GEMINI_API_KEY` is set correctly

## 📬 Contact

Made with 💙 by [Ansh Gajera](https://github.com/AnshGajera)

- 📧 Email: 401anshgajera@gmail.com
- 🐙 GitHub: [@AnshGajera](https://github.com/AnshGajera)
- 💼 LinkedIn: [Ansh Gajera](https://linkedin.com/in/anshgajera)

For suggestions or bugs, feel free to raise an issue!

## 📜 License

MIT License - feel free to use, modify, and share.

---

⭐ **Star this repository if you found it helpful!**