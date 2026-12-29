# 🫶 Friend Match

Enter your age, MBTI, major and hobby, and this page ranks your **10 best matches**. It was an AI course team project, and I was the only developer. The interface is in Korean.

**[Try it in your browser →](https://songpafoden.github.io/Friend_recommendation/)**

<img src="images/match-map.svg" width="100%" alt="120 sample profiles as dots around one example user. The ten best matches are closest to the center, all in the games sector">

## 🧩 How it fits together

<img src="images/how-it-fits.svg" width="100%" alt="index.html sends the answers to app.js, app.js scores the profiles from students.json and passes the ten best to out.html through localStorage. No server code is involved">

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

## 🔍 One example, point by point

The example user is 22, ENFP, studies computer engineering and likes gaming. All nine profiles with the same hobby take the first nine places.

<img src="images/top-10.svg" width="100%" alt="Points of the ten best matches. Hobby gives 15 points to the first nine and 8 to the tenth; age, MBTI and major decide the order">

So hobby decides **who** gets on the list, and age, major and MBTI mostly decide **the order**.

<img src="images/mbti-matrix.svg" width="100%" alt="MBTI score table as a heatmap. Two N types or two S types score 0 to 3 points, an N type with an S type scores 0 to minus 3">

All three pictures use the scoring code and the sample data in this repository.

## ▶️ Run it yourself

The page loads `students.json` with `fetch`, so opening `index.html` directly will not work. Start a local server in this folder:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## 👯 Use your own friends

1. Download this repository and open `students.json`.
2. Replace the sample profiles with your friends, one block each:

```json
[
  {
    "student_id": "1",
    "name": "Friend A",
    "age": 23,
    "gender": "여자",
    "military_status": "미필",
    "mbti": "INTJ",
    "department": "컴퓨터공학전공",
    "hobby": "게임"
  }
]
```

3. Start the local server as shown above, then fill in the form with your own answers.

| Field | What to write |
|---|---|
| `student_id` | Any text. It does not affect the score |
| `gender` | `남자` (man), `여자` (woman) or `기타` (other) |
| `military_status` | `군필` (finished) or `미필` (not finished) |
| `mbti` | Four **capital** letters. With `enfp` instead of `ENFP`, the score breaks |
| `department` | Same spelling as an option in `index.html`. For a new major, add an option there too |
| `hobby` | Any text. The +8 for a similar hobby only works for hobbies listed in `app.js` |

With fewer than ten friends, the page simply shows them all.

> **Keep real data on your own computer.** Anything you push to a public repository or GitHub Pages can be read by everyone. Ask your friends first, and use nicknames.
