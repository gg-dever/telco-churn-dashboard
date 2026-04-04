# Deploy to Streamlit Community Cloud

Your dashboard is ready to deploy! Streamlit Community Cloud is actually easier than Hugging Face for Streamlit apps.

## Quick Setup (3 minutes)

### 1. Go to Streamlit Cloud
Visit: https://share.streamlit.io/

### 2. Sign in with GitHub
Click "Sign in" and authorize with your GitHub account (gg-dever)

### 3. Deploy Your App
1. Click "New app"
2. Select:
   - Repository: `gg-dever/telco-churn-dashboard`
   - Branch: `main`
   - Main file path: `streamlit_app.py`
3. Click "Deploy!"

### 4. Your App Will Be Live At:
```
https://gg-dever-telco-churn-dashboard.streamlit.app
```

The build takes 2-3 minutes. Streamlit Cloud automatically:
- Installs packages from requirements.txt
- Loads your data files
- Applies your custom theme from .streamlit/config.toml
- Gives you a clean, professional URL

## Why Streamlit Cloud?

- Built specifically for Streamlit apps (no SDK configuration needed)
- Automatic builds on every git push
- Free for public repos
- Better performance for Streamlit apps
- Cleaner URLs
- No binary file restrictions

## After Deployment

1. Test all 4 pages
2. Update your README with the live link
3. Add to LinkedIn Featured section with this URL

That's it! Much simpler than Hugging Face.
