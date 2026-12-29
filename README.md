# 🫶 Friend Match

Enter your age, MBTI, major and hobby, and this page ranks your **10 best matches**. It was an AI course team project, and I was the only developer. The interface is in Korean.

**[Try it in your browser →](https://songpafoden.github.io/Friend_recommendation/)**

## 🧮 How the score works

| What is compared | Points |
|---|---|
| Age gap of 0 / 1 / 2 years | +5 / +3 / +1 |
| MBTI match | −3 to +3 |
| Same major | +5 |
| Same hobby / same type of hobby | +15 / +8 |
| Both finished military service | +5 |
| Both women | +3 |

The 120 student profiles are made up. They are not real people.

## ▶️ Run it yourself

The page loads `students.json` with `fetch`, so opening `index.html` directly will not work. Start a local server in this folder:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## 📁 Files

| File | Job |
|---|---|
| `index.html` | Input form |
| `app.js` | Scoring |
| `out.html` | Results page |
| `students.json` | Sample data |
