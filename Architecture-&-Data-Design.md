# Architecture (Design Description) & Data Design

This document outlines the technical design of News Spectrum. It explains how the system is structured (Architecture) and how data flows among the frontend, backend and the AI Engine (Data Modeling).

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



## 2 Data Modeling

Since News-Spectrum is a privacy-focused tool, we do not use a persistent database. However, our "Data Model" is defined by the strict data contracts between our three main layers: the Client (Frontend), the Server (Backend), and the AI Engine (BERT Model).

We enforce these contracts to ensuring that the frontend display is decoupled from the backend logic, and the backend logic is decoupled from the specific AI model used.

The sequence diagram below illustrates the detailed data processing procedure.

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

### 2.1 Frontend-Backend Interface

This interface uses JSON over HTTP. It manages the communication between the user's browser and the Flask server.

#### 2.1.1 Request Payload (Client -> Server)

When the user clicks "Analyze", the frontend sends a `POST` request to the `/predict` endpoint.

| **Field** | **Type** | **Required** | **Description**                                   |
| --------- | -------- | ------------ | ------------------------------------------------- |
| `text`    | String   | Yes          | The raw, full-length news article to be analyzed. |

**Example JSON:**

```json
{
  "text": "The economy is growing fast. However, inflation remains a problem."
}
```

#### 2.1.2 Response Payload (Server -> Client)

The server processes the text and returns a List (Array) of objects. Each object represents one analyzed sentence. This structure allows the frontend to render the "Spectrum" visualization granularly.

| **Field**  | **Type** | **Description**                                              |
| ---------- | -------- | ------------------------------------------------------------ |
| `sentence` | String   | The segmented sentence text (preserved for display).         |
| `label`    | String   | The sentiment classification. Values: `POSITIVE`, `NEGATIVE`, `NEUTRAL`. |
| `score`    | Float    | The confidence score (0.0 - 1.0) used to calculate opacity.  |

**Example JSON:**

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

### 2.2 Backend-Model Interface (Internal Pipeline)

This interface is implemented as a Python Function Call within the `NewsBert` class. Although it is internal, we treat it as a strict data contract. This allows us to swap the underlying AI model without breaking the backend application logic, as long as the output format remains consistent.

#### 2.2.1 Model Input (Backend -> AI)

After the Sentence Splitter breaks down the full article, the backend passes individual sentences to the model one by one.

- **Input Data**: A single string (Sentence).
- **Constraint**: The string length should be under 512 tokens (handled by the `Transformers` pipeline's truncation).

#### 2.2.2 Model Output (AI -> Backend)

The `NewsBert.predict()` method returns a standardized dictionary, regardless of the raw output format of the underlying Hugging Face pipeline.

| **Key** | **Type** | **Description**                                              |
| ------- | -------- | ------------------------------------------------------------ |
| `label` | String   | Standardized to uppercase (`POSITIVE`, `NEGATIVE`, `NEUTRAL`) to ensure frontend compatibility. |
| `score` | Float    | The raw probability score from the softmax layer.            |

**Internal Data Structure Example:**

```Python
{
    "label": "NEUTRAL",
    "score": 0.9876
}
```