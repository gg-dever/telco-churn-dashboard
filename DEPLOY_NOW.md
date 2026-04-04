# Quick Deploy Guide - Get Your Dashboard Live Now

## Step 1: Push to GitHub (5 minutes)

### Option A: If you haven't created the GitHub repo yet

1. Go to [github.com/new](https://github.com/new)
2. Repository name: `telco-churn-analysis`
3. Description: `Customer churn analysis with interactive Streamlit dashboard`
4. Set to **Public**
5. Don't initialize with README (we already have one)
6. Click "Create repository"

Then run these commands in your terminal:

```bash
cd /Users/gagepiercegaubert/Desktop/career_projects/da_project_1

# Make sure everything is committed
git add -A
git commit -m "Add interactive Streamlit dashboard with business blue theme"

# Add your GitHub repo as remote (replace YOUR-USERNAME)
git remote add origin https://github.com/YOUR-USERNAME/telco-churn-analysis.git

# Push everything
git push -u origin main
```

### Option B: If you already created the repo

Just push:
```bash
cd /Users/gagepiercegaubert/Desktop/career_projects/da_project_1
git add -A
git commit -m "Add interactive Streamlit dashboard"
git push origin main
```

## Step 2: Deploy to Hugging Face (3 minutes)

### Create Your Space

1. Go to [huggingface.co](https://huggingface.co) and sign in (or create free account)
2. Click your profile picture → "New Space"
3. Fill in:
   - **Owner**: Your username
   - **Space name**: `telco-churn-analysis`
   - **License**: MIT
   - **Select the Space SDK**: Choose **Streamlit**
   - **Space hardware**: CPU basic - **Free!**
   - **Space visibility**: Public
4. Click "Create Space"

### Connect to GitHub

After your Space is created:

1. Go to your Space's "Settings" tab
2. Find "Repository sync" section
3. Click "Connect to GitHub"
4. Authorize Hugging Face to access your repos
5. Select repository: `YOUR-USERNAME/telco-churn-analysis`
6. Branch: `main`
7. Enable "Sync on push" (so future updates auto-deploy)
8. Click "Sync repository"

### Wait for Build

Your dashboard is now deploying! This takes 2-5 minutes.

- Watch the build logs at the top of the page
- When it says "Running" instead of "Building", you're live!
- Your URL: `https://huggingface.co/spaces/YOUR-USERNAME/telco-churn-analysis`

### Test It

Click "App" tab to see your live dashboard. Test all four pages work.

## Step 3: Update Your Links (2 minutes)

### Update README

In your GitHub repo, click on `README.md` and edit this line:

Change:
```markdown
**[Launch Live Demo →](https://YOUR-APP-NAME.streamlit.app)** *(Coming Soon)*
```

To:
```markdown
**[Launch Live Demo](https://huggingface.co/spaces/YOUR-USERNAME/telco-churn-analysis)**
```

Commit the change.

### Update GitHub Repo Description

1. Go to your main repo page on GitHub
2. Click the gear icon next to "About"
3. Website: `https://huggingface.co/spaces/YOUR-USERNAME/telco-churn-analysis`
4. Description: `Customer churn analysis identifying $1.67M revenue exposure with interactive Streamlit dashboard`
5. Topics: Add `data-science`, `streamlit`, `machine-learning`, `customer-analytics`, `churn-prediction`
6. Click "Save changes"

## Step 4: Add to LinkedIn Featured Section (3 minutes)

### Add Your Dashboard

1. Go to your LinkedIn profile
2. Scroll to "Featured" section
3. Click "+" (Add featured)
4. Select "Add link"
5. Paste: `https://huggingface.co/spaces/YOUR-USERNAME/telco-churn-analysis`
6. Click "Add"
7. Edit the card:
   - **Title**: Interactive Churn Analysis Dashboard
   - **Description**: Real-time customer churn prediction and ROI calculator analyzing 7,000+ customers. Identifies $1.67M in annual revenue exposure with 80% model recall.
8. Click "Save"

### Add Your GitHub Repo

While you're there, add the GitHub repo too:

1. Click "+" again
2. Select "Add link"
3. Paste: `https://github.com/YOUR-USERNAME/telco-churn-analysis`
4. Title: Telco Churn Analysis - Complete Project
5. Description: End-to-end churn analysis with EDA, predictive modeling, risk segmentation, and interactive dashboard
6. Click "Save"

### Optional: Update Your Headline

If you want to highlight the dashboard in your headline:

Current headline → Click "Edit" → Add:
```
Data Analyst | Built interactive churn analysis dashboard deployed on Hugging Face
```

## Step 5: Share It (Optional)

Post on LinkedIn:

```
I just deployed an interactive customer churn analysis dashboard that lets you explore risk profiles, predict churn for individual customers, and calculate retention campaign ROI.

The analysis covers 7,000+ telecom customers and identified $1.67M in annual revenue exposure. The predictive model achieves 80% recall, catching 4 out of 5 customers who will actually churn.

Try it: https://huggingface.co/spaces/YOUR-USERNAME/telco-churn-analysis
Code: github.com/YOUR-USERNAME/telco-churn-analysis

Built with Python, Pandas, Streamlit, and Plotly.

#DataScience #MachineLearning #CustomerAnalytics
```

## Troubleshooting

**Hugging Face Space won't build:**
- Check the "Settings" → "Logs" to see the error
- Most common: Missing `data/telco_churn.csv` - make sure it's in your GitHub repo
- Try "Settings" → "Factory reboot"

**GitHub push fails:**
- Make sure you replaced `YOUR-USERNAME` with your actual username
- If it asks for credentials, use a Personal Access Token (not password)
- Go to GitHub Settings → Developer settings → Personal access tokens to create one

**Dashboard looks different on Hugging Face:**
- First load can be slow (10-30 seconds)
- Try refreshing the page
- Check that `.streamlit/config.toml` is in your repo

## You're Done!

Your dashboard is now:
- ✓ Live and publicly accessible
- ✓ On your GitHub profile
- ✓ Featured on your LinkedIn
- ✓ Auto-deploys when you push updates

Share the Hugging Face link with recruiters, add it to your resume, include it in job applications. This is a real, working data product they can interact with.

---

**Your Dashboard URL**: `https://huggingface.co/spaces/YOUR-USERNAME/telco-churn-analysis`

Remember to replace `YOUR-USERNAME` everywhere!
