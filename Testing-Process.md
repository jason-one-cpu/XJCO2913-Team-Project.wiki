# Testing Process of News Spectrum

To ensure News-Spectrum is reliable and bug-free, we divided our testing into three parts:

1. **Unit Testing**: Checking the backend code and AI model logic.
2. **Frontend Compatibility Testing**: Making sure the UI looks good on different screens.
3. **Functional Testing**: Verifying that all features work as expected for the user.

------

## 1. Unit Testing

We used Python's built-in `unittest` framework to test the core logic. Since our application relies heavily on the FinBERT model and the API, we wrote automated tests to catch crashes.

### What we tested:

- **API Routes (`test_routes.py`)**:
  - Does the homepage load (Status 200)?
  - Does the API return a `400 Error` if we send empty text?
  - Does the API return a valid JSON list when we send real text?
- **AI Model (`test_model.py`)**:
  - Does the `NewsBert` class load the model successfully?
  - Does the model correctly output the 3 required labels (POSITIVE, NEGATIVE, NEUTRAL)?
  - Is the output score a valid float number?

### Test Evidence

We ran the tests locally using `python -m unittest discover tests`. All tests passed.

Screenshot of Terminal Output:

![Unit-Test-result.png](https://github.com/jason-one-cpu/XJCO2913-Team-Project/blob/main/docs/imgs/Unit-Test-result.png?raw=true)

## 2. Frontend Compatibility Testing

Since we used Bootstrap 5, the layout should be responsive. We performed a manual check to ensure the website is usable on different browsers and window sizes.

| **Environment**             | **Test Item**                        | **Status** | **Notes**                           |
| --------------------------- | ------------------------------------ | ---------- | ----------------------------------- |
| **Google Chrome** (v120+)   | Page Load & Layout                   | Pass       | No issues.                          |
| **Microsoft Edge**          | Page Load & Layout                   | Pass       | No issues.                          |
| **Firefox**                 | Page Load & Layout                   | Pass       | No issues.                          |
| **Window Resize (Desktop)** | Shrink width to 50%                  | Pass       | Text wraps correctly.               |
| **Mobile View (Simulated)** | iPhone 14 Pro Max (DevTools of Edge) | Pass       | Buttons stack vertically, readable. |
| **High DPI Screen**         | 200% Zoom                            | Pass       | Fonts remain clear .                |

### Test Evidence

Window Resize to 50% width:

![Frontend-Test-half-screen.png](https://github.com/jason-one-cpu/XJCO2913-Team-Project/blob/main/docs/imgs/Frontend-Test-half-screen.png?raw=true)

Simulated mobile view:

![Frontend-Test-mobile.png](https://github.com/jason-one-cpu/XJCO2913-Team-Project/blob/main/docs/imgs/Frontend-Test-mobile.png?raw=true)

## 3. Functional Testing

We went through the entire process from opening the app to getting results.

### Test Checklist

- [x] **Homepage Load**
  - **Action**: Open `http://127.0.0.1:5000/`.
  - **Expected**: Title "News Spectrum Analysis" and input box appear.
- [x] **Empty Input Handling**
  - **Action**: Leave text box empty and click "Analyze".
  - **Expected**: An error message "Please enter text to analyze" appears.
  - **Evidence**: ![Func-Test-empty.png](https://github.com/jason-one-cpu/XJCO2913-Team-Project/blob/main/docs/imgs/Func-Test-empty.png?raw=true)
- [x] **Basic Analysis (Short Text)**
  - **Action**: Input "The President is taking action to strengthen the nation’s supply of affordable beef for American consumers while these challenges persist."
  - **Expected**: Result appears, text background turns Green (Positive).
  - **Evidence**: ![Func-Test-short.png](https://github.com/jason-one-cpu/XJCO2913-Team-Project/blob/main/docs/imgs/Func-Test-short.png?raw=true)
- [x] **Mixed Sentiment Analysis (Long Text)**
  - **Action**: Input a full [news article](https://www.whitehouse.gov/fact-sheets/2026/02/fact-sheet-president-donald-j-trump-ensures-affordable-beef-for-the-american-consumer/) (546 words) with mixed good and bad sentiment.
  - **Expected**: The text is split into sentences. Positive sentences are Green, Negative are Red.
  - **Evidence**: ![Func-Test-article.png](https://github.com/jason-one-cpu/XJCO2913-Team-Project/blob/main/docs/imgs/Func-Test-article.png?raw=true)
- [x] **Tooltip Interaction**
  - **Action**: Hover mouse over a colored sentence.
  - **Expected**: A floating tooltip appears following the cursor, showing the label and score.
  - **Evidence**: ![Sprint-3-tooltip.png](https://github.com/jason-one-cpu/XJCO2913-Team-Project/blob/main/docs/imgs/Sprint-3-tooltip.png?raw=true)
- [x] **Performance Check**
  - **Action**: Analyze a long article (500+ words).
  - **Expected**: Result returns within 1-4 seconds. Loading spinner is shown during wait.
  - **Evidence**: ![Func-Test-loading.png](https://github.com/jason-one-cpu/XJCO2913-Team-Project/blob/main/docs/imgs/Func-Test-loading.png?raw=true)

### Conclusion

The application has passed all critical tests. The backend is stable, and the frontend provides a smooth experience across standard devices. We are ready for the final release (v2.0).

