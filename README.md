# quiz-hhss 🧠

Interactive self-assessment test engine for HHSS (Habilidades Sociales / Social Skills in Early Childhood Education).

This repository contains an original self-assessment platform and curated question set created by the repository owner with AI-assisted content generation, validation and refinement workflows.

Part of the DevQuiz-Hub ecosystem.

## 📚 Core Topics Covered

* **UD1 — Habilidades sociales y comunicación:**
  * Social skills vs. situations/attitudes, lifelong learning and cultural adaptation, social competence, self-concept vs. self-esteem, and interpersonal styles (assertiveness, passive/inhibited behavior, aggressive behavior).
  * In-person communication (simultaneous verbal and non-verbal emission-reception), conversation functions, bidirectional feedback, active listening (facilitators vs. barriers such as mind-reading, hearing vs. listening), and communication barriers (semantic and sociocultural).
  * Non-verbal communication (subjective interpretation, precedes verbal contact, functions including replacing words, repeating, regulating interaction, and prevailing over verbal messages when contradictory), gaze, pupil dilation, facial expression styles (such as hermetic expression), Ekman's smile types (mitigating smile, embarrassment/turbation smile, compliance smile), hands visibility, Ekman & Friesen's body movements (emblems, illustrators, adapters), and paralinguistic components (speed, clarity, speaking time, tone/inflection, fluency).
  * Emotional intelligence, helping professional attitudes (patience, empathy, respect for customs/beliefs/preferences, confidentiality, professional boundaries with families), social skills training techniques (instructions, modeling, behavioral rehearsal, feedback, shaping/moldeado, reinforcement), and defense mechanisms: adaptive mechanisms (altruism, affiliation, humor, anticipation, suppression) vs. avoidance/denial mechanisms (denial, projection, rationalization, regression)[cite: 2].

## 🛠️ Data Contract & Logic

This repository implements the standardized architecture of the organization:

* `hhss_questions.json`: Holds the structured question schema (`settings`, `questions` with `single_choice` format, explanatory justifications, and `meta` tags)[cite: 2].
* `quiz.js`: Core asynchronous engine handling in-place shuffling, dynamic data fetching, and client-side state management.
* `index.html`: Zero-dependency SPA frontend built with responsive modern CSS variables.

## 🚀 Live Demo

🔗 https://devquiz-hub.github.io/quiz-hhss/
