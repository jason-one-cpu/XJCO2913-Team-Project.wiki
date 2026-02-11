# User Manual of News Spectrum

Welcome to News-Spectrum! This guide will help you use our tool to analyze news articles. 

## 1. Getting Started

Before you start, make sure the application is running on your computer (see the "[Quick Start](https://github.com/jason-one-cpu/XJCO2913-Team-Project?tab=readme-ov-file#quick-start)" part of `README` if you haven't set it up yet).

Open your web browser (Chrome, Edge, or Firefox are recommended) and go to: `http://127.0.0.1:5000/`

You should see the homepage like this:

![App-Overview.png](https://github.com/jason-one-cpu/XJCO2913-Team-Project/blob/main/docs/imgs/App-Overview.png?raw=true)

## 2. How to Analyze Text

### Step 1: Find a News Article

Copy a paragraph or a full article from any news website (here is an [example](https://www.whitehouse.gov/fact-sheets/2026/02/fact-sheet-president-donald-j-trump-ensures-affordable-beef-for-the-american-consumer/)).

### Step 2: Paste the Text

Paste the text into the big input box on the screen.

### Step 3: Click Analyze

Click the "Analyze Spectrum" button.

- You might see a small "spinner" icon. This means the model is reading your text.
- It usually takes 1-2 seconds for short texts, or a bit longer for long articles.

## 3. Understanding the Results

Once the analysis is done, the result section will appear below. We don't just give you one score; we show you the "Spectrum" of the article.

![Func-Test-article.png](https://github.com/jason-one-cpu/XJCO2913-Team-Project/blob/main/docs/imgs/Func-Test-article.png?raw=true)

### The Colors

We use traffic-light colors to show the emotion of each sentence:

- <span style="background-color: #d1e7dd; color: #0f5132; padding: 2px 4px; border-radius: 4px;">**Green (Positive)**</span>: Good news, praise, or optimistic future.
- <span style="background-color: #f8d7da; color: #842029; padding: 2px 4px; border-radius: 4px;">**Red (Negative)**</span>: Bad news, criticism, crisis, or problems.
- **Grey/Transparent (Neutral)**: Just facts. The model thinks there is no strong emotion here.

### The Opacity of Colors

Not all reds or greens are the same.

- **Dark Color**: The model is very sure (90%+ confidence).
- **Light Color**: The model is guessing, or the sentiment is mild.

## 4. Detailed Info (Tooltips)

If you want to know exactly what the model thinks about a specific sentence, just hover your mouse over it.

A tooltip will pop up. It follows your mouse and shows:

1. The Label (POSITIVE, NEGATIVE, or NEUTRAL).
2. The Confidence Score (e.g., 95%).

![Sprint-3-tooltip.png](https://github.com/jason-one-cpu/XJCO2913-Team-Project/blob/main/docs/imgs/Sprint-3-tooltip.png?raw=true)

## 5. Troubleshooting

**Q: I clicked the button but nothing happened.**

- **A**: Did you enter any text? If the box is empty, you will see a red error message.

**Q: The result says "Error: Server not ready".**

- **A**: Check your terminal (where you ran `python run.py`). Make sure the server is still running and didn't crash.

**Q: It takes too long.**

- **A**: Our model analyzes every sentence individually. If you paste a whole book, it might take a while! Try analyzing less than 3000 words at a time.

  