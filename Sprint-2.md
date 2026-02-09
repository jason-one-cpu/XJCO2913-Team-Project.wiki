# Sprint 2: Core Functionality (The "Spectrum" Engine)

**Goal**: Implement the real BERT sentiment model and enable dynamic text highlighting in the UI.

### Backlog for Sprint 2

| Task ID | Description                                                  | Assigned To | Status |
| :------ | :----------------------------------------------------------- | :---------- | :----- |
| 5       | **Backend API**: Create `/predict` endpoint to handle JSON input/output | Sun         | Done   |
| 6       | **Model**: Implement `transformers` pipeline for Positive/Negative/Neutral classification | Webb        | Done   |
| 7       | **Frontend**: Write JavaScript (Fetch API) to send text without reloading page | sfd23       | Done   |
| 8       | **UI**: Implement logic to color result based on model result | sfd23       | Done   |
| 9       | **Refactor**: Rename project references to "News-Spectrum" and write a `readme` file. | Sun         | Done   |

### Definition of Done
- [x] The app accepts real text input.
- [x] The backend returns a list of sentiments (e.g., `[{label: 'POSITIVE', score: 0.98}]`).
- [x] The frontend displays the result instantly (no page reload).
- [x] The UI clearly visualizes the sentiment.

### Technical Note
* **Model**: Using `distilbert-base-uncased-finetuned-sst-2-english` to avoid training costs.
* **Data Flow**: Frontend -> JSON -> Flask -> Model -> JSON -> Frontend.



# Sprint 2 Outcomes

### Summary
Sprint 2 was a major milestone where we successfully integrated the "Brain" (BERT Model) with the "Body" (Flask + UI). The application can now accept real-world news text and provide instant sentiment analysis.

### Results Display

**1. Live Analysis Test**

Positive example:

![Sprint-2-pos-example.png](https://github.com/jason-one-cpu/XJCO2913-Team-Project/blob/main/docs/imgs/Sprint-2-pos-example.png?raw=true)

Negative example:

![Sprint-2-neg-example.png](https://github.com/jason-one-cpu/XJCO2913-Team-Project/blob/main/docs/imgs/Sprint-2-neg-example.png?raw=true)

**2. The milestone of Sprint 2 has been 100% completed!**

![img](https://github.com/jason-one-cpu/XJCO2913-Team-Project/blob/main/docs/imgs/Sprint-2-milestone.png?raw=true)

### Retrospective

- **What went well**:
  - The "Training-free" strategy (using pre-trained models) saved us days of work, allowing us to focus on the application logic.
  - The team effectively used GitHub Issues tracker, so model, frontend and backend could work in parallel.
- **Challenges**:
  - We encountered an issue where long articles caused the model to crash. Webb fixed this by adding `truncation=True` to the pipeline parameters.
  - Initially, there was no loading spinner, making it look like the app froze. sfd23 added the spinner to improve UX.
