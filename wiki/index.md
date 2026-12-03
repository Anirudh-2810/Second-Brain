# Second Brain — Knowledge Base Index

> Master catalog of the BTech Knowledge Base (K.J. Somaiya / KJSCE).
> Organized by **Semester** and **Course Code**. Append every change to [[log]].

## How to Use
- Each `## Semester N` section lists course pages under **Courses** (concept nodes + unit pages).
- **Labs** and **Assessments** are cataloged under their own subheadings per semester.
- Course pages live in `/wiki/courses/`, labs in `/wiki/labs/`, assessments in `/wiki/assessments/`.
- Add courses under the correct semester header when ingesting new source material.


## 🗂 Domain Map

| Ask about… | Scan folder | Hub |
|---|---|---|
| 💼 Business / career / trading | `wiki/01-Areas/Business/` | [[01-Areas/Business/INDEX]] |
| 💻 Coding / DSA / case studies | `wiki/01-Areas/Programming/` | [[01-Areas/Programming/INDEX]] |
| 🤖 AI / ML / data science | `wiki/01-Areas/AI-Data/` | [[01-Areas/AI-Data/INDEX]] |
| ⚙️ Engineering coursework | `wiki/01-Areas/Engineering/` | [[01-Areas/Engineering/INDEX]] |
| ⚡ Basic Electrical Engineering (BEE) | \wiki/01-Areas/Engineering/BEE/\ | [[01-Areas/Engineering/BEE/INDEX|BEE INDEX]] |
| ✈️ Aeromodelling — Team Onyx Round-1 | \wiki/01-Areas/Engineering/aeromodelling/\ | [[01-Areas/Engineering/aeromodelling/INDEX|Aeromodelling INDEX]] |
| 🤖 Nexus Robotics — club coding interview | \wiki/01-Areas/Engineering/nexus-robotics/\ | [[01-Areas/Engineering/nexus-robotics/INDEX|Nexus Robotics INDEX]] |
| 🔌 Arduino / microcontrollers (beginner) | \wiki/01-Areas/Engineering/arduino-microcontrollers/\ | [[01-Areas/Engineering/arduino-microcontrollers/INDEX|Arduino Tutorial Series INDEX]] |
| 🧠 Self-dev / habits | `wiki/01-Areas/Self-Dev/` | [[01-Areas/Self-Dev/INDEX]] |
| 🔨 My builds | `wiki/00-Current-Projects/` | [[00-Current-Projects/INDEX]] |
| 🗺 All roadmaps | — | [[01-Areas/Roadmaps/INDEX]] |
| 📚 Papers / academic databases / reference catalogs | `wiki/02-Resources/` | [[02-Resources/academic-databases/INDEX|Academic DBs INDEX]] |

Browser dashboard: `index.html` (regenerate: `python .scripts/generate-index.py`).

---

## Semester 1

### Courses
- **316U06C107 Structured Programming Methodology (SPM) — 2026-27 (30h, CO1-CO4):**
  - [[01-Areas/Engineering/SPM/syllabus-316U06C107|Syllabus Hub (all modules)]] — 4 modules, CO map, books (source: [[raw-sources/SPM_Syllabus_316U06C107]])
  - [[01-Areas/Engineering/SPM/lesson-plan-2026-27|Lesson Plan 17 Aug–4 Dec 2026]] — 16 weeks, MSE/OST, Diwali, quiz
  - Concepts: [[01-Areas/Engineering/SPM/module-1-spm-c-basics|M1 SPM/C Basics (SDLC, compile, memory)]] · [[01-Areas/Engineering/SPM/module-2-program-control-functions|M2 Control (branching/loops, flag concept, counting loops, documentation)]] · [[01-Areas/Engineering/SPM/module-3-arrays-strings|M3 Module Hub]] · [[01-Areas/Engineering/SPM/module-3-arrays|**M3.1a Arrays 1D**]] · [[01-Areas/Engineering/SPM/module-3-arrays-2d|**M3.1b Arrays 2D/matrices**]] · [[01-Areas/Engineering/SPM/spm-array-question-bank|**M3.1 Array Exam Bank (107 Qs)**]] · [[01-Areas/Engineering/SPM/module-3-strings|**M3.2 Strings + strcpy drill**]] · [[01-Areas/Engineering/SPM/module-4-user-defined-functions|M4.1 UDFs/Recursion]] · [[01-Areas/Engineering/SPM/module-4-structures-unions-pointers|M4.2-4.3 Structs/Unions/Pointers/File Handling]] · Cram: [[01-Areas/Engineering/SPM/c-programming-master-study-guide|Master Study Guide]] · [[01-Areas/Engineering/SPM/formula-sheet-spm|Formula Sheet (Syntax)]]
  - Sem-1 drive ingest (faculty PPTs + drills): [[01-Areas/Engineering/SPM/spm-module1-faculty-companion|M1 Faculty Companion]] · [[01-Areas/Engineering/SPM/spm-module2-faculty-companion|M2 Faculty Companion]] · [[01-Areas/Engineering/SPM/spm-practice-bank-module1|M1 Practice Bank (30 Q)]] · [[01-Areas/Engineering/SPM/spm-practice-bank-module2|M2 Practice Bank (30 Q)]] · [[01-Areas/Engineering/SPM/spm-quiz-bank|Quiz Bank (M1+M2 timed sets)]] · [[01-Areas/Engineering/SPM/spm-lab-exp1-exp2-guides|EXP1/EXP2 Guides + CodeBlocks Setup]]
  - **2026-10-02 ingest (all 16 `SPM Lab` + `SPM Lecture` files closed):** [[01-Areas/Engineering/SPM/spm-lab-exp3-4-5-guides|EXP3/4/5 Guides]] — from 8 faculty PPTX decks (208 slides) + 2 handouts + 5 lab records. M1 decks text-diffed: 2 identical, 2 cosmetic, 1 real change (bitwise dropped from scope), 1 superseded AY 2025-26 deck quarantined.

### CAD self-study (Engineering Drawing)
- [[01-Areas/Engineering/engineering-drawing/solidworks/INDEX|SolidWorks track]] — 27 pages, 154 ingested videos, primary design/portfolio skill
- [[01-Areas/Engineering/engineering-drawing/fusion/INDEX|Fusion track]] — **scoped complement**: free Education licence, browser+desktop, CAM/3MF for the Arduino → 3D-printing → robotics hardware thread. Deliberately not a second full CAD track
  - [[01-Areas/Engineering/engineering-drawing/fusion/fusion-advanced-parametric-track|Fusion Advanced — parametric track + 8 showable projects]] — for AutoCAD users: parameters/equations, Body vs Component, shell/ribs, Check + 3MF + hole-tower
  - **Fusion course dump** (PTS CAD EXPERT 4h44m, Hindi audio): [[01-Areas/Engineering/engineering-drawing/fusion/fusion-course-part1-setup-sketch|1 · Setup + Sketch]] · [[01-Areas/Engineering/engineering-drawing/fusion/fusion-course-part2-features-assembly|2 · Features + Assembly]] · [[01-Areas/Engineering/engineering-drawing/fusion/fusion-course-part3-sheetmetal-output|3 · Sheet Metal + Output]] — transcript: `raw-sources/youtube-transcript-fusion-360-complete-pts-cad-expert.txt`

### Robotics club recruitment (interview prep)
- [[01-Areas/Engineering/nexus-robotics/INDEX|Nexus Robotics — Coding Interview Prep]] — 2026-10-06 club round. 60-question embedded theory bank with a core-15 last-hour list ([[01-Areas/Engineering/nexus-robotics/nexus-theory-rapidfire]]), 12 timed live-coding drills in C and Python ([[01-Areas/Engineering/nexus-robotics/nexus-embedded-coding-drills]]), and a tiered fallback ladder for short/fragmented prep plus rig logistics ([[01-Areas/Engineering/nexus-robotics/nexus-interview-fallbacks]]). Hardware viva from the component sheet: [[01-Areas/Engineering/nexus-robotics/nexus-components-viva-level1|Level 1]] + [[01-Areas/Engineering/nexus-robotics/nexus-components-viva-level2|Level 2]]; ABU Robocon 2027 rulebook viva: [[01-Areas/Engineering/nexus-robotics/nexus-robocon-rulebook-viva]]. Sibling pack for the earlier Onyx round: [[01-Areas/Engineering/aeromodelling/INDEX|Team Onyx]].

### Arduino & embedded fundamentals (self-study)
- [[01-Areas/Engineering/arduino-microcontrollers/INDEX|Jeremy Blum Arduino Tutorial Series — Episodes 1-10]] — beginner-friendly (ELI5) episode notes with annotated code, Mermaid flowcharts, circuit diagrams, and cross-links. Covers IDE/Blink ([[01-Areas/Engineering/arduino-microcontrollers/ep01-getting-acquainted|Ep1]]), buttons/PWM/functions ([[01-Areas/Engineering/arduino-microcontrollers/ep02-buttons-pwm-functions|Ep2]]), EE basics ([[01-Areas/Engineering/arduino-microcontrollers/ep03-electrical-basics|Ep3]]), analog inputs ([[01-Areas/Engineering/arduino-microcontrollers/ep04-analog-inputs|Ep4]]), motors/transistors ([[01-Areas/Engineering/arduino-microcontrollers/ep05-motors-transistors|Ep5]]), serial + Processing ([[01-Areas/Engineering/arduino-microcontrollers/ep06-serial-processing|Ep6]]), I2C ([[01-Areas/Engineering/arduino-microcontrollers/ep07-i2c-communication|Ep7]]), SPI ([[01-Areas/Engineering/arduino-microcontrollers/ep08-spi-interfaces|Ep8]]), wireless/XBee ([[01-Areas/Engineering/arduino-microcontrollers/ep09-wireless-communication|Ep9]]), interrupts + hardware debouncing ([[01-Areas/Engineering/arduino-microcontrollers/ep10-interrupts-debouncing|Ep10]]). **Revision & test (Ep1–5):** [[01-Areas/Engineering/arduino-microcontrollers/revision-ep01-ep05-test|arduino ep01-05 revision + self-test]]. **Viva prep (Ep1–5):** [[01-Areas/Engineering/arduino-microcontrollers/viva-recap-ep01-ep05|concepts/glossary/oral Q&A]] + [[01-Areas/Engineering/arduino-microcontrollers/viva-programs-ep01-ep05|all 9 programs + demo checklists]]. **Revision & test (Ep6–10):** [[01-Areas/Engineering/arduino-microcontrollers/revision-ep06-ep10-test|arduino ep06-10 revision + self-test]]. **Viva prep (Ep6–10):** [[01-Areas/Engineering/arduino-microcontrollers/viva-recap-ep06-ep10|concepts/glossary/oral Q&A]] + [[01-Areas/Engineering/arduino-microcontrollers/viva-programs-ep06-ep10|all programs + demo checklists]]. **Hardware reference:** [[01-Areas/Engineering/arduino-microcontrollers/arduino-uno-hardware-reference|all pins, VDR, DC motors, power + per-episode connections]]. **Wired two-Arduino serial:** [[01-Areas/Engineering/arduino-microcontrollers/two-arduino-serial-communication|UART link, framing, handshakes, practice problems]].


### Labs
- [[01-Areas/Engineering/SPM/lab-ca-and-experiments|SPM Lab CA 50 — EXP1-8 + Assignments (rubric, attendance, schedule)]] — covers all 10 experiments per [[raw-sources/SPM_FY_List_Exp_2026-27]] (Weeks 3-15) + buffer weeks

### Assessments
- [[01-Areas/Engineering/SPM/assessment-guide-ese-ost-quiz|SPM Assessment Guide — ESE 50 (Sec A/B Q1-Q4b) + OST 15 + Quiz 15]] — sources: [[raw-sources/SPM_ESE_Pattern_316U06C107]] · [[raw-sources/SPM_LAB_CA_2026-27]]
- Lab CA components: EXP & Assignments 15 + Attendance 5 + OST 15 (MSE 26-30 Oct) + Quiz 15 (30 Nov-4 Dec)
- **MSE prep (subject-wise, starting 26 Oct 2026):** [[01-Areas/Engineering/plans/mse-study-method|study method (units, not hours)]] · [[01-Areas/Engineering/plans/mse-2026-10-26-5-day-plan|final-stretch plan]] · packs: [[01-Areas/Engineering/engineering-math/mse-revision-am1|Maths M1-3]] · [[01-Areas/Engineering/engineering-chem/mse-revision-chem-m1-water|Chem M1 water/hardness]] · [[01-Areas/Engineering/engineering-physics/mse-revision-physics-lasers-slit|Physics lasers + slit]] · [[01-Areas/Engineering/engineering-physics/mse-revision-physics-m1-optics|Physics M1 optics]] · decks: [[01-Areas/Engineering/engineering-math/mse-flashcards-am1|Maths]] · [[01-Areas/Engineering/engineering-chem/mse-flashcards-chem-m1|Chem]] · [[01-Areas/Engineering/engineering-physics/mse-flashcards-physics|Physics]] · tests: [[01-Areas/Engineering/engineering-math/mse-recall-test-am1|Maths]] · [[01-Areas/Engineering/engineering-chem/mse-recall-test-chem-m1|Chem]] · [[01-Areas/Engineering/engineering-physics/mse-recall-test-physics|Physics]] · [[01-Areas/Engineering/engineering-physics/mse-recall-test-physics-m1-optics|Physics M1 optics]] · past papers (raw-sources/midsems-pyp.pdf bundle): [[01-Areas/Engineering/engineering-chem/mse-past-paper-chem-2025-solved|Chem 2025]] · [[01-Areas/Engineering/engineering-math/mse-past-paper-am1-2025-solved|AM-I 2025]] · [[01-Areas/Engineering/engineering-physics/mse-past-paper-physics-2025-solved|Physics 2025]] · [[01-Areas/Engineering/BEE/mse-past-paper-bee-2025-solved|BEE 2025]]

- **Engineering Physics:**
  - [[01-Areas/Engineering/engineering-physics/overview|Module Hub]] — the 4 modules, revision-surface routing, cross-module bridges, source-gap backlog
  - **Revision first:** [[01-Areas/Engineering/engineering-physics/lasers-quick-ref|**Lasers rapid revision**]] · [[01-Areas/Engineering/engineering-physics/module-2-fiber-optics|**Optical fibres — faculty notes**]] · [[01-Areas/Engineering/engineering-physics/module-2-laser-fibre-question-bank|**Module 2 question bank (30 theory Qs + 40 numericals, worked)**]] · [[01-Areas/Engineering/engineering-physics/thin-film-interference-revision|Thin-film interference]] · [[01-Areas/Engineering/engineering-physics/module-1-addendum-sem1-numericals-derivations|M1 addendum]]
  - Deep theory: [[01-Areas/Engineering/engineering-physics/module-1-optics-interference-diffraction|M1 Optics]] · [[01-Areas/Engineering/engineering-physics/module-2-optoelectronics-lasers-fiber-optics|M2 Lasers & Fibre]] · [[01-Areas/Engineering/engineering-physics/module-3-quantum-mechanics|M3 Quantum Mechanics]] · [[01-Areas/Engineering/engineering-physics/module-4-semiconductors-electromagnetism|M4 Semiconductors & EM]]
  - Source inventory: [[01-Areas/Engineering/engineering-physics/source-map-physics-sem1|Sem-1 source map]]
  - ⚠️ *Gaps: no revision sheet for M1/M3/M4, no physics-lab write-up (manual never opened), 132 image-only photonics slide pages blocked on OCR.*

## Semester 2

### Courses
- _(none ingested yet)_

### Labs
- _(none yet)_

### Assessments
- _(none yet)_

## Semester 3

### Courses
- _(none ingested yet)_

### Labs
- _(none yet)_

### Assessments
- _(none yet)_

## Semester 4

### Courses
- _(none ingested yet)_

### Labs
- _(none yet)_

### Assessments
- _(none yet)_

## Semester 5

### Courses
- _(none ingested yet)_

### Labs
- _(none yet)_

### Assessments
- _(none yet)_

## Semester 6

### Courses
- _(none ingested yet)_

### Labs
- _(none yet)_

### Assessments
- _(none yet)_

## Semester 7

### Courses
- _(none ingested yet)_

### Labs
- _(none yet)_

### Assessments
- _(none yet)_

## Semester 8

### Courses
- _(none ingested yet)_

### Labs
- _(none yet)_

### Assessments
- _(none yet)_

---

## Cross-Cutting Modules

> Skill/topic clusters that are not tied to a single semester or course code.

### Programming & Computer Science
> Source: [[raw-sources/youtube_transcript.txt]] + 5 timestamped transcripts + JSON in `/raw-sources/`. One-page digest: vault-root `NOTES.md`.
> Main catalog: `[[wiki/index#programming--computer-science|Programming & CS in the modules catalog]]`.
- **[[01-Areas/Programming/overview|Programming — Theme Overview & Synthesis]]** — the 5-video "PROGRAM" operating loop + concept map + reading order (start here).
- **[[01-Areas/Programming/cs50/index|Harvard CS50x — Full Course Notes]]** — Scratch · C · Arrays · Algorithms · Memory · Data Structures · Python · SQL · HTML/CSS/JS · Flask · Cybersecurity + [[01-Areas/Programming/cs50/problem-sets|PSet catalog]]. The practiced, 11-week embodiment of the fundamentals.
- **[[01-Areas/Programming/cryptography/index|Cryptography — Ciphers & Cryptanalysis]]** — polyalphabetic theory + a full 3-page [[01-Areas/Programming/cryptography/enigma-machine-deep-dive|Enigma study]]: [[01-Areas/Programming/cryptography/enigma-machine-deep-dive|machine mechanics & key space]], [[01-Areas/Programming/cryptography/enigma-rotor-math|rotor mathematics (permutations, involutions, no-self-cipher)]], [[01-Areas/Programming/cryptography/enigma-bombe-and-codebreaking|the Bombe & codebreaking]]. Source: Veritasium 47:41.
- **[[01-Areas/Programming/programming-cs-fundamentals|CS Fundamentals (21-segment deep dive)]]** — syntax, variables, conditionals, arrays, loops, errors, debugging, functions, imports, recursion, searching, pseudocode, language choice.
- **[[01-Areas/Programming/math-for-programming|Why Programming Needs Math]]** — the ASCII donut: rotation matrices, dot-product shading, the "1% math edge."
- **[[01-Areas/Programming/mathematics-of-creativity|The Mathematics of Creativity]]** — Genius = attempts × combinations × time × (chaos−order).
- **[[01-Areas/Programming/winning-in-tech-art-of-winning|The Art of Winning in Tech]]** — surfer vs spectator, build-first, visible work, short feedback loops.
- **[[01-Areas/Programming/learn-python-fast-system|Learn Python FAST — 6-Step System]]** — one course, embrace discomfort, AI-as-tutor, Codewars/Python Tutor, 30 Days of Python, build a SaaS.
- **[[01-Areas/Programming/programming-flowcharts|Programming — Master Flowcharts]]** — learning / debug / build loops (Mermaid + ASCII).
- **[[01-Areas/Programming/SAAS_BUILD_NOTES|SaaS Build Notes — JS Mastery LMS Course]]** — architectural roadmap, error mitigation matrix, 7-day execution plan, 10 vertical micro-SaaS concepts from the 3:56h Next.js/Supabase/Clerk/Stripe/Vapi course (XUkNR-JfHwo).

### Artificial Intelligence & Machine Learning
- Source: **5 Minutes Engineering — "Complete AI Artificial Intelligence in One Shot"** (Shridhar Mankar) — 9-hour YouTube course; video + playlist + video→module mapping in the hub.
- Main catalog: `[[wiki/index#ai--ml-cross-cutting|AI / ML in the modules catalog]]`.
- **[[01-Areas/AI-Data/ai/index|AI — Module Hub]]** — complete study library: syllabus map, reading order, video→module mapping (start here).
- **[[01-Areas/AI-Data/ai/AI_MASTER_NOTES|AI Master Notes]]** — one-file master notes across all 6 modules (tables, diagrams, quick-revision summary).
- **[[01-Areas/AI-Data/ai/sub-notes/MODULE_1_AI_FOUNDATIONS_AGENTS|Module 1 — AI Foundations & Agents]]** — AI vs human intelligence, AI⊇ML⊇DL⊇NLP, PEAS, agent architecture, 5 agent types.
- **[[01-Areas/AI-Data/ai/sub-notes/MODULE_2_PROBLEM_SOLVING_SEARCH|Module 2 — Problem Solving & Search]]** — BFS/DFS/UCS/IDDFS, A* & AO*, minimax & alpha-beta, CSP backtracking & AC-3.
- **[[01-Areas/AI-Data/ai/sub-notes/MODULE_3_KNOWLEDGE_REPRESENTATION_LOGIC|Module 3 — Knowledge Representation & Logic]]** — propositional & FOL, resolution & CNF, unification, chaining, semantic networks.
- **[[01-Areas/AI-Data/ai/sub-notes/MODULE_4_FUZZY_LOGIC|Module 4 — Fuzzy Logic]]** — fuzzy sets, membership functions, FIS, Mamdani vs Sugeno, defuzzification, worked examples.
- **[[01-Areas/AI-Data/ai/sub-notes/MODULE_5_PLANNING_NEURAL_NETWORKS|Module 5 — Planning & Neural Networks]]** — STRIPS & partial-order planning; perceptrons, MLP, backprop derivation.
- **[[01-Areas/AI-Data/ai/sub-notes/MODULE_6_GENETIC_ALGORITHMS|Module 6 — Genetic Algorithms]]** — GA lifecycle, selection/crossover/mutation, schema theory, worked examples.

### Robotics & ROS2
> Source: docs.ros.org + design.ros2.org + docs.nav2.org (deep web research, 2026-08-17): distro cadence (Jazzy/Lyrical LTS), ROS2 architecture (nodes/topics/services/actions), DDS/QoS/discovery, tf2 + Nav2.
> Main catalog: `[[wiki/index#robotics--ros2-cross-cutting|Robotics & ROS2 in the modules catalog]]`.
- **[[01-Areas/Engineering/robotics/index|Robotics & ROS2 — Module Hub]]** — reading order, module map, autonomy-stack diagram (start here).
- **[[01-Areas/Engineering/robotics/overview|Robotics — Overview & Mental Model]]** — the sense–plan–act loop, robot anatomy, software stack, vault connections.
- **[[01-Areas/Engineering/robotics/robotics-fundamentals|Robotics Fundamentals]]** — sensors, actuators, kinematics, PID/MPC, Kalman/AMCL, SLAM, motion planning, perception.
- **[[01-Areas/Engineering/robotics/ros2-architecture|ROS2 Architecture]]** — nodes · topics · services · actions · parameters · executors; ROS1 vs ROS2.
- **[[01-Areas/Engineering/robotics/ros2-communication|ROS2 Communication]]** — DDS, QoS policies & profiles, discovery, domain ID, middleware vendors.
- **[[01-Areas/Engineering/robotics/ros2-installation-setup|Installation & Setup]]** — distro pick (Jazzy), install, colcon workspace, first package.
- **[[01-Areas/Engineering/robotics/ros2-beginner-guide|Beginner Guide]]** — turtlesim → publisher/subscriber → services/actions → tf2 → rviz2 → Gazebo → Nav2, with commands.
- **[[01-Areas/Engineering/robotics/worked-example-odom-ekf|Worked Example — Odometry + EKF]]** — differential-drive odometry + 2D EKF fully implemented in rclpy, with a fake-robot simulator and verification.
- **[[01-Areas/Engineering/robotics/ros2-tools-debugging|Tools & Debugging]]** — `ros2` CLI introspection, rqt/rviz2, rosbag, tf2 tools, Nav2 debug pipeline.
- **[[01-Areas/Engineering/robotics/ros2-cheatsheet|ROS2 Cheat Sheet]]** — every command on one page.

### Object-Oriented Programming (Python)
> Source: Python official docs (Tutorial §9 Classes, Data Model, PEP 557/dataclasses), Real Python (OOP, Classes, Inheritance & Composition, SOLID, Magic Methods, Descriptors, Metaclasses, Data Classes), Refactoring Guru (design patterns in Python), *Fluent Python* (Ramalho).
> Main catalog: `[[wiki/index#object-oriented-programming-in-python-cross-cutting|OOP in the modules catalog]]`.
- **[[01-Areas/Programming/object-oriented-programming/overview|OOP in Python — Theme Overview & Synthesis]]** — the 4-pillar system, concept map, source registry, reading order, golden rules (start here).
- **[[01-Areas/Programming/object-oriented-programming/oop-foundations|OOP Foundations]]** — classes/objects/`self`/`__init__`, class vs instance attributes, 3 method kinds, `__dict__`, diagrams.
- **[[01-Areas/Programming/object-oriented-programming/the-four-pillars|The Four Pillars]]** — encapsulation · abstraction · inheritance · polymorphism as one system with a working mini-design.
- **[[01-Areas/Programming/object-oriented-programming/inheritance|Inheritance Deep Dive]]** — MRO, cooperative `super()`, diamond problem, mixins, ABCs, is-a vs has-a.
- **[[01-Areas/Programming/object-oriented-programming/polymorphism|Polymorphism Deep Dive]]** — duck typing, overriding, operator overloading, `Protocol`, `singledispatch`.
- **[[01-Areas/Programming/object-oriented-programming/magic-methods-dunder|Dunder Methods — Complete Reference]]** — every special method by category + protocols + idioms.
- **[[01-Areas/Programming/object-oriented-programming/properties-and-descriptors|Properties & Descriptors]]** — `@property`, descriptor protocol, attribute lookup chain, `__slots__`.
- **[[01-Areas/Programming/object-oriented-programming/design-principles-solid|SOLID Design Principles]]** — SRP/OCP/LSP/ISP/DIP with before/after Python + decision flowchart.
- **[[01-Areas/Programming/object-oriented-programming/design-patterns|Design Patterns (Pythonic GoF)]]** — Singleton/Factory/Strategy/Observer/Template-Method/State/Adapter/Decorator + language-feature shortcuts.
- **[[01-Areas/Programming/object-oriented-programming/modern-oop-dataclasses-typing|Modern OOP — Dataclasses & Typing]]** — `@dataclass` flags, `field()`, `__post_init__`, NamedTuple, Protocols, generics, pattern matching.
- **[[01-Areas/Programming/object-oriented-programming/advanced-metaprogramming|Advanced OOP & Metaprogramming]]** — `__new__`, metaclasses, lookup chain, introspection.
- **[[01-Areas/Programming/object-oriented-programming/cheatsheet|OOP Master Cheat Sheet]]** · **[[01-Areas/Programming/object-oriented-programming/flowcharts|OOP Master Flowcharts]]** · **[[01-Areas/Programming/object-oriented-programming/interview-questions|OOP Interview Q&A (34)]]** — reference + decision diagrams + interview bank.

### Quant Finance
- **Course**: _none assigned (self-study)_. Textbook: John C. Hull, *Options, Futures, and Other Derivatives*.
- Source: [[raw-sources/quant-finance-basics]] + primary PDFs (GGR pairs, Faber TAA, Jegadeesh-Titman momentum, Asness-Moskowitz-Pedersen V+M).
- Main catalog: `[[wiki/index#quant-finance|Quant Finance in the modules catalog]]`.
- **[[quantitative-finance-foundations]]** — Module overview & core areas.
- **[[derivatives-options-futures]]** — Options, futures & other derivatives (Hull).
- **[[stochastic-calculus-black-scholes]]** — Ito's Lemma, GBM, Black-Scholes PDE.
- **[[market-microstructure]]** — Order books, liquidity, market makers, execution algos.
- **[[quant-toolkit-and-skills]]** — Linear algebra, probability, NumPy/pandas, C++.

#### Classic Strategy Deep Dives (primary-source analysis)
- **[[pairs-trading-gatev-goetzmann-rouwenhorst]]** — GGR (2006): SSD pair formation, z-score mean reversion, 11% ann. excess, bootstrap validation.
- **[[tactical-asset-allocation-faber]]** — Faber (2006/2013): 10-month SMA across 8–10 asset classes, equity-like returns / bond-like drawdowns.
- **[[momentum-jegadeesh-titman]]** — Jegadeesh & Titman (1993): J=12/K=1/skip-1 canonical momentum, 1.5%/mo, crashes & protection.
- **[[value-momentum-everywhere-asness-moskowitz-pedersen]]** — AMP (2013): 48 assets × 8 classes, global 3-factor model, value↔mom ρ=−0.6.
- **[[value-momentum-everywhere-deep-dive]]** — Extended AMP: full tables, alt bond value measures, liquidity risk, hedge fund pricing.
- **[[quant-finance-strategy-hub]]** — Integrated hub: master map, unified pipeline, correlation matrix, risk framework, parameter cheat sheet.

### Productivity & Systems
- Source: [[raw-sources/productivity-and-system]], `/raw-sources/_extracted/` (Focus · Little Book of Productivity · 101 Ways · APO Handbook · GTD full text).
- Main catalog: `[[wiki/index#productivity--systems-cross-cutting|Productivity & Systems in the modules catalog]]`.
- **[[01-Areas/Self-Dev/productivity/overview|Productivity — Theme Overview & Synthesis]]** — the 8-pillar operating model + full source registry (start here).
- **[[01-Areas/Self-Dev/productivity/productive-flowchart|The Productive Loop — Flow Chart]]** — Mermaid + ASCII state machine for becoming productive.
- **[[deep-work-attention-economics]]** — Distraction-free concentration, attention residue, 4 execution disciplines.
- **[[pkm-code-framework]]** — CODE (Capture–Organize–Distill–Express) + PARA, Progressive Summarization.
- **[[atomic-habits-systems]]** — Identity-based habits & the Four Laws of Behavior Change.
- **[[gtd-task-management]]** — Capture–Clarify–Organize–Reflect–Engage; weekly review.
- **[[mental-models-for-execution]]** — Pareto, Eisenhower Matrix, Parkinson's Law, Inversion.
- **[[01-Areas/Self-Dev/productivity/focus-minimalism-babauta|Focus & Minimalism (Babauta)]]** · **[[01-Areas/Self-Dev/productivity/little-book-productivity-scott-young|Little Book (Scott Young)]]** · **[[01-Areas/Self-Dev/productivity/101-ways-workplace-productivity-fishel|101 Ways (Fishel)]]** · **[[01-Areas/Self-Dev/productivity/apo-handbook-productivity|APO Handbook]]** — research-source node pages.
- **[[01-Areas/Self-Dev/comparing-the-wrong-number|Comparing the Wrong Number]]** (3-page set) — output-vs-input metrics: opportunity cost (shadow price of an hour), diminishing marginal returns, Festinger 1954, track units not hours.
  - **[[01-Areas/Self-Dev/comparing-the-wrong-number-math|The Mathematics]]** — Lagrangian shadow price, study production function, Cobb-Douglas + Euler's theorem, metric table. Bridges to [[01-Areas/Engineering/engineering-math/module-3-homogeneous-functions|Eng-Math M3]] / [[01-Areas/Engineering/engineering-math/module-2-partial-differentiation|M2]].
  - **[[01-Areas/Self-Dev/comparing-the-wrong-number-practice|Practice & Failure Modes]]** — 9 failure modes (guilt-laundering, fictitious $c$) + the weekly units-not-hours drill.
- **[[01-Areas/Self-Dev/convo-skills-shimon-davis|Convo Skills (Shimon Davis)]]** · **[[01-Areas/Self-Dev/not-caring-shimon-davis|Not-Caring]]** · **[[01-Areas/Self-Dev/reset-when-stuck-shimon-davis|Reset When Stuck]]** — trio from 17 @AskShimon transcripts: openers/depth/flow reps, judgment-fear unlock, 8-step reset protocol (3 videos pending on 429).

### Self-Mastery
- Source: `/raw-sources/slice0*.txt.md` (7-slice normalized transcript of the *How To Level Up So Fast It Feels Like CHEATING* corpus). One-page digest: vault-root `NOTES.md`.
- Main catalog: `[[wiki/index#self-mastery-cross-cutting|Self-Mastery in the modules catalog]]`.
- **[[01-Areas/Self-Dev/self-mastery/overview|Self-Mastery — Theme Overview & Synthesis]]** — the "LEVEL" operating loop + five cross-cutting laws + concept map + reading order (start here).
- **[[01-Areas/Self-Dev/self-mastery/belief-engineering|Belief Engineering]]** — placebo/nocebo science, belief audit, strategic delusion, superposition of self.
- **[[01-Areas/Self-Dev/self-mastery/manifestation-quadrant|The Manifestation Quadrant]]** — desire→belief→behavior→field, vacuum principle, effortless achievement, pain-as-fuel.
- **[[01-Areas/Self-Dev/self-mastery/subconscious-reprogramming|Subconscious Reprogramming]]** — hysteresis/compression, theta rehearsal, identity stack, borrowed vs true state, purpose antidote.
- **[[01-Areas/Self-Dev/self-mastery/psychological-execution|Psychological Execution]]** — overthinking, discipline design, dopamine protocol, boredom tolerance, god mode.
- **[[01-Areas/Self-Dev/self-mastery/life-systems-design|Life Systems Design]]** — thermostat & 1-week/12-month, learner's life, consistency, hyperfocus, subtraction, 24-hour empire.
- **[[01-Areas/Self-Dev/self-mastery/temptation-mastery|Temptation Mastery]]** - BHATT video distillation: 8-part arc, fortress model, refusal scripts + evidence-linked mechanisms. (2026-08-24)
- **[[01-Areas/Self-Dev/self-mastery/self-mastery-flowcharts|Self-Mastery — Master Flowcharts]]** — all runbooks as Mermaid + ASCII state machines.

### Stock Agent
> Deep-analysis module for the **user-built algorithmic trading platform** at `C:\Users\Vijaykumar\stock-agent` (Alpaca paper trading + FastAPI + React + ML). Main catalog: `[[wiki/index#stock-agent-cross-cutting|Stock Agent in the modules catalog]]`.
- **[[00-Current-Projects/stock-agent/overview|Stock Agent — Overview & System Map]]** — what it is, stack, data flow, status at a glance.
- **[[00-Current-Projects/stock-agent/deep-review-report|Full-Depth Review Report]]** — strengths, 18 verified bugs (file:line), and a 5-phase action plan.
- **[[00-Current-Projects/stock-agent/architecture|Architecture Deep Dive]]** — routers, core, execution guards, ingestion, ML, frontend, deployment.
- **[[00-Current-Projects/stock-agent/functions-and-features|Functions & Features Inventory]]** — everything the app does, with endpoints.
- **[[00-Current-Projects/stock-agent/what-works-and-fails|What Works & Where It Fails]]** — honest scorecard (live-data gap, scheduler off, ML gaps, security).
- **[[00-Current-Projects/stock-agent/value-and-standalone|Value, Standalone Position & Potential]]** — what it helps you do and its current potential.
- **[[00-Current-Projects/stock-agent/improvement-roadmap|Improvement Roadmap (P0–P3)]]** — prioritized fixes with files, order, and checklist.

### German A1
> Free self-study using DW *Nicos Weg* + Goethe-Institut exercises. Main catalog: `[[wiki/index#german-a1-cross-cutting|German A1 in the modules catalog]]`.
- **[[01-Areas/Self-Dev/german/overview|German A1 — Overview & Roadmap]]** — what A1 covers, 8-week plan, Goethe exam format, sources.
- **[[01-Areas/Self-Dev/german/alphabet-and-pronunciation|Alphabet & Pronunciation]]** — sounds, umlauts, ß, stress, pronunciation traps.
- **[[01-Areas/Self-Dev/german/grammar-essentials|Grammar Essentials (quick)]]** — the fast track: articles, sein/haben, word order, negation.
- **[[01-Areas/Self-Dev/german/nouns-and-cases|Nouns & Cases]]** — full declension tables, gender rules, plurals, pronouns, contractions.
- **[[01-Areas/Self-Dev/german/verbs-conjugation|Verbs & Conjugation]]** — strong verbs, separable verbs, modals, Perfekt, reflexive, imperative.
- **[[01-Areas/Self-Dev/german/word-order-and-questions|Word Order & Questions]]** — sentence bracket, W-words, negation, denn/weil.
- **[[01-Areas/Self-Dev/german/prepositions|Prepositions]]** — dative/accusative families + the two-way Wo?/Wohin? rule.
- **[[01-Areas/Self-Dev/german/adjectives-and-possessives|Adjectives & Possessives]]** — endings, mein/dein, dieser, comparatives.
- **[[01-Areas/Self-Dev/german/vocabulary-and-phrases|Vocabulary & Phrases]]** — all A1 exam themes + top 25 verbs.
- **[[01-Areas/Self-Dev/german/phrasebook-cheatsheet|Phrasebook Cheat Sheet]]** — one-page survival phrases for every situation.
- **[[01-Areas/Self-Dev/german/practice-and-exercises|Practice & Exercises]]** — 98-point test with answer key and scoring guide.

### Engineering Drawing
> Source: **N.D. Bhatt** + **BIS SP 46:2003** (line types, lettering, dimensioning). Main catalog: `[[wiki/index#engineering-drawing-cross-cutting|Engineering Drawing in the modules catalog]]`.
- **[[01-Areas/Engineering/engineering-drawing/overview|Overview — Beginner's Guide]]** — the universal language of engineers: tools, line types, scales, lettering, dimensioning.
- **[[01-Areas/Engineering/engineering-drawing/orthographic-projections|Orthographic Projections]]** — first/third angle, HP/VP, points → lines → planes → solids.
- **[[01-Areas/Engineering/engineering-drawing/isometric-and-sections|Isometric & Sections]]** — 3D views + cut-open sectional views.
- **[[01-Areas/Engineering/engineering-drawing/projection-of-points-lines-planes|Projection of Points, Lines & Planes]]** — Module-2 constructions: 4-quadrant points, 9 line positions, HT/VT traces, plane 3-stage method.
- **[[01-Areas/Engineering/engineering-drawing/development-of-surfaces|Projection of Solids, Sections & Development]]** — Module-IV: classification, prism/pyramid vocab + naming, Q1-Q19 position catalog, tilt method, true-shape, parallel/radial development.
- **[[01-Areas/Engineering/engineering-drawing/autocad-lab-and-exam-prep|AutoCAD Lab & Exam Prep]]** — lab file map, IA/MSE pattern, 4-week sketch plan.
- **[[01-Areas/Engineering/engineering-drawing/cad-design-interview-prep|CAD Design Interview Prep]]** — AutoCAD rapid-fire, tolerances, UCS/EXTRUDE, project-answer script (Odyssey/drone-team round).
- **[[01-Areas/Engineering/engineering-drawing/solidworks/INDEX|SolidWorks Self-Study Track]]** — 26-page zero-to-capable course from 154 YouTube videos: setup → sketch → solid features → surfacing → product + machine build libraries → flowcharts, cheatsheet, 6 project briefs.

### Mathematics
- Source: `/raw-sources/math/` (Algebra, Calculus, Coordinate, Trigonometry, Vector 3D, Math IIT Kota notes, Formula sheets). One-page digest: vault-root `NOTES.md`.
- Main catalog: `[[wiki/index#mathematics-cross-cutting|Mathematics in the modules catalog]]`.
- **[[01-Areas/Engineering/mathematics/overview|Mathematics — Theme Overview & Synthesis]]** — complete topic map (Algebra, Calculus, Coordinate, Trigonometry, Vector 3D), source registry, study strategy, high-yield topics (start here).
- **[[01-Areas/Engineering/mathematics/formula-sheet-master|Mathematics Formula Sheet — Master]]** — complete compendium: Algebra, Calculus, Coordinate, Trigonometry, Vector & 3D, DE.
- **[[01-Areas/Engineering/mathematics/formula-sheet-trigonometry|Trigonometry Formula Sheet]]** — specialized compendium: compound angles, multiple angles, transformations, equations, inverse trig, triangle properties.
- **[[01-Areas/Engineering/mathematics/quick-revision-cards|Quick Revision Cards]]** — 18 ultra-condensed cards for final 48 hours.

### Chemistry
- Source: `/raw-sources/Chem/` (Atomic Structure, Organic Chemistry Brahmastra, Chemistry IIT Kota notes: 30+ chapters). One-page digest: vault-root `NOTES.md`.
- Main catalog: `[[wiki/index#chemistry-cross-cutting|Chemistry in the modules catalog]]`.
- **[[01-Areas/Engineering/chemistry/overview|Chemistry — Theme Overview & Synthesis]]** — complete topic map (Physical, Organic, Inorganic), source registry, study strategy, high-yield topics (start here).
- **[[01-Areas/Engineering/chemistry/formula-sheet-physical|Physical Chemistry Formula Sheet]]** — complete compendium: Thermodynamics, Equilibrium, Ionic Eq, Electrochemistry, Kinetics, States of Matter, Solid State, Solutions, Surface Chem, Atomic Structure, Bonding.
- **[[01-Areas/Engineering/chemistry/formula-sheet-organic|Organic Chemistry Reaction Map]]** — complete reaction map: GOC effects, hydrocarbons, alkyl halides, alcohols/phenols/ethers, carbonyls, carboxylic acids/derivatives, amines, aromatics, biomolecules, polymers, named reactions (100+).
- **[[01-Areas/Engineering/chemistry/formula-sheet-inorganic|Inorganic Trends & Exceptions]]** — trends & exceptions compendium: periodic trends, diagonal relationships, all group anomalies, d-block exceptions, f-block, coordination exceptions, qualitative analysis.

### Physics
- Source: `/raw-sources/Physics/` (Physics IIT Kota notes: 17 chapters, Practice questions). One-page digest: vault-root `NOTES.md`.
- Main catalog: `[[wiki/index#physics-cross-cutting|Physics in the modules catalog]]`.
- **[[01-Areas/Engineering/physics/overview|Physics — Theme Overview & Synthesis]]** — complete topic map (Mechanics, Electrodynamics, Optics, Modern, Thermal, Waves), source registry, study strategy, high-yield topics (start here).
- **[[01-Areas/Engineering/physics/formula-sheet-mechanics|Mechanics Formula Sheet]]** — complete compendium: Kinematics, Laws of Motion, Work-Energy-Power, Rotational, Gravitation, Fluid Mechanics, Properties of Matter, COM & Collisions.
- **[[01-Areas/Engineering/physics/formula-sheet-electrodynamics|Electrodynamics Formula Sheet]]** — complete compendium: Electrostatics, Capacitors, Current Electricity, Magnetic Effects, EMI, AC, EM Waves.
- **[[01-Areas/Engineering/physics/formula-sheet-optics|Optics Formula Sheet]]** — complete compendium: Ray (mirrors, lenses, prisms), Wave (YDS, thin film, diffraction, polarization), Instruments.
- **[[01-Areas/Engineering/physics/formula-sheet-modern|Modern Physics Formula Sheet]]** — complete compendium: Dual nature, Atomic (Bohr, spectra), Nuclear (radioactivity, fission/fusion), Semiconductors (diodes, transistors, logic), Communication.
- **[[01-Areas/Engineering/physics/formula-sheet-thermal-waves|Thermal & Waves Formula Sheet]]** — complete compendium: Thermodynamics (laws, processes, Carnot, entropy), Kinetic Theory, Heat Transfer, Calorimetry, SHM, Waves, Sound, Doppler.

### Projects (owner's GitHub — [Anirudh-2810](https://github.com/Anirudh-2810))
> Portfolio repos distilled into wiki pages. Catalog: `[[00-Current-Projects/projects/index|Projects catalog]]`.
- **[[00-Current-Projects/projects/inventory-system|StockOffline (inventory-system)]]** — offline-first inventory manager: zero-dep GUI/CLI + secured multi-user web tier, packaged as Windows exe.
- **[[00-Current-Projects/foundry-backup|Foundry]]** — full-stack startup validation platform: Express + Prisma + PostgreSQL, Stripe, experiments, waitlist, canvas landing page builder.
- **[[00-Current-Projects/inventory-system|StockOffline (detailed)]]** — offline-first inventory: Tkinter dark GUI, CLI, JWT auth, Docker, PyInstaller, security-hardened.
- **[[00-Current-Projects/tscore|tscore]]** — ShopBrain forecasting core: sales/forecast data contract v1, fake-sales generator, walk-forward backtest with naive gate (WAPE 28.10% vs 34.77%), reorder guards, weekly report, W6 RNN experiment (verdict: DROP), W7 live-and-die agent sim + replay dashboard, W8 one-command demo. 68 tests.
- **[[00-Current-Projects/understand-anything|Understand-Anything]]** — knowledge graph tool for codebases: multi-agent pipeline (tree-sitter + LLM), React dashboard, 9 skills + 10 agents.
- **[[00-Current-Projects/projects/algorithm101-aura|AURA — Neural Trend Engine (Algorithm101)]]** — YouTube music-trend dashboard with velocity scoring & viral prediction; quant-DNA cross-links.
- **[[00-Current-Projects/projects/handsens101|handsens101]]** — MediaPipe hand-gesture mouse control; perception→action pipeline.

### Local Builds — HandwriteAI
> Handwriting renderer at `E:\Brain\HandwriteAI` (PIL/numpy/cv2, no ML). Hub: `[[00-Current-Projects/INDEX|Builds Domain Index]]`.
- **[[00-Current-Projects/handwrite-ai-profile2|HandwriteAI Profile 2]]** — current workhorse: exact-letter renderer, **sheet-only pool 71 chars / 74 glyphs** (2026-10-15 full replace), uniform 4.3px ink, landscape 3500×1800 pages. Session log + knobs + still-to-do live on the page.
- **[[00-Current-Projects/handwrite-ai-p2-finetune|Profile 2 finetune (2026-12-03)]]** — why renders looked sloppy: the crop library (not the style numbers). Canonical glyph heights, per-band baseline line fit, style-driven layout knobs, measured before/after vs the owner's scans.
- **[[00-Current-Projects/handwrite-ai-profile1|HandwriteAI Profile 1]]** — original hand: 19 letters / 1137 glyphs, font+labeled+buckets render paths, known issues.

### Business & Side Hustles
> Financial planning, side income, study abroad, budgeting. Hub: `[[01-Areas/Business/INDEX|Business Domain Index]]`.
- **[[01-Areas/Business/Financial-Independence/FI-Blueprint|Financial Independence Blueprint]]** — FIRE movement: budgeting, investments, multiple income streams, net worth tracking, early retirement planning.
- **[[01-Areas/Business/Side-Hustles/Side-Hustles-Archive|Side Hustles]]** — AI copywriting, dropshipping, print-on-demand, SMMA, YouTube automation, Andrew Tate course material.
- **[[01-Areas/Business/Study-Abroad/Study-Abroad-Guide|Study Abroad Guide]]** — SAT prep (English/Math/Reading) + Ankur Warikoo's 3-part study abroad series (planning, applying, adjusting).
- **[[01-Areas/Business/Budgeting-VBA/Budgeting-VBA-Collection|Budgeting & VBA]]** — Excel budgeting workbooks 101-106 with VBA macros, user manuals, iterative development.
- **[[01-Areas/Business/plans/automation-agency-launch|Automation Agency Launch Plan]]** — Make.com + HubSpot agency: niche gate → dogfood CRM pipeline → storefront → first dollar → retainer (open plan).
- **[[01-Areas/Business/plans/shopbrain-agency-launch|ShopBrain Agency Launch Plan]]** — offline AI back-office for shops (pharmacy wedge): 8-week build from sales-CSV import → baselines + walk-forward backtest → guarded reorder report → paid pilots; pricing set by pilot answers (open plan, exam blackout Dec 1st week). Spec: `[[brain/ShopBrain]]`.
- **[[01-Areas/Business/plans/product-hardening-backlog|Product Hardening Backlog]]** — tscore + inventory-system + roadtrip fix list (2026-11-18 code scan): 3 P0s (gitignored source files break fresh clones, exe can't forecast without vendored tscore, roadtrip email missing RESEND_API_KEY), security audit verified-vs-owner-check split, branch plan.

### Engineering Formula Sheets
> Printed physics/chemistry/maths formula sheets for quick revision. Hub: `[[01-Areas/Engineering/INDEX|Engineering Domain Index]]`.
- **[[01-Areas/Engineering/Formula-Sheets/Formula-Sheets-Physics|Physics Formula Sheets]]** — kinematics (1D + 2D), units & dimensions, error analysis, revision capsule.
- **[[01-Areas/Engineering/Formula-Sheets/Formula-Sheets-Chemistry|Chemistry Formula Sheets]]** — electric charges & field, electric potential, Gauss's law, capacitance, revision capsule.
- **[[01-Areas/Engineering/Formula-Sheets/Formula-Sheets-Maths|Maths Formula Sheets]]** — inverse trigonometry (domains, ranges, identities, derivatives), basic maths fundamentals, revision capsule.

### Programming — Personal Apps & Course Notes
> Personal Python projects and CS50 course notes. Hub: `[[01-Areas/Programming/INDEX|Programming Domain Index]]`.
- **[[01-Areas/Programming/Personal-Apps/Personal-Apps-Collection|Personal Apps Collection]]** — Python scripts: Calender.py, coreai.py, telegram_cbse_bot.py, Neural net v1/v2, Calculator, Focus app, SQLite databases.
- **[[01-Areas/Programming/CS50/CS50-Course-Notes|CS50 Course Notes]]** — Harvard CS50x Weeks 0-8: binary/ASCII, compilation, memory, algorithms, data structures, virtual memory, SQL, web programming.

### Self-Dev — Languages & Writing
> Language learning and personal writing. Hub: `[[01-Areas/Self-Dev/INDEX|Self-Dev Domain Index]]`.
- **[[01-Areas/Self-Dev/Language-German/German-A1-Mastery|German A1 Mastery]]** — CEFR A1 beginner German: greetings, numbers, family, daily routines, present tense, practical conversations.
- **[[01-Areas/Self-Dev/Language-French/French-A1-Mastery|French A1 Mastery]]** — CEFR A1 beginner French: greetings, numbers, family, daily routines, present tense, practical conversations.
- **[[01-Areas/Self-Dev/My-Writing/My-Writing-Archive|My Writing Archive]]** — Personal narratives: student daily routine, financial success story.
- **[[01-Areas/Self-Dev/spanish/overview|Spanish A1 — Overview & Roadmap]]** — VideoEle hub + lecture distillations · **[[01-Areas/Self-Dev/spanish/orales-intro-drill|Orales Intro Drill]]** — intro script, 5 Q&A, numbers 1-100 system, 10-word c/g set.
- **[[01-Areas/Self-Dev/video-editing-davinci|Video Editing with DaVinci Resolve Free]]** — India-safe starter (CapCut banned): Cut→Deliver on RTX 2050, phone-audio sync, guitar leveling, 5 showable clips.
  - **Full course dump** (Marcus Jones 4-hr masterclass, ~7,000 words, 40-tip bank): [[01-Areas/Self-Dev/video-editing-course-part1-foundations-cutting|1 · Foundations (install/cutting/keyframes)]] · [[01-Areas/Self-Dev/video-editing-course-part2-visuals|2 · Visuals (overlays/text/green screen)]] · [[01-Areas/Self-Dev/video-editing-course-part3-audio-deliver|3 · Audio + Live Edit]] · [[01-Areas/Self-Dev/video-editing-course-part4-retention-shorts|4 · Retention + Shorts]] — transcript: `raw-sources/youtube-transcript-full-video-editing-course-marcus-jones.txt`

### Retrieval Agent (Business Brain)
> n8n + Supabase Edge Function grounded Q&A agent. Never answers from own knowledge — only from vector-searched brain. Catalog: `[[00-Current-Projects/retrieval-agent/overview|Retrieval Agent Overview]]`.
- **[[00-Current-Projects/retrieval-agent/overview|System Overview]]** — architecture, components, data model, system prompt rules
- **[[00-Current-Projects/retrieval-agent/n8n-setup|n8n Configuration]]** — Chat Trigger, AI Agent, HTTP Request tool, system prompt
- **[[00-Current-Projects/retrieval-agent/edge-function|Supabase Edge Function]]** — Deno/TypeScript vector search API (embed + search modes)
- **[[00-Current-Projects/retrieval-agent/retrieval-agent|Agent Behavior]]** — search-first, multi-search, refusal logic, confidence weighting
- **[[00-Current-Projects/retrieval-agent/database-schema|Database Schema]]** — brain_chunks table, IVFFLAT index, RPC, RLS, maintenance


### Data Science & Machine Learning (field module)
> Theory, frameworks, topics, roadmaps, interview prep + expanded learning-resource repos. Hub: `[[01-Areas/AI-Data/data-science/index|Data Science Field Index]]`.
- **[[01-Areas/AI-Data/data-science/ml-theory-and-moocs|ML Theory & MOOCs]]** · **[[01-Areas/AI-Data/data-science/python-datascience-frameworks|DS Frameworks]]** · **[[01-Areas/AI-Data/data-science/python-datascience-topics|DS Topics]]** · **[[01-Areas/AI-Data/data-science/mlops-production-deployment|MLOps & Production]]** · **[[01-Areas/AI-Data/data-science/curated-reading-list|Curated Reading List (~190 essays)]]**
- Roadmaps: **[[01-Areas/AI-Data/data-science/roadmap-data-scientist|DS Roadmap]]** · **[[01-Areas/AI-Data/data-science/roadmap-ml-engineer|MLE Roadmap (incl. GenAI branch)]]** — with exit tests & quit points
- Prep: **[[01-Areas/AI-Data/data-science/ml-interview-playbook|ML Interview Playbook]]** · **[[01-Areas/AI-Data/data-science/kaggle-and-practice-guide|Kaggle Guide]]** · **[[01-Areas/AI-Data/data-science/math-for-ml-survival-guide|Math Survival Guide]]**
- Expanded repos: [[01-Areas/AI-Data/data-science/repo-ossu-data-science|OSSU DS]] · [[01-Areas/AI-Data/data-science/repo-ml-roadmaps-mindmaps|ML Roadmaps/Mindmaps]] · [[01-Areas/AI-Data/data-science/repo-ds-interviews-grigorev|DS Interviews Bank]] · [[01-Areas/AI-Data/data-science/repo-mlcourse-ai|mlcourse.ai]] · [[01-Areas/AI-Data/data-science/repo-awesome-deep-learning-papers|DL Papers Canon]] · [[01-Areas/AI-Data/data-science/repo-tf-pytorch-learning-stack|TF/PyTorch Stack]] · [[01-Areas/AI-Data/data-science/repo-data-engineer-roadmap|Data Engineer Roadmap]]
- Implementation depth + AI integrity: **[[01-Areas/AI-Data/ai-ml/reinforcement-learning-ppo|PPO]]** · **[[01-Areas/AI-Data/ai-ml/transformers-attention-detail|Transformers/Attention]]** · **[[01-Areas/AI-Data/ai-ml/matching-engine-cpp|Matching Engine (C++)]]** · **[[01-Areas/AI-Data/ai-ml/event-driven-backtesting|Event-Driven Backtesting]]** · **[[01-Areas/AI-Data/ai-ml/synthetic-media-literacy|Synthetic Media & Deepfake Detection]]** · **[[01-Areas/Self-Dev/critical-media-consumption|Critical Media Consumption (fact/opinion audit)]]**

### Systems Design & Distributed Systems (field module)
> Building blocks, interview method, canonical study repo, case-study catalogs. Hub: `[[01-Areas/Programming/systems-design/index|Systems Design Index]]`.
- **[[01-Areas/Programming/systems-design/systems-design-distributed|Systems Design Reference]]** · **[[01-Areas/Programming/systems-design/system-design-interview|System Design Interview Playbook]]** · **[[01-Areas/Programming/systems-design/repo-system-design-primer|System Design Primer Expanded]]** · **[[01-Areas/Programming/systems-design/repo-scalability-catalogs|Scalability Case-Study Catalogs]]**

### Web Development (field module)
> Resources + frontend/fullstack learning paths. Hub: `[[01-Areas/Programming/web-development/index|Web Dev Index]]`.
- **[[01-Areas/Programming/web-development/web-development-resources|Web Dev Resources]]** · **[[01-Areas/Programming/web-development/repo-frontend-learning-resources|Frontend Resources & Handbook]]** · **[[01-Areas/Programming/web-development/repo-fullstack-web-developer-path|Fullstack Path (week-by-week)]]**

### Learning Resource Catalogs (field module)
> The mega-catalogs (awesome, freeCodeCamp, OSSU CS, build-your-own-x...) converted into systems with anti-hoarding protocols. Hub: `[[02-Resources/learning-resources/index|Learning Resources Index]]`.
- **[[02-Resources/learning-resources/lr-awesome-meta|Awesome Meta-Catalog]]** · **[[02-Resources/learning-resources/lr-free-for-dev|Free-for-Dev Tiers]]** · **[[02-Resources/learning-resources/lr-free-programming-books|Free Programming Books]]** · **[[02-Resources/learning-resources/lr-freecodecamp|freeCodeCamp]]** · **[[02-Resources/learning-resources/lr-30soc-pbl|30-Seconds-of-Code + Project-Based Learning]]** · **[[02-Resources/learning-resources/lr-developer-roadmap|roadmap.sh Developer Roadmaps]]** · **[[02-Resources/learning-resources/lr-ossu-computer-science|OSSU Computer Science]]** · **[[02-Resources/learning-resources/lr-build-your-own-x|Build Your Own X]]**

### AI Coding Gateway Tooling (tool module)
- **[[01-Areas/Programming/omniroute|OmniRoute - Free AI Gateway]]** · local $0-only router: OpenCode plugin, Claude Code ANTHROPIC_BASE_URL, Roo Code import, `free` combo fallback chain, `storage.sqlite` call_logs debugging. Gotchas: [[brain/Gotchas|OmniRoute section]]

### Open-Source Case Studies (field module)
> Real codebases analyzed: architecture, extraction lessons, failure modes. Hub: `[[02-Resources/case-studies/index|Case Studies Index]]`.
- Production ML: **[[02-Resources/case-studies/cs-twitter-algorithm|X/Twitter Recommendation Algorithm]]**
- Historic/foundational: **[[02-Resources/case-studies/cs-apollo-11|Apollo-11 Guidance Computer]]** · **[[02-Resources/case-studies/cs-openusd|OpenUSD]]**
- Applications & tools: **[[02-Resources/case-studies/cs-zulip|Zulip]]** · **[[02-Resources/case-studies/cs-hydra-launcher|Hydra Launcher]]** · **[[02-Resources/case-studies/cs-systeminformer-spyplusplus|System Informer + Spy++]]** · **[[02-Resources/case-studies/cs-jj-vcs|Jujutsu VCS]]** · **[[02-Resources/case-studies/cs-dura-z-tinytools|Dura + z Tiny Tools]]** · **[[02-Resources/case-studies/cs-snekbox|Snekbox Sandbox]]** · **[[02-Resources/case-studies/cs-liveportrait|LivePortrait]]** · **[[02-Resources/case-studies/cs-treemaker-malt|TreeMaker + Malt]]**
- Lifecycle/ethics studies: **[[02-Resources/case-studies/cs-riot-actionscript|Riot.js + ActionScript4]]** · **[[02-Resources/case-studies/cs-gpt4free|gpt4free ⚠️ ethics study]]**

### Careers, Market & Interview Prep (field module)
> 2026 market analysis, interview system, portfolio playbook. Hub: `[[01-Areas/Business/careers/index|Careers Index]]`.
- **[[01-Areas/Business/careers/market-analysis-tech-2026|Market Analysis 2026 (sourced)]]** · **[[01-Areas/Business/careers/interview-counter-guide|Interview Counter-Guide]]** · **[[01-Areas/Business/careers/build-project-playbook|Build-Project Playbook]]** · **[[01-Areas/Business/careers/example-question-bank|Question Bank]]** · **[[01-Areas/Business/careers/roadmaps-and-study-guides|Roadmap Catalog]]**
---

## Ingest Checklist (per course)
1. [ ] Concept pages created in `/wiki/courses/` with YAML frontmatter.
2. [ ] Cross-links added between related pages.
3. [ ] Course added to the correct semester above.
4. [ ] Entry appended to `/wiki/log.md`.