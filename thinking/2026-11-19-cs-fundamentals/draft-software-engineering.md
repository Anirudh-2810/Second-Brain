---

## For future agent

This note is the SE unit of the CS-fundamentals placement kit. It is distilled from one interview‑Q&A PDF and one textbook extract staged under `raw-sources/CS-Fundamentals/Software-Engineering/`; the GoF design‑pattern catalogue, Git workflows, CI/CD and technical‑debt topics listed in the source README have no extracted content — those blocks are marked `(TBC)` and must be verified against a real source before being taught.

## 1. SDLC models (quick‑ref)

| Model | Fits when | Main drawbacks |
|---|---|---|
| **Waterfall** | Requirements well understood up front; systematic sequential flow | Customers cannot state all reqs up front; no working version until late |
| **Incremental** | Initial reqs reasonably defined; need to ship limited functionality fast | Effort per increment; full product only at the end |
| **RAD** (60–90 day cycles) | Short cycle, component‑based construction, parallel teams | Needs many RAD teams; not suited when technical risk is high |
| **Prototyping** | Objectives given but not input/output/processing requirements | Rush to "get it working" may lock in inappropriate tech choices |
| **Spiral** | Large‑scale systems where risk must be explicit | Depends heavily on user communication; demands correct risk assessment |
| **Agile / Scrum** | Complexity high, requirements evolve, short cycles desirable | Requires committed team; scaling beyond few teams is non‑trivial |

Key ceremonies: Sprint Planning, Daily Scrum, Sprint Review, Sprint Retrospective. Artifacts: Product Backlog, Sprint Backlog, Increment.

## 2. Design patterns (GoF, 2‑sentence each)

- **Singleton** (creational): one instance globally accessible; lazy‑init or eager‑init; thread‑safety via double‑checked locking or enum.
- **Factory Method** (creational): interface for creating objects in subclass; lets subclasses decide which class to instantiate.
- **Abstract Factory** (creational): family of related objects without specifying concrete classes.
- **Builder** (creational): step‑by‑step construction of complex object; separates construction from representation.
- **Prototype** (creational): copy existing object via `clone()` or serialization; useful when object creation is costly.
- **Adapter** (structural): make incompatible interfaces work together; wraps one interface behind another.
- **Decorator** (structural): add responsibility to object dynamically; more flexible than subclassing.
- **Observer** (structural): subject maintains list of observers; notify on state change — used in event handling.
- **Strategy** (behavioural): swap interchangeable algorithms at runtime; encapsulated in a strategy interface.
- **Template Method** (behavioural): define skeleton of algorithm in base class; let subclasses override specific steps.
- **Iterator** (behavioural): traverse collection elements without exposing underlying representation.
- **Chain of Responsibility** (behavioural): pass request along handler chain; first to handle wins.

## 3. Testing & CI‑CD

- **Testing levels**: unit, integration, system, acceptance. **Testing types**: black‑box, white‑box, regression.
- **Bug lifecycle**: New → In Progress → Fixed → Verified → Closed; deferred/duplicate states.
- **CI**: automated build + test on every commit. **CD**: continuous delivery (auto‑deploy) vs continuous deployment (auto‑release).
- **Git branching models**: feature‑branch, Gitflow, trunk‑based. Basic workflow: `git checkout -b feature/X` → code → `git commit` → `git push` → PR → code review → merge.

## 4. Classic interview Q&A (rapid‑fire)

- **Waterfall vs Agile**: plan‑driven vs adaptive; when each fits.
- **Verification vs Validation**: "Are we building the product right?" vs "Are we building the right product?"
- **Singleton problems**: thread‑safe creation, lazy init, pitfalls of static instance.
- **Design‑pattern interview**: pick 2‑3, explain intent, when to use, code a skeletal implementation.
- **Technical debt**: definition (expedient solution that increases complexity); paying it down (refactoring, allocating time in sprints).



## Related vault notes

- [[dsa-interview-playbook]] (DSA‑interview pattern companion)
- [[object-oriented-programming/overview]] (OOP pillars refresher)
- [[systems-design/system-design-interview]] (system‑design playbook)
- [[c-interview-revision-plain-language]] (C‑interview quick reference)


## Source coverage

- Software-Engineering_SE-Interview-Questions.pdf.txt (primary Q&A).
- Software-Engineering_Software-Engineering.pdf.txt (theory; only headings + selected sections scanned; 65‑page extract).
Repo path: raw-sources/CS-Fundamentals/Software-Engineering/

## Not extractable / (TBC)

- GoF design‑pattern catalogue, Git workflows, CI/CD and technical‑debt topics listed in the source README but have NO content in the extracted PDFs — those blocks are marked `(TBC)` and must be verified against a real source before being taught.
- Full textbook bodies beyond the scanned extract (all undated → TBC).
- Any values derived from image‑only scans or missing PDF content (marked (TBC) if uncertain).
