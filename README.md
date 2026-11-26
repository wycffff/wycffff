# Hi, I'm Yechuan 👋

**I build AI products that work in the real world** – real-time speech translation, AI that reads engineering drawings, and a voice interview platform. From the first prototype to something people use.

Software developer in Turku, Finland · BEng in ICT (Data Engineering and AI), Turku UAS, December 2026 · ten years of running my own business before software.

🌐 **[wycffff.github.io](https://wycffff.github.io)** · 🗣️ **[silto.fi](https://silto.fi)** · 💼 [LinkedIn](https://www.linkedin.com/in/yechuan-wei-78a9b0292/) · ✉️ wycfff@gmail.com

---

## 🗣️ [Silto](https://silto.fi) – real-time Chinese ⇄ Finnish interpreter

<img src="https://wycffff.github.io/assets/silto-real.webp" alt="Silto live test" width="220" align="right">

Two people, one phone: a Chinese and a Finnish speaker talk face to face – at the doctor's, at school, at an office counter. Speech recognition, an LLM translator and speech synthesis work together in about one second. Very few tools exist for this language pair. **I designed and built the whole product on my own.**

**Hard problems I solved**

- **Finnish speech recognition** – general models misheard everyday Finnish and cut long turns mid-sentence → compared engines on real recordings, chose Speechmatics' real-time medical model, tuned voice detection.
- **Chinese sentence breaking** – no spaces, so a whole passage looked like one word → Unicode word segmentation, full sentences translated together.
- **Jumping text** – only confirmed speech goes to the **OpenAI API** for translation; drafts are display-only; late corrections replace earlier lines.
- **Medical accuracy** – a test set for negations, numbers, doses and units decides the translation model.
- **Which language is being spoken?** – an automatic direction decision, first three layers, then simplified to two (Azure language ID + LLM check) with a leaner server pipeline.

`Flutter` `Node.js` `WebSocket` `Speechmatics` `Azure Speech` `OpenAI API` `PostgreSQL` `Stripe` `Azure` · ≈1 s speech-to-translation · 500+ automated tests

<br clear="right">

---

## 📐 AI that reads engineering drawings · [repo](https://github.com/wycffff/Weld_map_understanding_and_weld_traceability_assistant) · [agent](https://github.com/wycffff/Weld_map_understanding_and_weld_traceability_assistant_agent)

*Internship, CoRe research group, Turku UAS*

| Drawing | Topology | AI intermediate | 3D model |
|:-:|:-:|:-:|:-:|
| <img src="https://wycffff.github.io/assets/weld-1-drawing.webp" height="120"> | <img src="https://wycffff.github.io/assets/weld-2-topology.webp" height="120"> | <img src="https://wycffff.github.io/assets/weld-4-intermediate.webp" height="120"> | <img src="https://wycffff.github.io/assets/weld-5-mesh.webp" height="80"> |

- **No two drawings are alike:** there is no common standard – every company and factory draws its own way, so vision-language models could not reliably find welds on drawings they had never seen. I extract the pipe network as a graph (pipes, bends, junctions), which is the same in every style; on that structure the VLM and OCR read labels and locate welds. Every weld and drawing number found on our test drawings.
- **2D → 3D:** image-to-3D models are transformers trained on photos of real objects – black lines on white paper mean nothing to them. Working back from how they read images, I defined the ideal input picture; a local LLM turns the topology into constraints, FLUX generates that picture and TripoSR builds the 3D model.
- **Field use:** a Telegram agent (OpenAI tool calling) records welds, progress and photos by chat.

---

## 🎙️ AI Interview – from demo to commercial-grade SaaS

*Internship, INSIGHT Lab, Turku UAS · main developer · [product video](https://wycffff.github.io/#interview)*

People answer a questionnaire by speaking; the AI asks follow-up questions within limits staff set and writes the report. I took a simple demo to a product an organisation can run any way its business needs: **local AI (Whisper + Ollama) or cloud APIs, own server, a laptop or Kubernetes (CSC Rahti)**, staff roles, versioned questionnaires, invitation links and QR codes, English and Finnish, PDF / Word / JSON reports, crash-safe jobs, privacy controls and full manuals.

`Next.js` `TypeScript` `PostgreSQL` `Docker` `Whisper` `Ollama` `OpenAI API`

---

## 🪰 [Can a fly brain drive a car?](https://wycffff.github.io/fly-connectome-driving/) – bachelor's thesis

I'm not a biologist – but with AI and machine learning I can explore frontier biology. A neural network built from the real wiring of a fruit-fly brain (176,422 neurons) learns to steer a simulated car from camera images with reinforcement learning – 32 simulators in parallel on one GPU of CSC's Roihu supercomputer, 238 recorded experiments. `PyTorch` `PPO` `CSC Roihu` `Slurm`

---

## 🧰 What I work with

| | |
|---|---|
| **AI** | OpenAI API · agents and tool calling · vision-language models · Ollama · OCR · OpenCV · PyTorch |
| **Speech** | Speechmatics · Azure Speech · Whisper · real-time streaming |
| **Backend and data** | Python · Node.js · FastAPI · Next.js · REST · WebSocket · MQTT · PostgreSQL · SQLite |
| **Apps and deployment** | Flutter · TypeScript · Docker · Azure · Linux · CSC |

Also: [ultrasound 3D reconstruction](https://github.com/wycffff/Local-3D-Reconstruction-and-Time-Indexed-Visualization-of-2D-Ultrasound-Sweeps) · [AIS vessel tracking with an LLM agent](https://github.com/wycffff/ais_vessel_tracking_project)

🇫🇮 Turku · 🏒 TPS season-ticket holder · 🎣 fishing · **Open to software and applied AI roles in Finland**
