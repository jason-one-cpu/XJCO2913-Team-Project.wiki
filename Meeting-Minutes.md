# Meeting Log

## Meeting 01: Project Kick-off

**Date:** 2026-02-05
**Attendees:** Sun, Webb, sfd23
**Type:** Online

### Notes

* **Project Idea Brainstorming**:
    * Sun: E-commerce? (Team thought it's too basic/boring).
    * Webb: Something with AI. Maybe generic sentiment analysis? Or "Fake News" detector?
    * **Group Decision**: Let's go with the NewsBias Lens idea. Analyzing news for bias feels relevant.
    * sfd23: Can visualize the output with charts/colors.

* **Tech Stack**:
    * Python 3.10 + Flask
    * Model: HuggingFace BERT (Webb's suggestion)
    * Frontend: Bootstrap + Jinja2 templates (Keep it simple)

* **Role Assignments**:
    * Webb usually does frontend, sfd23 usually does algorithms.
    * Plan: We decided to SWAP roles to learn something new.
    * **Webb** -> Model/AI
    * **sfd23** -> Frontend/Design
    * **Sun** -> Backend/Repo Manager



## Meeting 02: Sprint 2 Planning

**Date:** 2026-02-07
**Attendees:** Sun, Webb, sfd23
**Type:** Online

### (1) Sprint 1 Review
Sprint 1 Success! The skeleton app is running. Everyone can run the app locally. The repo structure is clean and main/develop branches working well.

However, this is merely just a beginning.

### (2) Critical Design Change
* **sfd23 raised a concern**:
    * "If our AI directly labels an article as 'BIASED', isn't that bias in itself?"
    * From an HCI perspective, we shouldn't take control away from the user. We should provide data, not judgments.
* **Sun**: Agreed. It's better to show evidence rather than a conclusion.
* **Webb**: Agreed, too.
  
* **Sun**: This also demonstrates a design philosophy of "human in the loop" in the HCI field, which can serve as support for our project concept. We can well explain why we don't directly call the LLMs API.
  
* **New Idea**:
    * Instead of a "Bias Score," we classify sentences into Positive, Negative, or Neutral.
    * Users can see the color of the text. If an article is full of strong red/green, the user can decide if it's biased.
* **Decision**: Rename the tool to **"News-Spectrum"**.

### (3) Technical Implications
* **Webb**: Since we are shifting to "Sentiment/Tone Analysis," we don't need to train a new model from scratch. We can use a pre-trained BERT pipeline for Sentiment Analysis (Training-free). It's faster to implement and robust.
* **Sun**: This fits our timeline perfectly.
* **sfd23**: By designing an appropriate front-end visualization scheme, we can transform the emotional orientation of news texts into color coding that users can intuitively perceive.

### (4) Action Items for Sprint 2
- **Sun**: Build the API to accept text and return the sentiment list. (And update the Sprint 2 Plan into the wiki.)
- **Webb**: Replace the dummy model with a real HuggingFace Sentiment Pipeline.
- **sfd23**: Design and implement the UI to highlight text with colors.



## Meeting 03: Sprint 3 Plan & The "Highlight" Upgrade

**Date:** 2026-02-09
**Attendees:** Sun, Webb, sfd23
**Type:** Online

### (1) Sprint 2 Review
The MVP works! We can input text and get a "Positive/Negative" result.

However, we raised some problems:

* **sfd23**: The current result is too simple. For a long article, just one label isn't enough info. Users can't see which part is biased.
* **Webb**: The current model only outputs POSITIVE or NEGATIVE. It forces everything into two boxes, even neutral sentences. It lacks a middle area.

### (2) Brainstorming Sprint 3
* **sfd23**: We need to visualize the structure of the article, sentence by sentence.
* **Sun**: We should split the text into sentences on the backend.
* **Webb**: I need to find a better model. The current one doesn't support "Neutral." I need to research BERT models to see if we can use one for 3-class classification.
* **sfd23**: Instead of one big badge, I want to highlight the text itself. Like a highlighter pen. Green opacity for positive, Red opacity for negative.
* **Sun**: It might be the final polish. We hope that this version of the software will meet the final functional expectations.

### (3) Actions for Sprint 3
1.  **Backend**: Implement sentence splitting logic (Sun).
2.  **AI-Model**: Find and swap to a 3-class model (Positive/Negative/Neutral) (Webb).
3.  **Frontend**: Render the text with dynamic background colors (sfd23).



## Meeting 04: Sprint 3 Review & Final Push

**Date:** 2026-02-11
**Attendees:** Sun, Webb, sfd23
**Type:** Online

### (1) Sprint 3 Review
* **sfd23**: Showed the new UI with the "Spectrum" visualization.
* **Webb**: The tooltip following the mouse is super smooth. The opacity logic (darker color = higher confidence) makes it look very professional.
* **Sun**: The sentence splitting on the backend works perfectly with the frontend loop. No bugs found so far in manual testing.
* **Conclusion**: Feature development is complete. The app is ready.

### (2) Gap Analysis
* **Sun**: We still have two tasks to complete
    1.  **Testing**: We need to implement automated tests.
    2.  **Wiki Documentation**: We need an User-Manual section.

### (3) Action Plan
* **Sun**: I will set up the `unittest` framework and write API tests for the backend.
* **Webb**: I'll add a test for the Model loader to prove FinBERT loads correctly.
* **sfd23**: I'll test the Web App on different browsers and start writing the User Manual on Wiki.