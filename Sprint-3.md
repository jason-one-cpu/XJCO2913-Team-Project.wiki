# Sprint 3: Granularity & Visualization

**Goal**: Upgrade the analysis from whole text to sentence level, and introduce a Neutral class for better accuracy.

### Backlog for Sprint 3

| Task ID | Description | Assigned To | Status |
| :--- | :--- | :--- | :--- |
| 10 | Find a BERT model that supports 3 classes (Pos/Neg/Neutral) | Webb | Done |
| 11 | Implement logic to split long text into a list of sentences | Sun | Done |
| 12 | Update UI to render a list of sentences with dynamic background colors | sfd23 | Done |
| 13 | Finalize `README` and upgrade code comments | All | Done |

### Definition of Done
- [x] The model can output 3-class including "NEUTRAL" for objective sentences.
- [x] The API returns a list of results, one for each sentence.
- [x] The UI highlights text: Red (Neg), Green (Pos), Transparent (Neutral).

### Technical Note
* Analyzing more than 100 sentences might take longer. We need to check if the API times out.
* Will the special model work on general news? Webb needs to verify this.



# Sprint 3 Outcomes

### Summary
Sprint 3 was our final push to polish the product. We successfully moved from a "whole text" analysis to a granular "sentence-by-sentence" analysis. This was a big change in our architecture, but it paid off. The application now truly reflects the name "News-Spectrum" by visualizing the emotional structure of an article. We also spent time refining the UI/UX to make it look like a modern product.

### Key Achievements

**1. Backend**

* Implemented logic to break down long articles into a list of sentences. This allows us to analyze the text piece by piece.
* Updated the `/predict` endpoint to return a JSON array instead of a single object.

**2. AI Model Upgrade**

* We replaced `distilbert-sst-2` (which only knew Positive/Negative) with `ProsusAI/finbert`.
* The new model can correctly identify "Neutral" sentences (like dates, facts, titles). This fixed the issue where our app was "over-reacting" to objective news.

**3. Frontend**

* Instead of a simple alert box, the text is now reconstructed with dynamic background colors.
* We mapped the model's confidence score to the color's opacity. Darker red/green means the AI is very sure; lighter colors mean it's less sure.
* We built a custom tooltip that follows the mouse cursor. Hovering over any sentence shows the exact label and score.
* We replaced the default Bootstrap look with Google Fonts, soft shadows, and a clean white navigation bar. Added custom SVG icons for branding.

### Results Display

**1. The News-Spectrum Working**
You can now clearly see the flow of sentiment in an article.
![Sprint-3-analysis.png](https://github.com/jason-one-cpu/XJCO2913-Team-Project/blob/main/docs/imgs/Sprint-3-analysis.png?raw=true)

**2. Interactive Tooltips**
Hovering over a sentence reveals the detailed data.

![Sprint-3-tooltip.png](https://github.com/jason-one-cpu/XJCO2913-Team-Project/blob/main/docs/imgs/Sprint-3-tooltip.png?raw=true)

### Retrospective
* **What went well**: The visual improvement is huge. The "opacity" idea really helps users distinguish between strong bias and mild opinion.
* **Challenges**: We initially had an issue where sentences were stuck together without spacing. We fixed this by adjusting the frontend rendering loop.

