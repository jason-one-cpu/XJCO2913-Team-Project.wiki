# Architecture (Design Description) & Data Design

This document outlines the technical design of News Spectrum. It explains how the system is structured (Architecture) and how data flows between the frontend and backend (Data Model).

---

## 1 Design Description (Architecture)

We followed a standard Model-View-Controller (MVC) pattern, adapted for a modern AI-powered web application. The system is designed to be stateless, meaning we analyze text without storing user data, which simplifies the architecture and protects user privacy.

### 1.1 High-Level Architecture
The application consists of three main layers:

1.  **Presentation Layer (Client-Side)**
    * **Tech Stack**: HTML5, CSS3 (Custom + Bootstrap 5), Vanilla JavaScript.
    * **Responsibility**: Handles user input, sends asynchronous requests (AJAX) to the server, and renders the visualization (colored text spans and tooltips).
    * **Key Logic**: The frontend receives a list of analyzed sentences and dynamically calculates the opacity of the background color based on the confidence score.

2.  **Application Layer (Server-Side)**
    * **Tech Stack**: Python (Flask).
    * **Responsibility**: Acts as the API controller. It validates the input, orchestrates the text processing, and formats the output.
    * **Critical Logic (The "Sentence Splitter")**: 
        In Sprint 3, we moved the logic of splitting text from the frontend to the backend. We use the `sentence-splitter` Python library to break long paragraphs into individual sentences *before* sending them to the AI model. This ensures we handle edge cases (like "U.S.A." or "Dr. Smith") correctly, which is harder to do in JavaScript.

3.  **Intelligence Layer (Model-Side)**
    * **Tech Stack**: Hugging Face Transformers, PyTorch.
    * **Model**: `ProsusAI/finbert`.
    * **Responsibility**: Takes a single sentence as input and returns one of three labels (`POSITIVE`, `NEGATIVE`, `NEUTRAL`) along with a confidence score (float).

### 1.2 Data Flow

```mermaid
graph TD
    %% Define Styles
    classDef frontend fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef backend fill:#fff3e0,stroke:#ff6f00,stroke-width:2px;
    classDef model fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;

    %% Nodes
    User([User Input]) --> FE[Frontend Client]
    class FE frontend
    
    subgraph "Client Side (Browser)"
        FE -->|Capture Text| JSON_REQ[JSON Payload]
    end

    JSON_REQ -->|POST /predict| API[Flask API Endpoint]
    class API backend

    subgraph "Server Side (Python/Flask)"
        API -->|Validate| SPLIT[Sentence Splitter Logic]
        class SPLIT backend
        SPLIT -->|List of Sentences| LOOP{Batch Processing}
        class LOOP backend
    end

    subgraph "AI Inference"
        LOOP -->|Input Sentence| BERT[FinBERT Model]
        class BERT model
        BERT -->|Label & Score| LOOP
    end

    LOOP -->|Aggregate Results| JSON_RES[JSON Response List]
    
    JSON_RES -->|Return Data| RENDER[DOM Visualization]
    class RENDER frontend
    
    RENDER -->|Dynamic Styling| DISPLAY([Final Spectrum Display])
    class DISPLAY frontend
```

1.  **User** pastes text -> Clicks "Analyze".
2.  **Frontend** packs text into JSON -> POST `/predict`.
3.  **Backend** checks data -> Splits text into `[Sentence 1, Sentence 2, ...]`.
4.  **Backend** loops through the list -> Calls FinBERT model for each sentence.
5.  **FinBERT** returns Label & Score.
6.  **Backend** packs results into a JSON List -> Returns to Frontend.
7.  **Frontend** loops through list -> Creates HTML elements -> Displays result.

---



## 2 Data Modelling

Since News-Spectrum is a privacy-focused tool, we do not use a persistent database. However, the Data Structure passed between our services is strictly defined to ensure stability.

We treat our API Contract as our data model. The sequence diagram below illustrates the detailed data processing procedure.

```mermaid
sequenceDiagram
    autonumber
    actor User as User
    participant FE as Frontend (Browser)
    participant BE as Backend (Flask API)
    participant AI as FinBERT Model

    Note over User, FE: Presentation Layer
    User->>FE: Pastes text & clicks "Analyze"
    
    Note over FE, BE: JSON Request
    FE->>BE: POST /predict { "text": "Raw Article..." }
    activate BE
    
    Note right of BE: Application Layer
    BE->>BE: Validate Input
    BE->>BE: Split Text into Sentences [s1, s2, s3...]
    
    loop For Each Sentence
        BE->>AI: Predict(sentence)
        activate AI
        Note right of AI: Intelligence Layer
        AI-->>BE: Return { label: "NEGATIVE", score: 0.98 }
        deactivate AI
    end
    
    BE->>BE: Aggregate Results into List
    
    Note over FE, BE: JSON Response (Data Model)
    BE-->>FE: Return JSON Array [ {sentence, label, score}, ... ]
    deactivate BE
    
    FE->>FE: Calculate Opacity (Score - 0.5)
    FE->>FE: Render Colored Spans & Tooltips
    FE-->>User: Display Spectrum Visualization
```

### 2.1 Request Object (Frontend to Backend)
When the client sends a request to the `/predict` endpoint, the data must follow this format:

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `text` | String | Yes | The raw news article or text segment to be analyzed. Must not be empty. |

**Example JSON Payload:**
```json
{
  "text": "The economy is growing fast. However, inflation remains a problem."
}
```

### 2.2 Response Object (Backend to Frontend)

The server returns a List (Array) of objects. Each object represents one analyzed sentence. This structured output allows the frontend to render the "Spectrum" visualization granularly.

| **Field**  | **Type**      | **Description**                                              |
| ---------- | ------------- | ------------------------------------------------------------ |
| `sentence` | String        | The original sentence text (preserved for display).          |
| `label`    | Enum (String) | The sentiment classification. Possible values: `POSITIVE`, `NEGATIVE`, `NEUTRAL`. |
| `score`    | Float         | The confidence score of the model, ranging from 0.0 to 1.0.  |

**Example JSON Response:**

```json
[
  {
    "sentence": "The economy is growing fast.",
    "label": "POSITIVE",
    "score": 0.9421
  },
  {
    "sentence": "However, inflation remains a problem.",
    "label": "NEGATIVE",
    "score": 0.8853
  }
]
```

### 2.3 Data Type Design Decisions

- **Why a List?** We chose to return a list of sentences rather than a single document score because our "Spectrum" feature requires sentence-level highlighting.
- **Why Float for Score?** We keep the raw float (e.g., `0.9421`) instead of rounding it on the server. This gives the frontend designer the flexibility to adjust the color opacity threshold without changing the backend code.
- **Neutral Class**: We explicitly included `NEUTRAL` in our data model (Sprint 3 update) to distinguish objective facts from biased opinions.