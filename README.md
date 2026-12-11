<div align="center">

# Hi, I'm Vaibhav Shiroorkar

[![Website](https://img.shields.io/badge/My_Portfolio-009688?style=for-the-badge&logoColor=white)](https://vaibhav.shiroorkar.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/vaibhavshiroorkar)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/vaibhavshiroorkar)

</div>

---

## A bit about me

I'm a final-year Electronics and Computer Engineering student at K.J. Somaiya College of Engineering, interested in machine learning and software engineering.

I enjoy building things, but I'm equally interested in understanding how well they actually work. Whether it's checking that every figure [Tickmark](https://github.com/vaibhavshiroorkar/tickmark) pulls from an annual report is really printed on its page, or testing how a [deepfake detector](https://github.com/vaibhavshiroorkar/deepfake-detection) performs on footage it never saw, I like going beyond getting something to work and figuring out why it works, where it fails, and how to make it better.

Right now, I'm focused on deepening my understanding of machine learning and building systems that put it to practical use.

---

## What I work with

<div align="center">

**Languages**

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)

**Libraries**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![NumPy](https://img.shields.io/badge/NumPy-777BB4?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit_learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)

**Backend**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

**Tools**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

---

## Things I've built

<div align="center">

<table width="100%" cellpadding="10">
  <tr>
    <td width="50%" valign="top">

<h3>
  Tickmark
  <img src="https://img.shields.io/badge/dynamic/toml?url=https%3A%2F%2Fraw.githubusercontent.com%2Fvaibhavshiroorkar%2Ftickmark%2Fmain%2Fbackend%2Fpyproject.toml&query=%24.project.version&prefix=v&label=version&style=flat-square&color=1db954" align="right" height="20" />
</h3>
<p align="left">
<b>Annual reports in, checked figures out.</b><br>
Upload a company's annual report and get its key figures, like revenue, profit and EPS, each linked to the page that prints it, with a CSV export. Ask questions and every answer cites its pages. Code checks each number against its page, so a made-up figure is flagged instead of trusted. Scanned reports are read with OCR. Built with FastAPI, React, LangChain, ChromaDB and Gemini.
</p>

<a href="https://github.com/vaibhavshiroorkar/tickmark"><img src="https://img.shields.io/badge/View%20Files-181717?style=for-the-badge&logo=github&logoColor=white" /></a> <a href="https://tickmark-7b8v.onrender.com/"><img src="https://img.shields.io/badge/View%20Project-009688?style=for-the-badge&logoColor=white" /></a>

</td>

    <td width="50%" valign="top">

<h3>
  PaySentry
  <img src="https://img.shields.io/badge/dynamic/toml?url=https%3A%2F%2Fraw.githubusercontent.com%2Fvaibhavshiroorkar%2Fpaysentry%2Fmain%2Fpyproject.toml&query=%24.project.version&prefix=v&label=version&style=flat-square&color=1db954" align="right" height="20" />
</h3>
<p align="left">
<b>A payments API that never loses track of money.</b><br>
Every card payment is recorded in a double-entry ledger. Retries are idempotent, duplicate requests racing each other are caught, and payments stuck after a gateway timeout are recovered. It talks to Stripe in test mode and to two simulated gateways, routing between them with circuit breakers. Built with FastAPI, Postgres and Redis.
</p>

<a href="https://github.com/vaibhavshiroorkar/paysentry"><img src="https://img.shields.io/badge/View%20Files-181717?style=for-the-badge&logo=github&logoColor=white" /></a> <a href="https://paysentry-demo.onrender.com/"><img src="https://img.shields.io/badge/View%20Project-009688?style=for-the-badge&logoColor=white" /></a>

</td>
  </tr>
  <tr>
    <td width="50%" valign="top">

<h3>
  Deepfake Generalization
  <img src="https://img.shields.io/badge/Research-1fa1ff?style=flat-square" align="right" height="20" />
</h3>
<p align="left">
<b>Do deepfake detectors work on footage they never saw?</b><br>
A face model that scores 0.999 ROC AUC on its own test set drops to 0.67 on Celeb-DF. This project tests visual, audio and lip-sync detectors with calibrated fusion, and adds a check that withholds a verdict on unfamiliar video. The demo runs in your browser. Built with PyTorch and ONNX.
</p>

<a href="https://github.com/vaibhavshiroorkar/deepfake-detection"><img src="https://img.shields.io/badge/View%20Files-181717?style=for-the-badge&logo=github&logoColor=white" /></a> <a href="https://huggingface.co/spaces/vaibhavshiroorkar/deepfake-generalization"><img src="https://img.shields.io/badge/View%20Project-009688?style=for-the-badge&logoColor=white" /></a>

</td>

    <td width="50%" valign="top">

<h3>
  Disease Prediction
  <img src="https://img.shields.io/badge/dynamic/toml?url=https%3A%2F%2Fraw.githubusercontent.com%2Fvaibhavshiroorkar%2Fdisease-prediction%2Fmain%2Fpyproject.toml&query=%24.project.version&prefix=v&label=version&style=flat-square&color=1db954" align="right" height="20" />
</h3>
<p align="left">
<b>Six medical models you can inspect.</b><br>
One FastAPI service serves a symptom checker over 41 conditions, risk models for heart disease, diabetes and liver disease, dengue severity, and a malaria cell-image classifier. Every result shows the model's cutoff, how that cutoff did on held-out data, and what it filled in for any blank input. Built with scikit-learn.
</p>

<a href="https://github.com/vaibhavshiroorkar/disease-prediction"><img src="https://img.shields.io/badge/View%20Files-181717?style=for-the-badge&logo=github&logoColor=white" /></a> <a href="https://disease-prediction-f4qa.onrender.com/"><img src="https://img.shields.io/badge/View%20Project-009688?style=for-the-badge&logoColor=white" /></a>

</td>
  </tr>
</table>

</div>

---

## Personal projects

<div align="center">

<table width="100%" cellpadding="10">
  <tr>
    <td width="50%" valign="top">

<h3>
  NoteMax
  <img src="https://img.shields.io/github/package-json/v/vaibhavshiroorkar/notemax?style=flat-square&label=version&color=1db954" align="right" height="20" />
</h3>
<p align="left">
<b>Long-form writing where notes grow into books.</b><br>
A local-first note app. Notes become chapters and export to Word, PDF or EPUB. It syncs through CRDTs, backs up to Google Drive with end-to-end encryption, and has drawing boards and runnable code pages. Runs on the web and as a desktop app. Built with React, TypeScript, Yjs and Tauri.
</p>

<a href="https://github.com/vaibhavshiroorkar/notemax"><img src="https://img.shields.io/badge/View%20Files-181717?style=for-the-badge&logo=github&logoColor=white" /></a> <a href="https://notemax.shiroorkar.com/"><img src="https://img.shields.io/badge/View%20Project-009688?style=for-the-badge&logoColor=white" /></a>

</td>

<td width="50%" valign="top">

<h3>FootMax</h3>
<p align="left">
<b>A football career and management game.</b><br>
Build a player career or manage a club and national team. Play live matches, train, negotiate transfers, and compete in international tournaments. Includes real players and clubs, cloud saves, and a database editor. Runs on Android, iOS and the web. Built with Expo, React Native and TypeScript.
</p>

<a href="https://github.com/vaibhavshiroorkar/footmax"><img src="https://img.shields.io/badge/View%20Files-181717?style=for-the-badge&logo=github&logoColor=white" /></a> <a href="https://footmax.vercel.app/"><img src="https://img.shields.io/badge/View%20Project-009688?style=for-the-badge&logoColor=white" /></a>

</td>
  </tr>
</table>

</div>
