# 🚀 Deployment Guide

This guide covers different deployment options for the AI Question Paper Generator.

## 📋 Pre-deployment Checklist

- [ ] ✅ All dependencies installed and tested
- [ ] ✅ Environment variables configured
- [ ] ✅ Application runs locally without errors
- [ ] ✅ Git repository initialized and committed
- [ ] ✅ API keys secured (not in public repositories)

## ☁️ Cloud Deployment Options

### 1. Streamlit Cloud (Recommended - Free)

**Steps:**
1. Push your code to GitHub (done ✅)
2. Go to [share.streamlit.io](https://share.streamlit.io/)
3. Connect your GitHub account
4. Select repository: `AnshGajera/ai-question-generator`
5. Set main file path: `app.py`
6. Add secrets in the app settings:
   ```
   GEMINI_API_KEY = "your_actual_api_key_here"
   ```
7. Deploy!

**Pros:** Free, automatic deployments, easy setup
**Cons:** Limited resources, Streamlit branding

### 2. Heroku (Easy deployment)

**Steps:**
```bash
# Install Heroku CLI
# Login to Heroku
heroku login

# Create app
heroku create your-app-name

# Set environment variables
heroku config:set GEMINI_API_KEY=your_key_here

# Deploy
git push heroku main

# Open app
heroku open
```

**Pros:** Easy deployment, good free tier
**Cons:** Dynos sleep after 30 minutes of inactivity

### 3. Railway (Modern platform)

**Steps:**
1. Go to [railway.app](https://railway.app/)
2. Connect GitHub repository
3. Select `AnshGajera/ai-question-generator`
4. Add environment variable: `GEMINI_API_KEY`
5. Deploy automatically on git push

**Pros:** Modern platform, good performance
**Cons:** Limited free tier

### 4. Google Cloud Run (Scalable)

**Steps:**
```bash
# Build and push to Google Container Registry
gcloud builds submit --tag gcr.io/YOUR_PROJECT_ID/ai-question-generator

# Deploy to Cloud Run
gcloud run deploy --image gcr.io/YOUR_PROJECT_ID/ai-question-generator \
  --platform managed \
  --port 8501 \
  --set-env-vars GEMINI_API_KEY=your_key_here
```

**Pros:** Highly scalable, pay-per-use
**Cons:** More complex setup

### 5. AWS Elastic Container Service

**Steps:**
1. Build Docker image
2. Push to Amazon ECR
3. Create ECS task definition
4. Deploy to ECS cluster

**Pros:** Full AWS ecosystem integration
**Cons:** Complex setup, can be expensive

## 🐳 Docker Deployment

### Local Docker
```bash
# Build image
docker build -t ai-question-generator .

# Run container
docker run -p 8501:8501 -e GEMINI_API_KEY=your_key ai-question-generator
```

### Docker Compose
```bash
# Copy environment file
cp .env.example .env
# Edit .env with your API key

# Run with Docker Compose
docker-compose up -d
```

### Production Docker
```bash
# Multi-stage build for production
docker build -f Dockerfile.prod -t ai-question-generator:prod .
```

## 🔧 Environment Configuration

### Required Environment Variables
```bash
GEMINI_API_KEY=your_gemini_api_key_here
```

### Optional Environment Variables
```bash
STREAMLIT_SERVER_PORT=8501
STREAMLIT_SERVER_ADDRESS=0.0.0.0
```

### Platform-specific Configuration

**Streamlit Cloud:**
- Add secrets in app settings
- Use `st.secrets["GEMINI_API_KEY"]`

**Heroku:**
- Use `heroku config:set`
- Access via `os.environ["GEMINI_API_KEY"]`

**Docker:**
- Use `-e` flag or docker-compose environment section
- Use `env_file` in docker-compose

## 🔒 Security Best Practices

1. **Never commit API keys** - Use `.env` files (in `.gitignore`)
2. **Use secrets management** - Platform-specific secret stores
3. **Enable HTTPS** - Most platforms provide this automatically
4. **Rate limiting** - Implement if expecting high traffic
5. **Input validation** - Already implemented in the app

## 📊 Monitoring & Logging

### Streamlit Cloud
- Built-in app health monitoring
- View logs in the app dashboard

### Heroku
```bash
# View logs
heroku logs --tail

# Add log monitoring
heroku addons:create papertrail
```

### Self-hosted
- Use application monitoring tools
- Set up log aggregation
- Monitor resource usage

## 🚀 CI/CD Pipeline

The project includes GitHub Actions workflow (`.github/workflows/deploy.yml`) that:
- Runs tests on every push
- Validates imports and dependencies
- Can be extended for automatic deployments

### Extending CI/CD
```yaml
# Add deployment step to GitHub Actions
- name: Deploy to production
  if: github.ref == 'refs/heads/main'
  run: |
    # Add your deployment commands here
```

## 📈 Scaling Considerations

### For High Traffic:
1. **Use cloud services** with auto-scaling
2. **Implement caching** for repeated queries
3. **Add load balancing** for multiple instances
4. **Consider database** for user sessions
5. **Optimize Docker image** size and startup time

### Performance Optimization:
- Use `@st.cache` for expensive operations
- Implement session state management
- Optimize PDF generation process
- Consider async processing for large files

## 🆘 Troubleshooting

### Common Deployment Issues:

**Port binding errors:**
- Ensure app binds to `0.0.0.0` not just `localhost`
- Use environment variable for port configuration

**Memory issues:**
- Optimize Docker image size
- Use slim Python base images
- Clear temporary files after processing

**API key not found:**
- Verify environment variables are set correctly
- Check platform-specific secret configuration
- Ensure `.env` file is not deployed (security risk)

**Import errors:**
- Verify all dependencies in `requirements.txt`
- Check Python version compatibility
- Ensure virtual environment is properly configured

## 📞 Support

If you encounter deployment issues:
1. Check the troubleshooting section above
2. Review platform-specific documentation
3. Check application logs for error details
4. Create an issue on GitHub with deployment details

---

**Happy Deploying! 🚀**
