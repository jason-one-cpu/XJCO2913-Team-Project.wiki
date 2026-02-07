# Sprint 1 Plan

**Goal**: Set up the development environment and create a "Hello World" version of the app.

### Backlog for Sprint 1

| **Task ID** | **Description**                         | **Assigned To** | **Status** |
| ----------- | --------------------------------------- | --------------- | ---------- |
| 1           | Initialize Repository & Flask structure | Sun             | Done       |
| 2           | Research BERT model loading             | Webb            | Done       |
| 3           | Design UI Wireframe                     | sfd23           | Done       |
| 4           | Set up Team Wiki                        | All             | Done       |

### Definition of Done

- [x] The Github repo is created with `main` and `develop` branches.
- [x] Python virtual environment requirements are frozen in `requirements.txt`.
- [x] The basic Flask app runs and renders the homepage.
- [x] The BERT model loads successfully in the console logs.

# Initial Design of the Project

### Architecture Concept
We followed a Model-View-Controller (MVC) pattern adapted for Flask:
1.  **View**: HTML/Bootstrap templates in `app/templates/`.
2.  **Controller**: Flask routes in `app/routes.py` handle the request.
3.  **Model**: A dedicated `NewsBert` class in `app/models/` handles the AI inference.

### Data Flow
1.  User Input: Text box on Homepage.
2.  Flask Controller: Receives text -> Sends to Model Service.
3.  Model Layer: BERT tokenizes text -> Inference -> Returns Probability.
4.  View: Displays "Biased" or "Neutral" based on the score.

### Directory Structure Plan

```text
XJCO2913-Team-Project/
├── app/
│   ├── __init__.py
│   ├── routes.py
│   ├── models/
│   │   ├── __init__.py
│   │   └── bert_loader.py
│   ├── static/
│   └── templates/
│       ├── base.html
│       └── index.html
├── run.py
└── requirements.txt
```

# Sprint 1 Outcomes

### Summary

Our team successfully completed all planned tasks for Sprint 1. We now have a working application skeleton.

### Results Display

Here is our Running Application (only homepage now):

![Sprint 1 homepage](https://github.com/jason-one-cpu/XJCO2913-Team-Project/blob/develop/docs/imgs/Sprint-1-homepage.png?raw=true)

The milestone of Sprint 1 has been 100% completed!

![milestone-1](https://github.com/jason-one-cpu/XJCO2913-Team-Project/blob/develop/docs/imgs/Sprint-1-milestone.png?raw=true)

### Retrospective

- **What went well**: The decision to split tasks by layers (Frontend/Backend/Model) worked great. Gitflow prevented merge conflicts.
- **Challenges**: We realized the model file is too large for GitHub, so we added it to `.gitignore`. We need to document how to download the model for new developers.



