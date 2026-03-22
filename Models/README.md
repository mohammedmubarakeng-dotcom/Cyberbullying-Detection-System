# Models Directory

Place your trained model files here:

- `best_model.pkl` - Trained classifier
- `tfidf_vectorizer.pkl` - TF-IDF vectorizer

The dashboard will automatically detect and use these files if they exist.
Otherwise, it will fall back to a simulated model.

## Example training code:

```python
import pickle
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.linear_model import LogisticRegression

# Train your model
vectorizer = TfidfVectorizer(max_features=5000)
X = vectorizer.fit_transform(texts)
model = LogisticRegression(max_iter=1000)
model.fit(X, y)

# Save files
with open('models/best_model.pkl', 'wb') as f:
    pickle.dump(model, f)

### 5. **docs/project_report.md** (Optional - detailed analysis)

Create a markdown file documenting:
- Data exploration findings
- Model selection justification
- Hyperparameter tuning results
- Ethical considerations discussion
- Future improvements

## 🚀 Steps to Upload to GitHub

### 1. **Initialize Git repository:**
```bash
cd cyberbullying-detection
git init

### 2. Add all files:
git add .

### 3. Commit:
git commit -m "Initial commit: Cyberbullying detection system

### 4. Create repository on GitHub:

Go to GitHub.com

Click "New repository"

Name it cyberbullying-detection

Don't initialize with README (you have one)

### 5. Push to GitHub:
git remote add origin https://github.com/yourusername/cyberbullying-detection.git
git branch -M main
git push -u origin main


📦 If Dataset is Large (>100MB)
Consider using Git LFS:
# Install Git LFS
git lfs install

# Track large files
git lfs track "data/*.csv"
git add .gitattributes

🎨 Optional Enhancements
Add a demo GIF of the dashboard in action

Create a Dockerfile for easy deployment

Add badges (MIT license, Python version, etc.)

Include a short video walkthrough

Create a GitHub Pages site for documentation

🔗 Badges for README
Add these at the top of your README:
![Python](https://img.shields.io/badge/python-3.7+-blue.svg)
![Streamlit](https://img.shields.io/badge/streamlit-1.0.0-red.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)
    
with open('models/tfidf_vectorizer.pkl', 'wb') as f:
    pickle.dump(vectorizer, f)
