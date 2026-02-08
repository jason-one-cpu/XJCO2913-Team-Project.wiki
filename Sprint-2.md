# Sprint 2: Core Functionality (The "Spectrum" Engine)

**Goal**: Implement the real BERT sentiment model and enable dynamic text highlighting in the UI.

### Backlog for Sprint 2

| Task ID | Description                                                  | Assigned To | Status      |
| :------ | :----------------------------------------------------------- | :---------- | :---------- |
| 5       | **Backend API**: Create `/predict` endpoint to handle JSON input/output | Sun         | In Progress |
| 6       | **Model**: Implement `transformers` pipeline for Positive/Negative/Neutral classification | Webb        | In Progress |
| 7       | **Frontend**: Write JavaScript (Fetch API) to send text without reloading page | sfd23       | In Progress |
| 8       | **UI**: Implement logic to highlight text phrases based on model result | sfd23       | In Progress |
| 9       | **Refactor**: Rename project references to "News-Spectrum" and write a `readme` file. | Sun         | To Do       |

### Definition of Done
- [ ] The app accepts real text input.
- [ ] The backend returns a list of sentiments (e.g., `[{label: 'POSITIVE', score: 0.98}]`).
- [ ] The frontend displays the result instantly (no page reload).
- [ ] The UI clearly visualizes the sentiment.

### Technical Note
* **Model**: Using `distilbert-base-uncased-finetuned-sst-2-english` to avoid training costs.
* **Data Flow**: Frontend -> JSON -> Flask -> Model -> JSON -> Frontend.



# Sprint 2 Outcomes

To DO