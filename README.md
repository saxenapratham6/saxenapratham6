<a href="https://portfolio-omega-lime-27.vercel.app/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <img alt="Pratham Saxena, forward deployed AI engineer. I build AI that reads the fine print." src="./assets/banner-light.svg" width="100%">
  </picture>
</a>

<p align="center">
  <a href="https://portfolio-omega-lime-27.vercel.app/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-2340D9?style=flat-square&logo=vercel&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/prathamsaxena"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:saxenapratham6@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-1a1917?style=flat-square&logo=gmail&logoColor=white"></a>
  <a href="https://medium.com/@saxenapratham"><img alt="Medium" src="https://img.shields.io/badge/Medium-1a1917?style=flat-square&logo=medium&logoColor=white"></a>
  <a href="https://dev.to/pratham_saxena_070e43d77f"><img alt="DEV" src="https://img.shields.io/badge/DEV-1a1917?style=flat-square&logo=devdotto&logoColor=white"></a>
</p>

### About

I'm a forward deployed engineer on the Applied AI team at [Lyzr AI](https://www.lyzr.ai). I sit with enterprise teams, find the document-heavy work that eats their week, and own the system end to end: scoping, agent design, the pipeline around the model, and deployment into the client's own cloud.

How I build: code handles everything that should be repeatable and testable. Models make the judgment calls, return structured output, and get checked against a schema. Every answer ships with the quote and the page it came from, and anything uncertain goes to a person instead of being guessed.

I'm also doing an M.S. in Computer Science at UIUC, where I research multilingual language models and interpretability.

<table>
  <tr><td><b>Building</b></td><td>Production agent systems for enterprise clients on Lyzr Studio, mostly lease and contract review with cited answers</td></tr>
  <tr><td><b>Researching</b></td><td>Multilingual on-policy distillation, and whether RL-trained agents learn real rules or shortcuts</td></tr>
  <tr><td><b>Studying</b></td><td>M.S. Computer Science at the University of Illinois Urbana-Champaign</td></tr>
  <tr><td><b>Ask me about</b></td><td>Agent systems, document AI, RAG and evals, LLM fine-tuning, interpretability</td></tr>
</table>

### Experience

**Full Stack AI Engineer, Applied AI** · Lyzr AI · <sub>Aug 2026 to now</sub><br>
Forward deployed. I design, build and deploy production agent systems for enterprise clients on Lyzr Studio, mostly lease and contract review with cited answers. I also built monitoring for the models on the platform and an on-device meeting assistant for macOS.<br>
<sub>`Lyzr Studio` `AWS Lambda` `Textract` `React` `Swift` `Claude`</sub>

**Agentic AI Research Engineer** · Hinduja Global Solutions · <sub>May 2025 to Aug 2026</sub><br>
Built a six-stage multi-agent pipeline for accounts payable invoices across 40+ enterprise integrations, RAG with hallucination checks, LoRA fine-tuning that cut inference latency about 35%, and a real-time voice AI handling 1,000+ concurrent presales sessions.<br>
<sub>`LangGraph` `MCP` `RAG` `LoRA` `OWL 2` `SPARQL`</sub>

<details>
<summary><b>Earlier</b></summary>
<br>

**Generative AI Research Intern** · LiveAI Dream · <sub>Jun to Aug 2023</sub><br>
Zero-label text classification with KeyClass and BERT on 50,000+ reviews. Tuning lifted accuracy 12% and F1 10%.<br>
<sub>`BERT` `KeyClass` `PyTorch`</sub>

**ML and AI Intern** · Apex Audio · <sub>May 2022 to Apr 2023</sub><br>
TinyML face identification on a Raspberry Pi and audio models tuned for edge devices: 20% better recognition, 25 to 30% lower latency.<br>
<sub>`TinyML` `TensorFlow` `Raspberry Pi`</sub>

</details>

### Research

- **Multilingual on-policy distillation** · UIUC NLP · <sub>ongoing</sub><br>
  Can several teachers, each strong in one language, make one small model better at all of them? Early experiments on Qwen2.5.
- **Do agents learn rules or shortcuts?** · AI Interpretability @ Illinois · <sub>ongoing</sub><br>
  A project I lead: train agents with reward in a traffic sandbox, then use probes and activation patching to see if they learned the actual rule.

### Selected projects

<table>
  <tr>
    <td width="50%" valign="top">
      <b>VisionGuide</b><br>
      <sub>React Native · FastAPI · Gemini</sub><br><br>
      A multimodal assistant for people who are blind or have low vision. Audio answers in under a second, 20+ concurrent sessions, tested on 50+ safety scenarios.
    </td>
    <td width="50%" valign="top">
      <b>Cricket ball tracking</b><br>
      <sub>Computer vision · 3D</sub><br><br>
      Tracks the ball in match video and rebuilds its path in 3D, so a coach can see where a bowler is strong and where they slip.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>Check on Me!</b><br>
      <sub>Flutter · Firebase</sub><br><br>
      A mobile safety app with SMS two-factor sign-in. I compared Firebase Phone Auth and Plivo for the verification flow.
    </td>
    <td width="50%" valign="top">
      <b>AI detective</b> <sub>in progress</sub><br>
      <sub>Computer vision</sub><br><br>
      Computer vision on scene photos, aimed at the likely point of entry and the small clues hiding in clutter.
    </td>
  </tr>
</table>

### Toolkit

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=python,ts,pytorch,react,nextjs,fastapi,swift,flutter,aws,terraform,docker,firebase,git,linux&theme=dark&perline=14">
    <img alt="Python, TypeScript, PyTorch, React, Next.js, FastAPI, Swift, Flutter, AWS, Terraform, Docker, Firebase, Git, Linux" src="https://skillicons.dev/icons?i=python,ts,pytorch,react,nextjs,fastapi,swift,flutter,aws,terraform,docker,firebase,git,linux&theme=light&perline=14">
  </picture>
</p>

<table>
  <tr><td><b>Agents</b></td><td>LangGraph, LangChain, CrewAI, MCP, tool calling, structured outputs, model routing</td></tr>
  <tr><td><b>ML</b></td><td>PyTorch, Hugging Face, LoRA and QLoRA, distillation, GRPO, computer vision</td></tr>
  <tr><td><b>Documents</b></td><td>AWS Textract, OCR pipelines, extraction with citations and confidence scores</td></tr>
  <tr><td><b>Systems</b></td><td>Python, TypeScript, Swift, React, Next.js, FastAPI, AWS, Terraform, Docker</td></tr>
</table>

### Education

- **University of Illinois Urbana-Champaign** · M.S. Computer Science · <sub>expected 2028</sub>
- **San José State University** · B.S. Computer Engineering, magna cum laude · <sub>2026</sub>

---

<p align="center">
  <sub>Working on a hard document problem, an agent system, or interpretability? <a href="mailto:saxenapratham6@gmail.com">I'd like to hear about it.</a></sub><br><br>
  <img alt="Profile views" src="https://komarev.com/ghpvc/?username=saxenapratham6&label=Profile%20views&color=2340d9&style=flat-square">
</p>
