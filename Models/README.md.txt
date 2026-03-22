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
    
with open('models/tfidf_vectorizer.pkl', 'wb') as f:
    pickle.dump(vectorizer, f)