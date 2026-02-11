# Welcome to Our Team Project

This is the documentation hub for our software engineering project: **News-Spectrum**.

## Project Description

News-Spectrum is a web application designed to visualize the emotional tone of news articles. Our tool analyzes news text to identify sentiment patterns—specifically distinguishing between positive, negative, and neutral language. Instead of offering a black-box conclusion, the application uses dynamic text highlighting to show the reader exactly where the emotional charge lies within the article. This makes the emotional orientation of a report appear like a spectrum showing to the user. This project is built with a Python Flask backend and a Hugging Face BERT model, and the frontend UI is built with Bootstrap and JavaScript.

## Design Philosophy: The Human in the Loop

In an era of powerful Large Language Models (LLMs), a common question we faced during our design phase was: "Why not simply call an LLM API to ask if an article is biased?" While that approach might be technically simpler, we deliberately chose a different path rooted in HCI principles.

We believe that labeling a news article as "biased" is a subjective judgment that should ultimately remain with the reader, not an algorithm. Even the most advanced LLMs are trained on massive, uncurated datasets that inherently carry their own embedded values and biases. If we relied on an LLM to judge bias, we would simply be replacing one form of opacity with another, asking users to trust a "black box" that may not be objective itself.

By contrast, our approach uses a specialized BERT model trained specifically on sentiment—a language feature that is more objective and measurable than "bias." We treat our software as a supportive instrument rather than an authoritative agent. News-Spectrum acts strictly as a lens to reveal the raw emotional coloring of the language used in journalism. By visualizing these patterns transparently, we empower the user to act as the final judge.

## Navigation

- [User Manual](https://github.com/jason-one-cpu/XJCO2913-Team-Project/wiki/User-Manual)
- [Architecture & Data Design](https://github.com/jason-one-cpu/XJCO2913-Team-Project/wiki/Architecture-&-Data-Design)
- [Project Backlog & Status](https://github.com/jason-one-cpu/XJCO2913-Team-Project/wiki/Project-Backlog-&-Status)
- [Sprint 1](https://github.com/jason-one-cpu/XJCO2913-Team-Project/wiki/Sprint-1)
- [Sprint 2](https://github.com/jason-one-cpu/XJCO2913-Team-Project/wiki/Sprint-2)
- [Sprint 3](https://github.com/jason-one-cpu/XJCO2913-Team-Project/wiki/Sprint-3)
- [Testing Process](https://github.com/jason-one-cpu/XJCO2913-Team-Project/wiki/Testing-Process)
- [Team Members](https://github.com/jason-one-cpu/XJCO2913-Team-Project/wiki/Team-Members)
- [Meeting Minutes](https://github.com/jason-one-cpu/XJCO2913-Team-Project/wiki/Meeting-Minutes)