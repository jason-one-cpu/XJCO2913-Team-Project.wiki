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

### 01 Sprint 1 Review
Sprint 1 Success! The skeleton app is running. Everyone can run the app locally. The repo structure is clean and main/develop branches working well.

However, this is merely just a beginning.

### 02 Critical Design Change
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

### 03 Technical Implications
* **Webb**: Since we are shifting to "Sentiment/Tone Analysis," we don't need to train a new model from scratch. We can use a pre-trained BERT pipeline for Sentiment Analysis (Training-free). It's faster to implement and robust.
* **Sun**: This fits our timeline perfectly.
* **sfd23**: By designing an appropriate front-end visualization scheme, we can transform the emotional orientation of news texts into color coding that users can intuitively perceive.

### 04 Action Items for Sprint 2
- **Sun**: Build the API to accept text and return the sentiment list. (And update the Sprint 2 Plan into the wiki.)
- **Webb**: Replace the dummy model with a real HuggingFace Sentiment Pipeline.
- **sfd23**: Design and implement the UI to highlight text with colors.