# Sprint 1 Plan

**Goal**: Set up the development environment and create a "Hello World" version of the app.

### Backlog for Sprint 1

| **Task ID** | **Description**                         | **Assigned To** | **Status**  |
| ----------- | --------------------------------------- | --------------- | ----------- |
| 1           | Initialize Repository & Flask structure | Sun             | In Progress |
| 2           | Research BERT model loading             | Webb            | In Progress |
| 3           | Design UI Wireframe                     | sfd23           | In Progress |
| 4           | Set up Team Wiki                        | All             | Done        |

### Definition of Done

- The Github repo is created.
- Everyone can clone and run the code locally.
- The basic Flask app runs and shows a welcome page.

# Initial Design of the Project

### Concept
A simple 3-tier web application where users input text, and the backend returns a bias score.

### Data Flow
1.  User Input: Text box on Homepage.
2.  Flask Controller: Receives text -> Sends to Model Service.
3.  Model Layer: BERT tokenizes text -> Inference -> Returns Probability.
4.  View: Displays "Biased" or "Neutral" based on the score.

### Directory Structure Plan

```text
XJCO2913-Team-Project/
├── app/
│   ├── routes.py      # Flask endpoints
│   ├── model.py       # BERT loading logic (Webb)
│   └── templates/     # HTML files (sfd23)
└── run.py
```

# Sprint 1 Outcomes

to do