# The 4-Month Rebuild — From Point Zero to Interview-Ready
### A DTU 2nd-Year Roadmap | 03 Aug 2026 → 29 Nov 2026

> **How to use this file:** Don't read it once and close it. Put it in a GitHub repo called `my-roadmap`, open it every Sunday night, tick the boxes, and commit. That commit history alone becomes evidence of consistency — which is the single trait every recruiter is actually screening for.

---

## Table of Contents

1. [Read This Before Anything Else](#1-read-this-before-anything-else)
2. [The Outcome Contract](#2-the-outcome-contract)
3. [Time Budget — The Real Math](#3-time-budget--the-real-math)
4. [Master Timeline (Gantt)](#4-master-timeline-gantt)
5. [Skill Dependency Graph](#5-skill-dependency-graph)
6. [Phase 0 — Setup Week (3 days)](#6-phase-0--setup-week-3-days)
7. [Phase 1 — Foundations (Month 1)](#7-phase-1--foundations-month-1)
8. [Phase 2 — Core DSA + Classical ML (Month 2)](#8-phase-2--core-dsa--classical-ml-month-2)
9. [Phase 3 — Deep Learning & Transformers (Month 3)](#9-phase-3--deep-learning--transformers-month-3)
10. [Phase 4 — LLM Apps, RAG, Blockchain & Portfolio (Month 4)](#10-phase-4--llm-apps-rag-blockchain--portfolio-month-4)
11. [The Standard Week Template](#11-the-standard-week-template)
12. [The Project Ladder](#12-the-project-ladder)
13. [Certificates — What's Worth It, What Isn't](#13-certificates--whats-worth-it-what-isnt)
14. [LinkedIn Masterclass](#14-linkedin-masterclass)
15. [GitHub Profile Engineering](#15-github-profile-engineering)
16. [Tracking System & Metrics](#16-tracking-system--metrics)
17. [Failure Modes That Kill Roadmaps](#17-failure-modes-that-kill-roadmaps)
18. [What Happens After Month 4](#18-what-happens-after-month-4)
19. [Master Resource Index](#19-master-resource-index)

---

## 1. Read This Before Anything Else

You asked for blockchain **and** machine learning **and** deep learning **and** RAG **and** transformers **and** neural networks **and** DSA **and** Python from scratch **and** projects **and** certificates **and** LinkedIn — in four months.

I'm going to give you all of it. But I'd be a bad mentor if I didn't tell you the shape of the trade-off first, because how you handle this next paragraph determines whether this roadmap works or becomes another abandoned Notion page.

**The honest breakdown:**

| What you asked for | What 4 months can realistically deliver |
|---|---|
| "Master DSA" | ~250–300 quality problems, all core patterns, comfortable in 60–70% of medium interviews. Not "mastery" — *competence*, which is what gets you shortlisted. |
| "Master ML/DL" | Solid intuition + ability to build and ship 3 real models. You will *not* be a research-grade ML engineer. Nobody is at 4 months. |
| "Transformers / neural networks" | You can build a small GPT from scratch and explain attention on a whiteboard. That is genuinely impressive at your stage. |
| "RAG" | You can build and deploy a production-shaped RAG app. This is very achievable and very hireable. |
| "Blockchain" | Working knowledge of Solidity + one deployed smart-contract dApp. Treated as a **side track**, not a main track. Here's why ⬇ |
| "Great certificates" | 4–6 that actually carry weight. Most certificates are worthless; I'll tell you which. |
| "LinkedIn" | A profile that outperforms 90% of your batch, plus a posting habit. |

**Why blockchain gets demoted:** it is the lowest-ROI item on your list *for placement season specifically*. DTU's on-campus recruiters (product companies, service companies, fintech, quant) screen on DSA + CS fundamentals first, and AI/ML second. Blockchain shows up in a thin slice of roles. It's genuinely interesting and it makes a great differentiating project — so it stays, as a **weekend-only sprint in Month 4**. If you insist on making it a main track, something else has to die, and that something would be DSA. Don't do that.

**The one rule that matters more than this entire document:**

> Consistency at 60% effort beats intensity at 100% effort for two weeks. If you have a bad day, do the 30-minute minimum (one DSA problem + one commit) and go to sleep. Never zero.

---

## 2. The Outcome Contract

By **29 November 2026**, if you follow this, you will have:

**Provable artifacts**
- [ ] 250–300 DSA problems solved, tracked publicly
- [ ] 5 shipped projects, each deployed with a live link and a real README
- [ ] A GitHub with ~120+ contribution days out of 120
- [ ] 4–6 meaningful certificates
- [ ] A LinkedIn profile with a written headline, About section, Featured section, and 12+ posts
- [ ] A 1-page resume that fits on one page without cheating the margins

**Actual capability**
- [ ] Write clean Python and reason about time/space complexity out loud
- [ ] Implement backpropagation and a transformer block from scratch
- [ ] Train, evaluate, and debug a model without copying a notebook
- [ ] Build a RAG pipeline with chunking, embeddings, a vector DB, and eval
- [ ] Deploy something with FastAPI + Docker
- [ ] Write and deploy a Solidity smart contract
- [ ] Explain every line of every project on your resume

**Positioning**
- [ ] Known to ~5 seniors at DTU who've already placed
- [ ] Applying to off-campus internships with a profile that survives the first screen

---

## 3. Time Budget — The Real Math

You are a full-time student. Let's not pretend otherwise.

```
Weekdays (Mon–Fri):  3.5 hrs/day  →  17.5 hrs
Saturday:            6 hrs        →   6 hrs
Sunday:              5 hrs        →   5 hrs
                                  ─────────
                          TOTAL:    28.5 hrs/week
```

Over 17 weeks: **~480 focused hours.** That's the real currency. Spend it like this:

```mermaid
pie showData
    title Where 480 hours go
    "DSA + CS Fundamentals" : 180
    "AI / ML / DL / LLM" : 165
    "Projects, Deployment, Git" : 75
    "Blockchain (weekend track)" : 30
    "LinkedIn, Resume, Networking" : 30
```

**Non-negotiable daily floor:** 1 DSA problem + 1 GitHub commit. Even on exam days. Takes 30 minutes. This protects the streak, and the streak protects everything else.

**Deload weeks:** Mid-sems will hit somewhere around late September / October. When they do, drop to the daily floor for 7–10 days, then resume. This is *planned* into the timeline below — it is not failure.

---

## 4. Master Timeline (Gantt)

```mermaid
gantt
    title 4-Month Roadmap — Aug to Nov 2026
    dateFormat YYYY-MM-DD
    axisFormat %d %b

    section Setup
    Phase 0 Setup Week           :done, p0, 2026-08-03, 3d

    section DSA Track
    Basics + Arrays + Sorting    :a1, 2026-08-06, 25d
    Binary Search + Strings + LL :a2, after a1, 28d
    Recursion + Trees + Graphs   :a3, after a2, 28d
    DP + Heaps + Tries + Revision:a4, after a3, 30d

    section AI Track
    Python + NumPy + Pandas      :b1, 2026-08-06, 25d
    Maths + Classical ML         :b2, after b1, 28d
    Neural Nets + Deep Learning  :b3, after b2, 28d
    Transformers RAG LLM Apps    :b4, after b3, 30d

    section Projects
    P1 CLI Tool                  :c1, 2026-08-17, 10d
    P2 Data Analysis Dashboard   :c2, 2026-09-07, 12d
    P3 ML Model Deployed         :c3, 2026-09-21, 14d
    P4 Deep Learning App         :c4, 2026-10-19, 16d
    P5 RAG Assistant             :c5, 2026-11-02, 18d

    section Side Track
    Blockchain Weekends          :d1, 2026-10-26, 28d

    section Branding
    LinkedIn Build + Weekly Posts:e1, 2026-08-06, 116d
    Resume v1                    :e2, 2026-09-28, 7d
    Resume v2 + Portfolio Site   :e3, 2026-11-16, 14d
```

---

## 5. Skill Dependency Graph

This is the *order the universe actually requires*. You cannot jump into transformers before Python. You cannot do RAG before embeddings. Follow the arrows.

```mermaid
flowchart TD
    A[Python Fundamentals] --> B[Git & GitHub]
    A --> C[NumPy / Pandas / Matplotlib]
    A0[C++ Fundamentals ✓ done] --> A1[C++ STL Mastery]
    A1 --> D[DSA: Complexity + Arrays]

    D --> D2[Searching & Sorting]
    D2 --> D3[Strings, Linked Lists, Stacks, Queues]
    D3 --> D4[Recursion & Backtracking]
    D4 --> D5[Trees & BST]
    D5 --> D6[Graphs]
    D6 --> D7[Dynamic Programming]
    D7 --> D8[Heaps, Tries, Greedy, Bit Manip]

    C --> E[Maths: Linear Algebra, Calculus, Probability]
    E --> F[Classical ML: Regression, Trees, SVM, Clustering]
    F --> G[Neural Networks from Scratch]
    G --> H[PyTorch]
    H --> I[CNNs — Vision]
    H --> J[RNN / LSTM — Sequences]
    J --> K[Attention & Transformers]
    I --> K
    K --> L[Pretrained Models / Hugging Face]
    L --> M[Embeddings & Vector DBs]
    M --> N[RAG Pipelines]
    N --> O[LLM Agents & Evaluation]

    B --> P[FastAPI + Streamlit]
    P --> Q[Docker + Deployment]
    Q --> N

    A --> R[JavaScript Basics]
    R --> S[Solidity & Smart Contracts]
    S --> T[Web3 dApp]

    style A fill:#2d6a4f,color:#fff
    style A0 fill:#95d5b2
    style A1 fill:#2d6a4f,color:#fff
    style D fill:#1d3557,color:#fff
    style K fill:#7b2cbf,color:#fff
    style N fill:#c9184a,color:#fff
    style T fill:#e07a5f,color:#fff
```

**Note:** the two tracks run in parallel and share nothing except your calendar. **C++ → STL → DSA** on one side, **Python → NumPy/Pandas → ML → DL → RAG** on the other. Don't let either language leak into the other track.

**Colour key:** green = start here · dark blue = DSA spine · purple = the concept that unlocks modern AI · red = the most hireable skill in this whole document · orange = side track.

---

## 6. Phase 0 — Setup Week (3 days)

Do this **before** learning anything. Three evenings. It removes every future excuse.

### Day 1 — Infrastructure (2 hrs)

| Task | Link | Notes |
|---|---|---|
| Install Python 3.12+ | [python.org/downloads](https://www.python.org/downloads/) | Tick "Add to PATH" on Windows |
| Install VS Code | [code.visualstudio.com](https://code.visualstudio.com/) | Extensions: Python, Pylance, Jupyter, GitLens, Prettier, **C/C++ (Microsoft)**, Code Runner |
| Set up a C++ toolchain | [MSYS2 / MinGW-w64](https://code.visualstudio.com/docs/cpp/config-mingw) (Windows) · `g++` via Xcode CLT (Mac) · `sudo apt install build-essential` (Linux) | Verify with `g++ --version`. Compile locally — don't live inside LeetCode's editor, it hides real compiler errors. |
| Install Git | [git-scm.com](https://git-scm.com/downloads) | Configure `user.name` and `user.email` immediately |
| Create GitHub account | [github.com](https://github.com) | Username = your real name, lowercase, no `xX_gamer_Xx` |
| Apply for GitHub Student Pack | [education.github.com/pack](https://education.github.com/pack) | **Do this on day 1.** Free Copilot Pro, free domain, free hosting credits. Use your DTU email. |
| Create LeetCode account | [leetcode.com](https://leetcode.com) | Same username as GitHub if possible |
| Create Kaggle account | [kaggle.com](https://www.kaggle.com) | Free GPUs, free courses |
| Create Hugging Face account | [huggingface.co](https://huggingface.co) | You'll host models/demos here later |

### Day 2 — Learn the Tools You'll Live In (3 hrs)

- **Git & GitHub, properly:** [The Missing Semester of Your CS Education — MIT](https://missing.csail.mit.edu/) — do lectures 1 (shell), 2 (shell tools), 5 (command line), 6 (version control). This is the single highest-leverage 4 hours in this entire roadmap and almost nobody does it.
- **Git reference:** [Pro Git Book (free)](https://git-scm.com/book/en/v2) — chapters 1–3 only, as reference.
- **Markdown:** [Markdown Guide](https://www.markdownguide.org/basic-syntax/) — 20 minutes. You'll write READMEs constantly.

**Deliverable:** create a repo `my-roadmap`, push this file to it, and make your first commit. You now have a GitHub contribution.

### Day 3 — The LinkedIn Skeleton (2 hrs)

Don't try to make it perfect. Make it **exist**. Go to [Section 14](#14-linkedin-masterclass) and build the v0 version: photo, headline, education, About. You'll upgrade it monthly as you actually accomplish things.

**Rule:** LinkedIn is a *log* of what you did, not a *promise* of what you'll do. Every time you finish something in this roadmap, it goes on the profile within 48 hours.

---

## 7. Phase 1 — Foundations (Month 1)
### 03 Aug → 30 Aug 2026 · ~115 hours

**Theme:** *Become dangerous with Python. Build the DSA reflex. Stop being a beginner.*

### 7.1 Weekly Breakdown

```mermaid
flowchart LR
    W1["Week 1<br/>Python syntax<br/>Complexity + Arrays"] --> W2["Week 2<br/>Python OOP + files<br/>Sorting + Hashing"]
    W2 --> W3["Week 3<br/>NumPy + Pandas<br/>Binary Search"]
    W3 --> W4["Week 4<br/>Project 1 + Matplotlib<br/>Strings + 2 Pointers"]
    style W1 fill:#264653,color:#fff
    style W2 fill:#2a9d8f,color:#fff
    style W3 fill:#e9c46a
    style W4 fill:#f4a261
```

### 7.2 Python — From Zero to Fluent

You said start from basics. Here's the exact sequence. **Pick ONE primary, use the others as reference.**

**Primary (choose one):**
- **[CS50P — Harvard's Introduction to Programming with Python](https://cs50.harvard.edu/python/)** ← *my recommendation*. Free, rigorous, has real problem sets, and gives a **free verified-style certificate** at [cs50.harvard.edu/certificates](https://cs50.harvard.edu/certificates/). It teaches you to *think*, not to copy.
- **[Python for Everybody Specialization (Coursera)](https://www.coursera.org/specializations/python)** — you have Coursera Plus, so this is free and certificated. Gentler than CS50P.
- **[100 Days of Code: Python — Angela Yu (Udemy)](https://www.udemy.com/course/100-days-of-code/)** — if you learn best by building small things daily.

**Supplements:**
- [Automate the Boring Stuff with Python](https://automatetheboringstuff.com/) — free online book, brilliant for practical scripting
- [Real Python](https://realpython.com/) — best reference site for "how do I actually do X in Python"
- [Python Official Tutorial](https://docs.python.org/3/tutorial/) — get comfortable reading real documentation early. This habit separates good engineers from tutorial-followers.

**What you must be able to do by end of Month 1:**
- [ ] Lists, dicts, sets, tuples — and *when to use which* (this is a DSA question in disguise)
- [ ] List/dict comprehensions
- [ ] Functions, `*args`/`**kwargs`, decorators (at least read them)
- [ ] Classes, `__init__`, inheritance, dunder methods
- [ ] File I/O, JSON, exceptions
- [ ] Virtual environments (`venv`), `pip`, `requirements.txt`
- [ ] Write a 200-line program without googling syntax every 3 minutes

### 7.3 DSA — Starting Striver's A2Z

**The sheet:** [Striver's A2Z DSA Course Sheet — takeuforward](https://takeuforward.org/strivers-a2z-dsa-course/strivers-a2z-dsa-course-sheet-2)

This is the right choice for you. It's structured beginner→advanced, has video explanations for nearly everything, and it's the de-facto standard in Indian college placement prep — meaning your peers and seniors can help you when you're stuck.

**Supporting resources:**
- [takeuforward YouTube — Striver](https://www.youtube.com/@takeUforward) — video explanations for every sheet problem
- [NeetCode 150 / Practice](https://neetcode.io/practice) — best *visual* explanations; use when Striver's explanation doesn't click
- [LeetCode Study Plans](https://leetcode.com/studyplan/) — for topic-specific drilling
- [CSES Problem Set](https://cses.fi/problemset/) — for when you want harder, cleaner problems (later, Month 3+)
- [VisuAlgo](https://visualgo.net/en) — animated data structure visualisations. Underrated. Use it every time a structure feels abstract.

**Language choice: SETTLED — C++ for DSA, Python for AI.**

You already have C++ fundamentals and 16 LeetCode problems in it. That's the right call and you should not second-guess it. C++ is what most DTU peers and most Indian interviewers default to, the STL saves you enormous time, and it never gives you a TLE for language reasons. Python stays in its lane: ML, projects, scripting. Running two languages in parallel sounds harder than it is — after two weeks your brain files them separately, and the context-switch cost is close to zero.

**Do not switch languages mid-roadmap.** Every switch costs you ~1 week of fluency. You've picked; commit.

> **On those 16 problems:** they weren't wasted — you now know what a problem *feels* like, which is genuinely the hardest thing to bootstrap. But solved-at-random doesn't compound, so don't count them toward the 324. Re-solve any you can't reproduce from memory today; they'll take 10 minutes each and they're free wins for the log.

#### 7.3.1 The C++ STL Bootcamp (Week 1 — 4 hours, do this before problem #1)

Knowing C++ syntax and knowing the STL are two different skills, and the STL is where your actual gap is. This is the highest-leverage 4 hours in your entire DSA track — it will cut your average solve time by roughly a third for the next four months.

- **[C++ STL in 1 hour — Striver (takeuforward)](https://www.youtube.com/@takeUforward)** — search "C++ STL" on the channel. It's the first video of the A2Z course for a reason. Watch it, then re-implement every example yourself.
- [GeeksforGeeks — C++ STL Tutorial](https://www.geeksforgeeks.org/cpp/the-c-standard-template-library-stl/) — use as the written reference
- [cppreference.com](https://en.cppreference.com/w/) — the actual documentation. Get comfortable reading it now; it looks intimidating and then it doesn't.
- [learncpp.com](https://www.learncpp.com/) — if any *language* fundamentals feel shaky (references, pointers, pass-by-value vs reference, `const`), sections 1–12 are the best free C++ text online. Dip in as needed; don't read it front to back.

**Checklist — you should be able to use each of these without looking anything up:**

- [ ] `vector` — `push_back`, `size`, `resize`, 2D vectors, passing by reference (`vector<int>&`) so you don't copy
- [ ] `pair`, `make_pair`, `tie`, structured bindings (`auto [a, b] = p;`)
- [ ] `sort` with a custom comparator (lambda) — this shows up constantly
- [ ] `map` vs `unordered_map` — and *why* `unordered_map` can be O(n) worst case
- [ ] `set` vs `unordered_set` vs `multiset`
- [ ] `stack`, `queue`, `deque`, `priority_queue` (including min-heap via `greater<int>`)
- [ ] `string` operations, `substr`, `stoi`, `to_string`
- [ ] Iterators, `begin`/`end`, range-based for loops
- [ ] `lower_bound` / `upper_bound` — you'll use these for binary search constantly
- [ ] `__gcd`, `max_element`, `accumulate`, `reverse`, `next_permutation`
- [ ] `long long` and when integer overflow will silently ruin your submission

**Two habits to build from day one:**
1. Write a reusable `template.cpp` with your includes and fast I/O (`ios_base::sync_with_stdio(false); cin.tie(NULL);`) so you never retype boilerplate.
2. Learn to debug in C++ *without* print statements eventually — but for now, print liberally. Debugging skill is the thing that separates people who enjoy DSA from people who quit it.

**Optional but valuable later (Month 3+):** [CP-Algorithms](https://cp-algorithms.com/) for algorithm reference, and the free [Competitive Programmer's Handbook (PDF)](https://cses.fi/book/book.pdf) — the best written explanation of graph and DP algorithms in existence, and it's all C++.

**Month 1 DSA targets (Striver A2Z Steps 1–3):**

| Week | Topics | Problems |
|---|---|---|
| 1 | Time & space complexity, basic maths, patterns, recursion basics | 15 |
| 2 | Arrays (easy + medium), hashing | 20 |
| 3 | Sorting algorithms (implement all by hand), binary search on arrays | 20 |
| 4 | Strings, two-pointers, sliding window intro | 20 |
| | **Month 1 total** | **~75 problems** |

**The rule that makes DSA actually stick:**
> Attempt for 25 minutes. If stuck, look at the *approach* only (not the code). Attempt again for 15 minutes. Then read the solution, close it, and **rewrite it from memory**. Log it. Revisit after 7 days.

Keep a `dsa-log.md` in your repo: `| Date | Problem | Topic | Difficulty | Time taken | Approach in 1 line | Revisit? |`

### 7.4 Maths Refresh (light, parallel track — 2 hrs/week)

Don't over-invest yet. You need *intuition*, not proofs.
- **[3Blue1Brown — Essence of Linear Algebra](https://www.3blue1brown.com/topics/linear-algebra)** — 15 short videos. Watch one every other day. This is the best maths content ever made.
- **[3Blue1Brown — Essence of Calculus](https://www.3blue1brown.com/topics/calculus)** — same treatment for derivatives/chain rule.
- [Khan Academy — Statistics & Probability](https://www.khanacademy.org/math/statistics-probability) — for the probability you'll need in ML.

### 7.5 Month 1 Deliverables

- [ ] 75 DSA problems logged
- [ ] CS50P (or chosen Python course) completed → **certificate #1**
- [ ] NumPy + Pandas basics done ([Kaggle Learn: Pandas](https://www.kaggle.com/learn/pandas) — free, 4 hrs, **certificate**)
- [ ] **Project 1 shipped** (see [Project Ladder](#12-the-project-ladder))
- [ ] LinkedIn v1 live, 2 posts published
- [ ] 28+ GitHub contribution days

---

## 8. Phase 2 — Core DSA + Classical ML (Month 2)
### 31 Aug → 27 Sep 2026 · ~115 hours

**Theme:** *Linear structures + the actual mathematics of learning. This is where you become interesting.*

### 8.1 DSA — Striver A2Z Steps 4–8

| Week | Topics | Problems |
|---|---|---|
| 5 | Binary search (advanced: on answers, 2D) | 20 |
| 6 | Linked lists (single, double, cycles, reversal) | 20 |
| 7 | Stacks & queues, monotonic stack, sliding window | 22 |
| 8 | Recursion & backtracking (subsets, permutations, N-Queens) | 20 |
| | **Cumulative** | **~157 problems** |

Backtracking is where most people break. Budget extra time. Use [NeetCode's backtracking playlist](https://neetcode.io/practice) alongside Striver.

**Add now:** start doing **1 LeetCode contest every 2 weeks** ([Weekly Contest](https://leetcode.com/contest/)). You'll do badly at first. That's the point — contests expose whether you can perform under time pressure, which is exactly what an interview is.

### 8.2 The Maths You Now Actually Need

Two weeks, focused:
- **[Mathematics for Machine Learning Specialization (Coursera — Imperial College London)](https://www.coursera.org/specializations/mathematics-machine-learning)** — covered by Coursera Plus. Do **Course 1 (Linear Algebra)** and **Course 2 (Multivariate Calculus)**. Skip PCA course for now if time-tight.
- Free alternative: [Mathematics for Machine Learning — the free book](https://mml-book.github.io/) (Deisenroth, Faisal, Ong) + [MIT 18.06 Linear Algebra — Gilbert Strang](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/)
- [StatQuest with Josh Starmer](https://www.youtube.com/@statquest) — **watch this constantly.** It explains every statistics and ML concept better than your professors will. Start with the "Statistics Fundamentals" and "Machine Learning" playlists.

### 8.3 Classical Machine Learning

**Primary course — do this one, properly:**
- **[Machine Learning Specialization — Andrew Ng, DeepLearning.AI (Coursera)](https://www.coursera.org/specializations/machine-learning-introduction)**
  - 3 courses, ~2 months at casual pace — **compress to 4 weeks** at your hours
  - Covered by Coursera Plus → **certificate #2 (a genuinely respected one)**
  - Course 1: Supervised Learning (regression, classification)
  - Course 2: Advanced Algorithms (neural nets intro, decision trees)
  - Course 3: Unsupervised, Recommenders, Reinforcement Learning

**Do alongside, not instead:**
- [Google's Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) — free, excellent, hands-on, and now includes LLM modules
- [Kaggle Learn: Intro to ML](https://www.kaggle.com/learn/intro-to-machine-learning) + [Intermediate ML](https://www.kaggle.com/learn/intermediate-machine-learning) — free micro-certificates, 8 hours total
- [scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html) — **read the actual docs.** Recruiters can tell instantly who has and hasn't.
- [Hands-On Machine Learning with Scikit-Learn, Keras & TensorFlow (Géron)](https://github.com/ageron/handson-ml3) — the notebooks are free on GitHub; this is the best practical ML book that exists

**Concepts you must own by end of Month 2:**
- [ ] Train/validation/test splits, cross-validation, data leakage
- [ ] Bias–variance tradeoff, overfitting, regularisation (L1/L2)
- [ ] Gradient descent — and you can derive it for linear regression on paper
- [ ] Logistic regression, decision trees, random forests, gradient boosting (XGBoost)
- [ ] K-means, PCA
- [ ] Evaluation metrics: accuracy is a trap — know precision, recall, F1, ROC-AUC, confusion matrix, and *when each one lies*
- [ ] Feature engineering & handling imbalanced data

### 8.4 Month 2 Deliverables

- [ ] 157 cumulative DSA problems
- [ ] ML Specialization Courses 1 & 2 done → **certificate #2**
- [ ] Maths for ML Course 1 done
- [ ] **Project 2 + Project 3 shipped**
- [ ] First Kaggle competition entered (any playground competition — [Kaggle Competitions](https://www.kaggle.com/competitions))
- [ ] Resume v1 written
- [ ] LinkedIn: 4 more posts, 100+ connections

---

## 9. Phase 3 — Deep Learning & Transformers (Month 3)
### 28 Sep → 25 Oct 2026 · ~115 hours

**Theme:** *Build a brain from scratch, then build the architecture that runs the modern world.*

⚠️ **Mid-sem exams likely fall in this window.** When they do: drop to the daily floor (1 problem + 1 commit), and push this phase's tail into the Month 4 buffer. Planned, not panicked.

### 9.1 DSA — Trees, Graphs, and the Hard Half

| Week | Topics | Problems |
|---|---|---|
| 9 | Binary trees: traversals, views, LCA, diameter | 22 |
| 10 | BST, heaps / priority queues | 20 |
| 11 | Graphs: BFS, DFS, topological sort, cycle detection | 22 |
| 12 | Graphs: Dijkstra, MST, disjoint set union | 18 |
| | **Cumulative** | **~239 problems** |

Graphs are the highest-frequency "hard" topic in interviews. Do not rush this. [Striver's Graph Series on YouTube](https://www.youtube.com/@takeUforward) is genuinely the best free graph content in any language.

### 9.2 Neural Networks — From Scratch, Then With Tools

**Step 1 — Build it yourself (Week 9–10). This is non-negotiable.**
- **[Neural Networks: Zero to Hero — Andrej Karpathy](https://karpathy.ai/zero-to-hero.html)** ← the most valuable free AI resource on the internet. Start with `micrograd`: you'll build automatic differentiation and backprop in ~100 lines of Python. When you finish this, you will understand neural networks better than most people with an ML certificate.
- [3Blue1Brown — Neural Networks series](https://www.3blue1brown.com/topics/neural-networks) — watch first, for intuition.
- Repo: [karpathy/micrograd](https://github.com/karpathy/micrograd) and [karpathy/nn-zero-to-hero](https://github.com/karpathy/nn-zero-to-hero)

**Step 2 — Learn PyTorch (Week 10–11).**
- [Official PyTorch Tutorials — Learn the Basics](https://pytorch.org/tutorials/beginner/basics/intro.html)
- [Learn PyTorch for Deep Learning: Zero to Mastery (free book + videos)](https://www.learnpytorch.io/) — Daniel Bourke. Excellent, practical.
- [Dive into Deep Learning (d2l.ai)](https://d2l.ai/) — free interactive textbook with PyTorch code. Use as reference.

> **Why PyTorch over TensorFlow?** Research, industry, and every LLM tool has consolidated on PyTorch. Learn it. TensorFlow is a Month-6+ "nice to have."

**Step 3 — Deep Learning theory & vision (Week 11).**
- **[Deep Learning Specialization — Andrew Ng (Coursera)](https://www.coursera.org/specializations/deep-learning)** — 5 courses, covered by Coursera Plus → **certificate #3**. Prioritise Courses 1, 2, 4, 5. Course 3 (ML Strategy) is short and genuinely useful.
- [CS231n — Stanford, CNNs for Visual Recognition](https://cs231n.stanford.edu/) — the notes are free and legendary. Read the notes even if you skip the lectures.
- [fast.ai — Practical Deep Learning for Coders](https://course.fast.ai/) — top-down alternative if Ng's bottom-up approach bores you

**Concepts to own:**
- [ ] Forward/backward pass, computational graphs, autograd
- [ ] Activation functions and why ReLU won
- [ ] Loss functions: MSE, cross-entropy — and *why* cross-entropy for classification
- [ ] Optimisers: SGD → Momentum → RMSProp → Adam
- [ ] Vanishing/exploding gradients, batch norm, dropout, weight init
- [ ] CNNs: convolution, pooling, receptive field, transfer learning
- [ ] RNN → LSTM → why they fail at long sequences (this sets up attention)

### 9.3 Transformers — The Main Event (Week 12)

This is the concept that makes everything else in AI make sense. Sequence:

1. **[The Illustrated Transformer — Jay Alammar](https://jalammar.github.io/illustrated-transformer/)** — read this three times. It's the best explainer written.
2. **[Attention Is All You Need (original paper)](https://arxiv.org/abs/1706.03762)** — read it *after* Alammar. It'll be surprisingly readable.
3. **[The Annotated Transformer — Harvard NLP](https://nlp.seas.harvard.edu/annotated-transformer/)** — the paper, line by line, as runnable PyTorch.
4. **[Let's build GPT: from scratch, in code — Karpathy](https://www.youtube.com/watch?v=kCc8FmEb1nY)** — build a working GPT in ~2 hours of video, several days of your own work. Repo: [karpathy/nanoGPT](https://github.com/karpathy/nanoGPT)
5. **[Hugging Face NLP Course](https://huggingface.co/learn/nlp-course/)** — free, hands-on, teaches you `transformers`, tokenizers, fine-tuning, and datasets. **Free certificate.**

**You must be able to explain, out loud, without notes:**
- [ ] What Q, K, V actually are and why the dot product means "relevance"
- [ ] Why we divide by √d_k
- [ ] Multi-head attention — what each head is doing
- [ ] Positional encoding — why it's needed at all
- [ ] Encoder vs decoder vs encoder-decoder (BERT vs GPT vs T5)
- [ ] What a tokenizer does and why BPE exists

> If you can whiteboard attention in an interview at 2nd year, you are in the top 2% of your batch. This alone is worth Month 3.

### 9.4 Month 3 Deliverables

- [ ] 239 cumulative DSA problems
- [ ] micrograd built from scratch, pushed to GitHub
- [ ] nanoGPT-style mini-GPT trained on a dataset of your choice
- [ ] Deep Learning Specialization (majority) → **certificate #3**
- [ ] Hugging Face NLP Course → **certificate #4**
- [ ] **Project 4 shipped**
- [ ] LinkedIn: a technical post explaining attention in your own words (this kind of post performs *extremely* well)

---

## 10. Phase 4 — LLM Apps, RAG, Blockchain & Portfolio (Month 4)
### 26 Oct → 29 Nov 2026 · ~120 hours

**Theme:** *Turn knowledge into shipped, deployed, hireable artifacts.*

### 10.1 DSA — Dynamic Programming + Consolidation

| Week | Topics | Problems |
|---|---|---|
| 13 | DP: 1D, 2D, grid, subsequences | 22 |
| 14 | DP: strings, LIS, stocks, partition DP | 20 |
| 15 | Tries, greedy, bit manipulation | 18 |
| 16–17 | **Full revision + Striver SDE Sheet** | 25 |
| | **Cumulative** | **~324 problems** |

DP is a pattern-recognition game, not a genius game. Do them in Striver's order and the patterns emerge. Reference: [Striver's DP Series (YouTube)](https://www.youtube.com/@takeUforward).

Revision resource: [Striver's SDE Sheet — Top Coding Interview Problems](https://takeuforward.org/interviews/strivers-sde-sheet-top-coding-interview-problems) — 191 problems, the classic interview set. Use it as your revision layer in weeks 16–17.

### 10.2 RAG & LLM Applications — Your Highest-ROI Skill

This is what companies are hiring for *right now* and what almost no 2nd-year has actually built.

**Learn:**
- **[DeepLearning.AI Short Courses](https://www.deeplearning.ai/short-courses/)** — all free, 1–2 hrs each. Do these in order:
  - *ChatGPT Prompt Engineering for Developers*
  - *Building Systems with the ChatGPT API*
  - *LangChain for LLM Application Development*
  - *LangChain: Chat with Your Data*
  - *Building and Evaluating Advanced RAG*
  - *Preprocessing Unstructured Data for LLM Applications*
- **[LangChain RAG Tutorial (official docs)](https://python.langchain.com/docs/tutorials/rag/)** — build it from docs, not a video
- **[LlamaIndex Documentation](https://docs.llamaindex.ai/en/stable/)** — the other major RAG framework
- **[Pinecone Learning Center](https://www.pinecone.io/learn/)** — the best written material on embeddings, vector search, and chunking strategy
- **[Hugging Face Agents Course](https://huggingface.co/learn/agents-course/)** — free, certificated, and agents are the natural next step after RAG
- **[mlabonne/llm-course (GitHub)](https://github.com/mlabonne/llm-course)** — a superb free curriculum with roadmaps and notebooks for LLM engineering
- **[Chip Huyen's blog](https://huyenchip.com/blog/)** — for how ML systems work in production, which is the thing that separates a student project from an engineer

**RAG concepts you must actually understand (not just wire together):**
- [ ] Embeddings — what a vector actually represents, cosine similarity
- [ ] Chunking strategies: fixed, recursive, semantic — and the tradeoffs
- [ ] Vector databases: [Chroma](https://docs.trychroma.com/), [Qdrant](https://qdrant.tech/documentation/), [FAISS](https://github.com/facebookresearch/faiss), Pinecone
- [ ] Retrieval: dense vs sparse (BM25) vs **hybrid**
- [ ] Re-ranking (cross-encoders) — the single biggest quality win in most RAG systems
- [ ] Evaluation: [RAGAS](https://docs.ragas.io/) — faithfulness, answer relevance, context precision
- [ ] Why RAG fails: bad chunking, no eval, retrieval mismatch, context stuffing

### 10.3 Deployment — Stop Leaving Projects in Notebooks

A notebook is not a project. A deployed link is a project.

- **[FastAPI documentation](https://fastapi.tiangolo.com/tutorial/)** — the tutorial is world-class. Build an API in an afternoon.
- **[Streamlit docs](https://docs.streamlit.io/)** — fastest way to give an ML model a UI. Deploy free on [Streamlit Community Cloud](https://streamlit.io/cloud).
- **[Docker — Get Started](https://docs.docker.com/get-started/)** — containerise at least one project. This single line on a resume separates you from 95% of second-years.
- **[Hugging Face Spaces](https://huggingface.co/spaces)** — free hosting for ML demos with GPU options
- Other free hosting: [Render](https://render.com/), [Railway](https://railway.com/), [Vercel](https://vercel.com/) (for frontends)

### 10.4 Blockchain — The Weekend Sprint (4 weekends, ~30 hrs total)

Saturdays and Sundays only. Do not let this bleed into weekdays.

**Weekend 1 — Concepts + JS basics**
- [Ethereum Developer Docs](https://ethereum.org/en/developers/docs/) — read "Intro to Ethereum," "Smart contracts," "Gas"
- [JavaScript basics — freeCodeCamp](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/) — just enough to be dangerous

**Weekend 2 — Solidity**
- **[CryptoZombies](https://cryptozombies.io/)** — gamified Solidity, genuinely fun, best entry point
- [Solidity Documentation](https://docs.soliditylang.org/) — read the basics section
- [Remix IDE](https://remix.ethereum.org/) — browser-based, zero setup

**Weekend 3–4 — Build & deploy**
- **[Cyfrin Updraft — Solidity & Smart Contract Development](https://updraft.cyfrin.io/)** ← free, and the successor to Patrick Collins' famous course. Highest-quality free blockchain education available. Certificates available.
- [Patrick Collins' full course on GitHub](https://github.com/smartcontractkit/full-blockchain-solidity-course-js) — the 32-hour freeCodeCamp course, all code
- **[SpeedRunEthereum](https://speedrunethereum.com/)** — build challenges with real deployed contracts. Do challenges 0–2.
- [Hardhat](https://hardhat.org/) or [Foundry](https://book.getfoundry.sh/) for the dev environment

**Deliverable:** one deployed smart contract on a testnet (Sepolia) with a minimal React frontend. That's it. That's enough for the resume line and the interview story.

### 10.5 Month 4 Deliverables

- [ ] 324 cumulative DSA problems
- [ ] **Project 5 (RAG) shipped and deployed with a live link**
- [ ] One containerised, deployed API
- [ ] One deployed smart contract + dApp
- [ ] DeepLearning.AI short courses → **certificates #5, #6**
- [ ] Resume v2 finalised (1 page)
- [ ] Portfolio site live (GitHub Pages / Vercel — use your free `.me` domain from the Student Pack)
- [ ] LinkedIn fully built: Featured section populated with all 5 projects
- [ ] Applied to 10+ off-campus internships

---

## 11. The Standard Week Template

Print this. Stick it above your desk.

| Day | Slot 1 (90 min) | Slot 2 (90 min) | Extra |
|---|---|---|---|
| **Mon** | DSA — new topic (theory + 2 problems) | AI track — course/lecture | 30 min: read docs |
| **Tue** | DSA — 3 problems, same topic | AI track — hands-on notebook | — |
| **Wed** | DSA — 3 problems | Project work | 15 min: LinkedIn engagement |
| **Thu** | DSA — 3 problems + revise last week's | AI track — course | — |
| **Fri** | DSA — 2 problems + weekly revision | Project work | Write weekly LinkedIn post |
| **Sat** | Blockchain / dev skills (3 hrs) | Project deep work (3 hrs) | — |
| **Sun** | Contest or mock (2 hrs) | Review week + plan next (1 hr) + AI track (2 hrs) | Update `dsa-log.md`, commit |

**Sunday review ritual (30 min, non-skippable):**
1. Count problems solved. Did you hit target?
2. Which 3 problems did you fail? Add to a `revisit.md`.
3. What did you ship this week? Push it.
4. Update the tracking table in [Section 16](#16-tracking-system--metrics).
5. Write next week's 3 concrete goals.

---

## 12. The Project Ladder

Five projects, each strictly harder than the last. **Every single one must have:** a GitHub repo, a real README (problem → approach → tech → results → how to run → screenshots), and a live deployed link where applicable.

```mermaid
flowchart TD
    P1["<b>P1 · CLI Tool</b><br/>Python fundamentals<br/>Week 3–4"] --> P2["<b>P2 · Data Analysis + Dashboard</b><br/>Pandas, viz, Streamlit<br/>Week 6–7"]
    P2 --> P3["<b>P3 · End-to-End ML System</b><br/>sklearn, FastAPI, deploy<br/>Week 8–9"]
    P3 --> P4["<b>P4 · Deep Learning App</b><br/>PyTorch, CNN/transformer<br/>Week 12–14"]
    P4 --> P5["<b>P5 · RAG Assistant</b><br/>embeddings, vector DB, eval<br/>Week 15–17"]
    P5 --> P6["<b>P6 · dApp</b><br/>Solidity side track<br/>Weekends, Month 4"]

    style P1 fill:#264653,color:#fff
    style P3 fill:#2a9d8f,color:#fff
    style P5 fill:#c9184a,color:#fff
    style P6 fill:#e07a5f,color:#fff
```

### P1 — CLI Tool (Week 3–4)
**Build:** a command-line expense tracker, or a bulk file organiser, or a college timetable manager.
**Must include:** argparse, file/JSON persistence, OOP classes, error handling, unit tests with `pytest`.
**Why it matters:** proves you can write structured Python, not just notebook cells.
**Stretch:** publish it to [PyPI](https://packaging.python.org/en/latest/tutorials/packaging-projects/). A published package as a 2nd-year is a genuine talking point.

### P2 — Data Analysis + Dashboard (Week 6–7)
**Build:** pick a dataset you actually care about — DTU-relevant, IPL, Indian air quality ([CPCB](https://cpcb.nic.in/)), Spotify listening history, or anything from [data.gov.in](https://data.gov.in/).
**Must include:** real data cleaning (messy, missing values), EDA, at least 3 non-obvious insights, Matplotlib/Plotly visuals, deployed Streamlit dashboard.
**Why it matters:** most students show a Kaggle notebook. You'll show a link someone can click.

### P3 — End-to-End ML System (Week 8–9)
**Build:** a prediction service — e.g. student placement predictor, resale price estimator, loan default classifier.
**Must include:** feature engineering, ≥3 models compared, proper cross-validation, honest metrics (with a confusion matrix and a section on what the model gets *wrong*), FastAPI endpoint, Dockerfile, deployed.
**Why it matters:** this is the first project that looks like a job.
**Interview gold:** a README section titled "What I'd do differently with more data."

### P4 — Deep Learning App (Week 12–14)
**Pick one:**
- Image classifier with transfer learning (ResNet/EfficientNet) + Grad-CAM explainability
- Fine-tuned BERT for a classification task (sentiment, topic, spam) on a domain you choose
- Your own trained mini-GPT (from nanoGPT) on a fun corpus — e.g. Hindi poetry, cricket commentary, DTU notices
**Must include:** training curves, ablation ("I tried X, it hurt/helped by Y%"), a Hugging Face Space demo.
**Why it matters:** the ablation section is what makes it look like engineering rather than copying.

### P5 — RAG Assistant (Week 15–17) · **your flagship**
**Build:** something with a real user. Suggestions: a DTU academics assistant over syllabus PDFs and past papers; a research-paper Q&A tool; a codebase explainer.
**Must include:**
- Document ingestion + a *deliberate* chunking strategy (and say why you chose it)
- Embeddings + vector DB (Chroma or Qdrant)
- Hybrid retrieval + a re-ranker
- Citations in the answers
- **Evaluation with RAGAS** — this is the part 99% of student RAG projects skip, and the part that makes an interviewer sit up
- FastAPI backend, Streamlit or React frontend, deployed, Dockerised
**Why it matters:** this is your single most valuable interview artifact. Budget properly for it.

### P6 — dApp (weekends, Month 4)
**Build:** a simple crowdfunding contract, a decentralised voting system, or an NFT minting site.
**Must include:** Solidity contract, tests (Hardhat/Foundry), deployed on Sepolia testnet, minimal React frontend with wallet connect, Etherscan link in the README.

> **Anti-pattern warning:** do not build a to-do app, a calculator, or a tutorial clone. If a search returns 10,000 identical repos, it's not a project — it's homework. Every project above should have *one weird specific choice* that's yours.

---

## 13. Certificates — What's Worth It, What Isn't

Blunt truth: **no certificate has ever gotten anyone hired.** What certificates do is (a) force you through structured content, (b) give you a legitimate LinkedIn post, and (c) act as a weak signal in resume screens. Optimise for (a).

### Tier S — Do these

| Certificate | Provider | Cost | Why |
|---|---|---|---|
| [Machine Learning Specialization](https://www.coursera.org/specializations/machine-learning-introduction) | DeepLearning.AI / Stanford | Coursera Plus | The most recognised ML credential for beginners. Andrew Ng's name carries weight. |
| [Deep Learning Specialization](https://www.coursera.org/specializations/deep-learning) | DeepLearning.AI | Coursera Plus | Depth + breadth. 5 courses. |
| [CS50P / CS50x](https://cs50.harvard.edu/) | Harvard (edX) | Free (verified paid) | Harvard's name, genuinely hard problem sets |
| [Hugging Face NLP Course](https://huggingface.co/learn/nlp-course/) | Hugging Face | Free | Practitioner-respected, hands-on |
| [Hugging Face Agents Course](https://huggingface.co/learn/agents-course/) | Hugging Face | Free | Current, in-demand, rare on student profiles |

### Tier A — Good ROI

| Certificate | Provider | Notes |
|---|---|---|
| [Mathematics for ML Specialization](https://www.coursera.org/specializations/mathematics-machine-learning) | Imperial College | Coursera Plus. Fills the maths gap credibly. |
| [Kaggle Learn micro-courses](https://www.kaggle.com/learn) | Kaggle | Free, 3–8 hrs each. Do Pandas, Intro ML, Intermediate ML, Feature Engineering. |
| [Google ML Crash Course](https://developers.google.com/machine-learning/crash-course) | Google | Free, badge on completion |
| [AWS Certified Cloud Practitioner](https://aws.amazon.com/certification/certified-cloud-practitioner/) | AWS | ~$100. Only if you want cloud roles. Solid resume signal. |
| [Microsoft Azure AI Fundamentals (AI-900)](https://learn.microsoft.com/en-us/credentials/certifications/azure-ai-fundamentals/) | Microsoft | ~$99, often free via student events. Easy, real. |
| [Cyfrin Updraft](https://updraft.cyfrin.io/) | Cyfrin | Free. Best blockchain credential available free. |
| [NPTEL courses](https://nptel.ac.in/) | IITs/IISc | Free to learn, ~₹1000 exam. **Indian recruiters recognise NPTEL.** Look for "Deep Learning" (IIT Madras/Kharagpur) and "Data Structures." An Elite/Gold badge is a genuine signal here. |

### Tier F — Skip

- Any "Certificate of Completion" from a 2-hour YouTube-tier platform
- LinkedIn Learning certificates (low signal, everyone has them)
- "Internship certificates" from unpaid virtual internship mills — recruiters know exactly what these are
- Anything where the assessment is a 10-question MCQ

> **Rule:** if you can get the certificate without being able to *do* the thing, the certificate is worthless. Put your energy into the projects.

---

## 14. LinkedIn Masterclass

You have no profile. Good — you get to build it correctly instead of fixing a bad one.

### 14.1 The Core Principle

LinkedIn is not a resume. It's a **search engine + a proof-of-work log**.
- The *search engine* part means keywords matter (recruiters filter by them).
- The *proof-of-work* part means what you post matters more than what you claim.

A 2nd-year with 5 project posts and 400 connections outranks a 4th-year with a blank profile every single time.

### 14.2 Build Order (v0 — do it in Phase 0, 90 minutes)

```mermaid
flowchart LR
    A["Photo +<br/>Banner"] --> B["Headline"]
    B --> C["About"]
    C --> D["Education"]
    D --> E["Skills"]
    E --> F["Custom URL"]
    F --> G["Open to Work<br/>(recruiters only)"]
    style B fill:#0a66c2,color:#fff
    style C fill:#0a66c2,color:#fff
```

**1. Photo** — plain background, good light, shoulders up, you looking at camera, neutral or slight smile, collared shirt or plain tee. Phone camera is fine. Profiles with photos get dramatically more views. No group crops, no sunglasses, no filters.

**2. Banner** — don't leave the default blue. Make a simple one in [Canva](https://www.canva.com/) (free) with your name + focus area (e.g. "AI/ML · Full Stack · DTU '29"). Takes 10 minutes.

**3. Headline (220 chars — the single most important field).**

❌ `Student at Delhi Technological University`
❌ `Aspiring Software Engineer | Passionate about coding | Hardworking`

✅ Template: `[Year] @ DTU | [What you do] | [Specific tech] | [Proof or goal]`

Examples you can adapt:
- `2nd Year CSE @ DTU | Learning ML & Deep Learning in public | Python · PyTorch · scikit-learn | Building & shipping projects weekly`
- `CSE Undergrad @ DTU | Building AI applications — RAG, transformers, LLM systems | 300+ DSA problems | Open to SDE/ML internships`

**Rules:** include your branch and college (recruiters filter by college). Include actual technology names (keyword search). Delete "aspiring," "passionate," "enthusiast," "hardworking," "seeking opportunities." They are noise and they signal that you have nothing concrete yet.

**4. About section (2,600 chars).** Write it in first person. Structure:

```
[Line 1 — who you are and what you're building toward. One sentence.]

[Para 2 — what you're actively learning right now, with specifics.
Name the courses, the tech, the numbers.]

[Para 3 — what you've built. 2–3 projects, one line each,
with the outcome not just the tech.]

[Para 4 — what you're looking for and how to reach you.]

Tech: Python · C++ · PyTorch · scikit-learn · FastAPI · Docker · Git · SQL
📩 your.email@dtu.ac.in
```

Fill-in draft for **today** (update it monthly):

> I'm a second-year CSE student at Delhi Technological University, currently going deep on machine learning and data structures — and building in public as I go.
>
> Right now I'm working through Striver's A2Z DSA sheet (currently at X problems), the DeepLearning.AI Machine Learning Specialization, and building small projects to make the concepts stick. I'm documenting the whole thing on GitHub.
>
> Recent builds:
> • [Project name] — [one-line what it does and one result/number]
> • [Project name] — [same]
>
> I'm interested in ML engineering and backend systems, and I'm looking for summer 2027 internships where I can work on real problems with people who'll push me. Always happy to connect with students and engineers working on similar things.
>
> Tech: Python · C++ · PyTorch · scikit-learn · Pandas · FastAPI · Git
> 📩 [email]

**5. Education** — DTU, degree, branch, expected graduation year. Add relevant coursework. Add any society/club involvement.

**6. Skills (add up to 50, order matters).** Pin your top 3 to match your headline. Add as you learn — don't add PyTorch in week 1.
Priority list: `Python`, `C++`, `Data Structures`, `Algorithms`, `Machine Learning`, `Deep Learning`, `PyTorch`, `scikit-learn`, `Pandas`, `NumPy`, `SQL`, `Git`, `FastAPI`, `Docker`, `Natural Language Processing`, `Large Language Models`, `RAG`, `Solidity`.

**7. Custom URL** — `linkedin.com/in/yourname`. Settings → Edit public profile & URL. Put it on your resume.

**8. "Open to Work"** — set it to **recruiters only** (not the green banner) until you're in placement season.

### 14.3 The Sections Most Students Never Fill (fill them)

| Section | What to put | When |
|---|---|---|
| **Featured** | Pin your best 3 projects — GitHub links, live demos, a post you wrote. This is the first thing a recruiter scrolls to. | After Project 2 |
| **Projects** | Each project with description, tech, and link. Mirror your resume. | Ongoing |
| **Licenses & Certifications** | Every certificate from Section 13, with credential ID and link | As earned |
| **Courses** | Relevant DTU coursework | Month 1 |
| **Honors & Awards** | Hackathons, contests, ranks, scholarships | As earned |
| **Volunteering** | Society roles, teaching, event organising | Month 1 |

### 14.4 The Posting Strategy — Where the Real Leverage Is

**Cadence: one post per week. 17 posts over this roadmap.** That's it. Consistency beats virality.

**A post formula that works (and isn't cringe):**

```
[Hook — one specific line, no "I'm excited to share"]

[3–6 lines of what you actually did/learned, with specifics]

[1–2 lines: what surprised you or what you got wrong]

[Link to repo/demo]

[One question to the reader]

#MachineLearning #Python #DSA #DTU
```

**Post ideas mapped to your roadmap:**

| Week | Post |
|---|---|
| 2 | "I'm starting a 4-month plan to go from zero to internship-ready. Here's the plan, publicly." *(accountability post — these perform well and hold you to it)* |
| 4 | Project 1 launch + what you learned about writing structured Python |
| 6 | "50 DSA problems in. Here are the 3 patterns that show up everywhere." |
| 8 | Project 2 dashboard + 3 insights from the data |
| 10 | Project 3 + "why accuracy was the wrong metric for my model" |
| 12 | "I built a neural network from scratch. Here's what backprop actually does." + micrograd repo |
| 14 | "Explaining attention without the maths" — diagram + your own words |
| 16 | Project 4 launch, with the ablation table |
| 17 | Project 5 RAG launch + "5 things that broke in my RAG pipeline" |

> **The single best-performing category for students:** "I built X, here's what broke and how I fixed it." Failure-plus-fix posts get far more genuine engagement than success announcements, and they read as competence rather than self-promotion.

**What NOT to post:** motivational quotes, "grateful and humbled" for a 2-hour certificate, engagement-bait polls, reposting others without commentary, screenshots of a LeetCode streak with no content.

### 14.5 Network Building — Do This Deliberately

**Target: 500+ connections by end of Month 4.**

- **Week 1:** connect with your entire DTU batch + seniors. Search "Delhi Technological University" → People → filter by school. Send 15–20 requests/day (LinkedIn caps at ~100/week).
- **Every week:** connect with 5 DTU alumni working at companies you want. Use the **Alumni tool**: go to the DTU school page → Alumni → filter by "where they work" and "what they do."
- **Always add a note** to alumni requests. Template:

> Hi [Name], I'm a 2nd-year CSE student at DTU. I saw you're working on [specific thing] at [company] — I'm currently learning [related topic] and building [project]. Would love to follow your work. Thanks!

- **Ask for advice, never for referrals** (at this stage). A referral request from a stranger gets ignored. An advice request from a junior at the same college gets answered surprisingly often.
- **Engage 15 min/day:** comment substantively on 3 posts. Not "Great post!" — add a thought, ask a question, share an experience. Comments are how you become visible without posting.
- **Follow:** Andrej Karpathy, Andrew Ng, Chip Huyen, Santiago (@svpino), Striver (Raj Vikramaditya), and 10 engineers at target companies.

### 14.6 Monthly LinkedIn Checklist

- [ ] Update headline if it's out of date
- [ ] Update About with new numbers/projects
- [ ] Add new certificates
- [ ] Add new project to Projects + Featured
- [ ] 4 posts published
- [ ] 40+ new relevant connections
- [ ] Skills updated

---

## 15. GitHub Profile Engineering

Your GitHub is more credible than your LinkedIn to anyone technical. Treat it as a product.

### 15.1 Profile README

Create a repo named exactly your username (e.g. `github.com/yourname/yourname`) with a `README.md`. It renders on your profile.

Include:
- One line on who you are and what you're building
- What you're currently learning (update monthly)
- **Pinned project table** with links + live demos
- Tech stack badges ([shields.io](https://shields.io/))
- Contribution stats ([github-readme-stats](https://github.com/anuraghazra/github-readme-stats))
- LinkedIn + email

### 15.2 Repo Hygiene (this is what separates you)

Every repo you want seen must have:

- [ ] A clear, non-generic name (`dtu-syllabus-rag`, not `project1`)
- [ ] A **README** with: what it does → why → screenshot/GIF → tech stack → setup steps → results → limitations
- [ ] `requirements.txt` or `pyproject.toml`
- [ ] `.gitignore` ([gitignore.io](https://www.toptal.com/developers/gitignore))
- [ ] A licence (MIT is fine)
- [ ] Meaningful commit messages — `fix: handle empty chunks in retriever`, not `update` × 40
- [ ] No committed API keys. Use `.env` + `python-dotenv`. **Ever committing a key is a red flag an interviewer will notice.**

### 15.3 Pin the Right 6

Pinned repos should be your 5 projects + your `my-roadmap` repo (which shows planning and self-direction — genuinely rare and genuinely attractive).

---

## 16. Tracking System & Metrics

Copy this table into your `my-roadmap` repo and update it every Sunday.

### 16.1 Weekly Tracker

| Wk | Dates | DSA (target/actual) | Cumulative | Course progress | Project | Posts | Commits | Notes |
|---|---|---|---|---|---|---|---|---|
| 0 | Aug 3–5 | Setup | 0 | — | — | 0 | | Phase 0 |
| 1 | Aug 6–9 | 15 / | | Python | — | 1 | | |
| 2 | Aug 10–16 | 20 / | | Python | — | 1 | | |
| 3 | Aug 17–23 | 20 / | | Python + Pandas | P1 | 1 | | |
| 4 | Aug 24–30 | 20 / | 75 | Pandas/NumPy | P1 ✅ | 1 | | Month 1 review |
| 5 | Aug 31–Sep 6 | 20 / | | Maths + ML C1 | — | 1 | | |
| 6 | Sep 7–13 | 20 / | | ML C1 | P2 | 1 | | |
| 7 | Sep 14–20 | 22 / | | ML C2 | P2 ✅ | 1 | | |
| 8 | Sep 21–27 | 20 / | 157 | ML C2/C3 | P3 | 1 | | Month 2 review · Resume v1 |
| 9 | Sep 28–Oct 4 | 22 / | | micrograd | P3 ✅ | 1 | | ⚠️ mid-sems? |
| 10 | Oct 5–11 | 20 / | | PyTorch | — | 1 | | |
| 11 | Oct 12–18 | 22 / | | DL Spec | — | 1 | | |
| 12 | Oct 19–25 | 18 / | 239 | Transformers | P4 | 1 | | Month 3 review |
| 13 | Oct 26–Nov 1 | 22 / | | nanoGPT + HF | P4 ✅ | 1 | | Blockchain W1 |
| 14 | Nov 2–8 | 20 / | | LLM/RAG courses | P5 | 1 | | Blockchain W2 |
| 15 | Nov 9–15 | 18 / | | RAG + eval | P5 | 1 | | Blockchain W3 |
| 16 | Nov 16–22 | 12 / | | Deployment | P5 ✅ | 1 | | Blockchain W4 · Resume v2 |
| 17 | Nov 23–29 | 13 / | 324 | Revision | Portfolio | 1 | | **Final review** |

### 16.2 The Four Numbers That Matter

Track only these. Everything else is vanity.

```mermaid
flowchart LR
    A["<b>Problems solved</b><br/>target 324"] --- B["<b>Projects deployed</b><br/>target 5"]
    B --- C["<b>Days with a commit</b><br/>target 110+/120"]
    C --- D["<b>People who know<br/>your work</b><br/>target 500 connections<br/>+ 5 real conversations"]
    style A fill:#1d3557,color:#fff
    style B fill:#2a9d8f,color:#fff
    style C fill:#e9c46a
    style D fill:#c9184a,color:#fff
```

### 16.3 Monthly Self-Review Questions

At each month boundary, answer these in writing in your repo:
1. What can I do now that I could not do 4 weeks ago? (Be specific — "I can implement Dijkstra without looking" not "I improved at graphs.")
2. Where did I *pretend* to learn something? (Watched a video, didn't code it.) Go back and code it.
3. What did I ship?
4. What's the one thing slowing me down, and what am I changing next month?

---

## 17. Failure Modes That Kill Roadmaps

I've watched every one of these end a plan. Read them now so you recognise them later.

| Failure mode | What it looks like | The fix |
|---|---|---|
| **Tutorial hell** | You've watched 40 hours of video and built nothing | Hard rule: for every 1 hour of video, 2 hours of your own code. No exceptions. |
| **Course collecting** | 6 Coursera courses at 30% each | One primary course at a time. Finish it. |
| **The perfect start** | Restarting the plan every Monday because last week was imperfect | Never restart. Resume from where you are. A missed week is 6% of the plan, not the end of it. |
| **DSA-only tunnel** | 400 problems, zero projects, nothing to talk about | Projects are what interviews are *about*. DSA gets you in the door; projects get you the offer. |
| **Notebook graveyard** | 12 `.ipynb` files, nothing deployed | A project isn't done until someone else can use it via a link. |
| **Copy-paste projects** | Followed a tutorial exactly, can't explain a line | For every project: change something. Add a feature the tutorial didn't have. Then you own it. |
| **Comparison spiral** | Someone on LinkedIn has 3 internships at 2nd year | You're comparing your Week 3 to someone's Year 3. Track your own table, not theirs. |
| **Burnout at week 6** | You did 45 hrs/week for 5 weeks and now can't open a laptop | 28 hrs/week, sustainably, for 17 weeks beats 45 for 5. The plan already accounts for this. Take the deload. |
| **Silent learning** | Great work, zero public trace | If it's not on GitHub and LinkedIn, for hiring purposes it did not happen. |
| **Breadth without depth** | A little blockchain, a little ML, a little web dev, nothing deep | Your *depth* is AI/ML + DSA. Everything else is a supporting note. Be known for one thing. |

---

## 18. What Happens After Month 4

You'll be at the end of November, mid-3rd-semester, with a real profile. The next 6 months (Dec 2026 – May 2027) should look like:

```mermaid
flowchart TD
    A["<b>Dec 2026 – Jan 2027</b><br/>CS fundamentals: OS, DBMS, CN, OOP<br/>+ SQL + system design basics"] --> B["<b>Feb – Mar 2027</b><br/>Advanced DSA · 500+ problems<br/>Mock interviews · Open source contributions"]
    B --> C["<b>Apr – May 2027</b><br/>Off-campus internship applications<br/>Summer internship / research project"]
    C --> D["<b>Jul 2027 onward</b><br/>On-campus internship season<br/>(5th–6th sem) — you arrive prepared"]
    style A fill:#264653,color:#fff
    style D fill:#c9184a,color:#fff
```

**Things to add then, not now:**
- **CS core subjects** — recruiters at DTU test OS/DBMS/CN heavily. Resource: [Gate Smashers](https://www.youtube.com/@GateSmashers) (YouTube), [Neso Academy](https://www.youtube.com/@nesoacademy)
- **SQL** — [SQLBolt](https://sqlbolt.com/), [LeetCode SQL 50](https://leetcode.com/studyplan/top-sql-50/)
- **System design basics** — [System Design Primer (GitHub)](https://github.com/donnemartin/system-design-primer), [ByteByteGo](https://bytebytego.com/)
- **Open source** — start with [good-first-issue](https://goodfirstissue.dev/), aim for [Hacktoberfest](https://hacktoberfest.com/) Oct 2027 or GSoC
- **Hackathons** — [Devfolio](https://devfolio.co/), [Unstop](https://unstop.com/), [MLH](https://mlh.io/). One good hackathon project ≈ one month of solo work in terms of resume value.
- **Competitive programming** (optional) — [Codeforces](https://codeforces.com/) if you want quant/high-tier product roles

---

## 19. Master Resource Index

### DSA
- [Striver's A2Z DSA Sheet](https://takeuforward.org/strivers-a2z-dsa-course/strivers-a2z-dsa-course-sheet-2) · [Striver's SDE Sheet](https://takeuforward.org/interviews/strivers-sde-sheet-top-coding-interview-problems) · [takeuforward YouTube](https://www.youtube.com/@takeUforward)
- [NeetCode](https://neetcode.io/practice) · [LeetCode Study Plans](https://leetcode.com/studyplan/) · [CSES](https://cses.fi/problemset/) · [VisuAlgo](https://visualgo.net/en) · [GeeksforGeeks](https://www.geeksforgeeks.org/)

### C++ (your DSA language)
- [learncpp.com](https://www.learncpp.com/) · [cppreference](https://en.cppreference.com/w/) · [GfG STL Tutorial](https://www.geeksforgeeks.org/cpp/the-c-standard-template-library-stl/) · [HackerRank C++ track](https://www.hackerrank.com/domains/cpp) · [CP-Algorithms](https://cp-algorithms.com/) · [Competitive Programmer's Handbook (free PDF)](https://cses.fi/book/book.pdf)

### Python & Programming Foundations
- [CS50P](https://cs50.harvard.edu/python/) · [Python for Everybody](https://www.coursera.org/specializations/python) · [Automate the Boring Stuff](https://automatetheboringstuff.com/) · [Real Python](https://realpython.com/) · [Python Docs](https://docs.python.org/3/)
- [MIT Missing Semester](https://missing.csail.mit.edu/) · [Pro Git](https://git-scm.com/book/en/v2) · [roadmap.sh](https://roadmap.sh/)

### Maths
- [3Blue1Brown](https://www.3blue1brown.com/) · [MML Book (free)](https://mml-book.github.io/) · [MIT 18.06 Linear Algebra](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/) · [Khan Academy Stats](https://www.khanacademy.org/math/statistics-probability) · [StatQuest](https://www.youtube.com/@statquest)

### Machine Learning
- [ML Specialization — Andrew Ng](https://www.coursera.org/specializations/machine-learning-introduction) · [Google ML Crash Course](https://developers.google.com/machine-learning/crash-course) · [Kaggle Learn](https://www.kaggle.com/learn) · [scikit-learn docs](https://scikit-learn.org/stable/user_guide.html) · [Hands-On ML notebooks](https://github.com/ageron/handson-ml3)

### Deep Learning & Neural Networks
- [Karpathy — Zero to Hero](https://karpathy.ai/zero-to-hero.html) · [micrograd](https://github.com/karpathy/micrograd) · [nanoGPT](https://github.com/karpathy/nanoGPT)
- [Deep Learning Specialization](https://www.coursera.org/specializations/deep-learning) · [fast.ai](https://course.fast.ai/) · [d2l.ai](https://d2l.ai/) · [CS231n](https://cs231n.stanford.edu/) · [PyTorch Tutorials](https://pytorch.org/tutorials/) · [Learn PyTorch (Bourke)](https://www.learnpytorch.io/)

### Transformers & NLP
- [Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) · [Attention Is All You Need](https://arxiv.org/abs/1706.03762) · [Annotated Transformer](https://nlp.seas.harvard.edu/annotated-transformer/) · [Let's build GPT (Karpathy)](https://www.youtube.com/watch?v=kCc8FmEb1nY) · [HF NLP Course](https://huggingface.co/learn/nlp-course/) · [CS224n Stanford](https://web.stanford.edu/class/cs224n/)

### LLMs, RAG & Agents
- [DeepLearning.AI Short Courses](https://www.deeplearning.ai/short-courses/) · [LangChain RAG Tutorial](https://python.langchain.com/docs/tutorials/rag/) · [LlamaIndex Docs](https://docs.llamaindex.ai/en/stable/) · [Pinecone Learn](https://www.pinecone.io/learn/) · [RAGAS](https://docs.ragas.io/) · [Chroma](https://docs.trychroma.com/) · [Qdrant](https://qdrant.tech/documentation/) · [HF Agents Course](https://huggingface.co/learn/agents-course/) · [mlabonne/llm-course](https://github.com/mlabonne/llm-course) · [Chip Huyen's blog](https://huyenchip.com/blog/)

### Deployment & Engineering
- [FastAPI](https://fastapi.tiangolo.com/tutorial/) · [Streamlit](https://docs.streamlit.io/) · [Docker Get Started](https://docs.docker.com/get-started/) · [HF Spaces](https://huggingface.co/spaces) · [Render](https://render.com/) · [Vercel](https://vercel.com/)

### Blockchain
- [Cyfrin Updraft](https://updraft.cyfrin.io/) · [CryptoZombies](https://cryptozombies.io/) · [Ethereum Dev Docs](https://ethereum.org/en/developers/docs/) · [Solidity Docs](https://docs.soliditylang.org/) · [SpeedRunEthereum](https://speedrunethereum.com/) · [Foundry Book](https://book.getfoundry.sh/) · [Hardhat](https://hardhat.org/) · [Remix IDE](https://remix.ethereum.org/) · [Patrick Collins course repo](https://github.com/smartcontractkit/full-blockchain-solidity-course-js)

### Career & Community
- [GitHub Student Pack](https://education.github.com/pack) · [Devfolio](https://devfolio.co/) · [Unstop](https://unstop.com/) · [MLH](https://mlh.io/) · [Good First Issue](https://goodfirstissue.dev/) · [NPTEL](https://nptel.ac.in/)

---

## Final Word

You're starting at zero with roughly 480 hours and a clear map. That is a genuinely strong position — most people at your stage have neither the map nor the honesty about where they're starting from.

The plan will survive contact with reality only if you protect two things: **the daily floor** (one problem, one commit, even on the worst days) and **the Sunday review** (30 minutes, no exceptions). Everything else in this document is negotiable. Those two are not.

Open this file on Sunday. Tick the boxes. Commit the file.

**Start date: 03 August 2026. Review date: 29 November 2026.**

---

*Built as a living document — edit it, argue with it, and change it as you learn what actually works for you. A roadmap you've modified is a roadmap you own.*
