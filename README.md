# **Roadmap**

> **My version of this roadmap:** I'm studying it in **Rust** (with **C++** for concepts Rust doesn't cover, like classic OOP), and every resource is a **reading** (books, official docs, websites, articles). No videos.
> * **Main** means read this one. **Extra** means use it when the main one doesn't click, or for a second angle.
> * **(paid)** marks books that cost money. Everything else is free to read online.
> * Interactive sites (VisuAlgo, SQLBolt, problem judges) count, because they are read-and-do, not watch.

## **Foundational Level 1: Programming, OOP, & DSA (6–12 Months)**
This initial phase is crucial. It's like building the foundation of a house; skipping it will lead to instability later on.

Read the Rust material first, then data structures, then algorithms, and start solving problems from the second month onward.

### **Programming Language: Rust** _(the roadmap's options: Rust, C++, C#, Java, Python)_
I studied C++ before, so I'm restarting in Rust. Its official learning material is all free text, which fits the reading-only rule. C++ already taught me memory, references, and stack vs. heap; the borrow checker is the new part.

* #### **Structured Programming**
    * [ ] Data Types
    * [ ] Variables
    * [ ] Operators
    * [ ] Conditional Statements (if, match)
    * [ ] Looping Constructs (for, while, loop)
    * [ ] Functions
    * [ ] Structs
    * **Main:** [The Rust Programming Language](https://doc.rust-lang.org/book/) ("the Book"), chapters 1–9
    * **Extra:** [Rustlings](https://github.com/rust-lang/rustlings) exercises alongside each chapter; [Rust by Example](https://doc.rust-lang.org/rust-by-example/); the [standard library docs](https://doc.rust-lang.org/std/) as a reference; _Programming Rust_, 2nd ed., Blandy, Orendorff & Tindall **(paid)**
* #### **Object-Oriented Programming (OOP) Paradigm** _(studied in C++, contrasted with Rust)_
    Rust has no classes or class inheritance, so I study classic OOP in **C++**, then see how Rust gets the same goals another way.
    * [ ] Inheritance _(Rust: composition plus traits)_
    * [ ] Encapsulation _(Rust: modules and visibility)_
    * [ ] Abstraction _(Rust: traits)_
    * [ ] Polymorphism _(Rust: generics and trait objects)_
    * **Main (C++):** [learncpp.com](https://www.learncpp.com/), chapters 14 ("Introduction to Classes", incl. 14.8 on encapsulation), 24 ("Inheritance"), and 25 ("Virtual Functions", incl. 25.7 on abstract base classes and interfaces)
    * **Main (Rust contrast):** The Book, chapters 10 (generics, traits) and 18 ("Object-Oriented Programming Features of Rust")
    * **Extra:** Rust by Example, Traits section; [Rust Design Patterns](https://rust-unofficial.github.io/patterns/)
    * _Rule of thumb:_ wherever Rust doesn't really cover a classic concept, study it in C++ and keep the Rust way as the contrast.

### **Data Structures**
* #### **Linear**
    * [ ] Array, Dynamic Array
    * [ ] Linked List
    * [ ] Stack
    * [ ] Queue
    * **Main:** [Open Data Structures](https://opendatastructures.org/), Pat Morin, chapters 1–3 (read the ideas, write them in Rust)
    * **Extra:** [Learn Rust With Entirely Too Many Linked Lists](https://rust-unofficial.github.io/too-many-lists/) (linked lists are harder in Rust because of ownership); the Book, ch. 8 (`Vec`) and ch. 15 (`Box`, `Rc`, `RefCell`); [VisuAlgo](https://visualgo.net/en)
* #### **Non-Linear**
    * [ ] Tree (specifically Binary Search Tree)
    * [ ] Dictionary (Set, Hash Table)
    * [ ] Graph
    * **Main:** Open Data Structures, chapters 5 (hashing), 6–7 (BSTs), 12 (graphs)
    * **Extra:** [Algorithms](https://jeffe.cs.illinois.edu/teaching/algorithms/), Jeff Erickson, graph chapters; [`std::collections`](https://doc.rust-lang.org/std/collections/) docs for `HashMap`, `HashSet`, `BTreeMap`; _Introduction to Algorithms_ (CLRS) **(paid)** as a reference only

### **Algorithms**
* #### **Searching**
    * [ ] Binary Search
    * [ ] Linear Search
    * **Main:** [Competitive Programmer's Handbook](https://cses.fi/book/book.pdf), Antti Laaksonen, ch. 3
    * **Extra:** [cp-algorithms](https://cp-algorithms.com/); [`slice::binary_search`](https://doc.rust-lang.org/std/primitive.slice.html#method.binary_search) in the std docs
* #### **Sorting**
    * [ ] Bubble Sort
    * [ ] Quick Sort
    * [ ] Merge Sort
    * **Main:** Competitive Programmer's Handbook, ch. 3; Erickson, ch. 1 (recursion, mergesort, quicksort)
    * **Extra:** Open Data Structures, ch. 11; [TheAlgorithms/Rust](https://github.com/TheAlgorithms/Rust) to compare your code
* #### **Graph Traversal**
    * [ ] BFS (Breadth-First Search)
    * [ ] DFS (Depth-First Search)
    * **Main:** Competitive Programmer's Handbook, ch. 11–12
    * **Extra:** Erickson, ch. 5–6
* #### **Other Techniques**
    * [ ] Backtracking and Recursion — **Main:** Erickson, ch. 1–2. **Extra:** Competitive Programmer's Handbook, ch. 5
    * [ ] Greedy Algorithms — **Main:** Erickson, ch. 4. **Extra:** Competitive Programmer's Handbook, ch. 6
    * [ ] Dynamic Programming — **Main:** Erickson, ch. 3. **Extra:** Competitive Programmer's Handbook, ch. 7
* _Optional gentle on-ramp:_ _Grokking Algorithms_, 2nd ed., Aditya Bhargava **(paid)**. Short and illustrated, a good first pass before Erickson.

### **Problem Solving** _(on platforms like LeetCode/HackerRank)_
* [ ] Easy: 50–100 problems
* [ ] Medium: 15–40 problems
* **Main:** [LeetCode](https://leetcode.com/) in Rust, using the written editorials and discussion posts, not the video solutions.
* **Extra:** [CSES Problem Set](https://cses.fi/problemset/), which pairs with the Competitive Programmer's Handbook and accepts Rust.
* **Structure:** [USACO Guide](https://usaco.guide/), Bronze then Silver, for topic order and explanations (its code is C++/Java/Python, so translate to Rust).
* Solve problems for each topic right after reading it, instead of saving them all for the end.

### **Projects**
* [ ] Build a small project to apply what you've learned (e.g., a management system for a pharmacy, HR, or school, or games like Snake and Pong).
    * Management system: a command-line app in Rust with structs, traits, and saving to a file. Use [serde](https://serde.rs/) for JSON and [The Rust CLI book](https://rust-cli.github.io/book/).
    * Snake or Pong: [macroquad](https://macroquad.rs/) and its examples; [Bevy](https://bevyengine.org/learn/) is the bigger option later.
    * More ideas with written step-by-step guides: [build-your-own-x](https://github.com/codecrafters-io/build-your-own-x) (filter for Rust and skip the video entries).

_This entire phase should take approximately **6–12 months** to complete thoroughly._

***

## **Foundational Level 2 (Ideal Path): Core CS Principles**
These subjects can be studied in parallel and don't always require immediate practical application. For guidance, check university course maps, such as the [CS Course Map Guides from UC Berkeley](https://hkn.eecs.berkeley.edu/courseguides). [Teach Yourself CS](https://teachyourselfcs.com/) is a good all-text companion for this level.

* [ ] Operating Systems
    * **Main:** [Operating Systems: Three Easy Pieces (OSTEP)](https://pages.cs.wisc.edu/~remzi/OSTEP/), Arpaci-Dusseau
    * **Extra:** the [xv6 book](https://pdos.csail.mit.edu/6.828/) from MIT 6.1810; _Computer Systems: A Programmer's Perspective_ (CS:APP) **(paid)** as a bridge to the machine; [Writing an OS in Rust](https://os.phil-opp.com/) once OSTEP is done
* [ ] Databases
    * **Main:** _Database System Concepts_, Silberschatz **(paid)**; free route: [CMU 15-445](https://15445.courses.cs.cmu.edu/) written lecture notes on each semester's schedule page
    * **Extra:** [SQLBolt](https://sqlbolt.com/) for SQL practice; the [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html); [Use The Index, Luke](https://use-the-index-luke.com/); [Architecture of a Database System](https://dsf.berkeley.edu/papers/fntdb07-architecture.pdf) (paper)
    * Start hands-on with SQLBolt and the PostgreSQL tutorial, then read the 15-445 notes for internals.
* [ ] Networking
    * **Main:** [Computer Networks: A Systems Approach](https://book.systemsapproach.org/), Peterson & Davie
    * **Extra:** _Computer Networking: A Top-Down Approach_, Kurose & Ross **(paid)**; [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/) for sockets; [High Performance Browser Networking](https://hpbn.co/)
* [ ] Software Engineering (e.g., Agile methodologies)
    * **Main:** [Software Engineering at Google](https://abseil.io/resources/swe-book)
    * **Extra:** [The Scrum Guide](https://scrumguides.org/scrum-guide.html); [Agile Manifesto](https://agilemanifesto.org/); [Pro Git](https://git-scm.com/book/en/v2); [The Missing Semester](https://missing.csail.mit.edu/) lecture notes; _The Pragmatic Programmer_ **(paid)**

***

## **Learning in the Age of AI (2026 update)**
AI agents now start over 40% of pull requests on GitHub ([Octoverse 2026](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)), but the fundamentals matter more, not less, because you have to judge code you did not write ([Osmani, Agentic Engineering](https://addyosmani.com/blog/agentic-engineering/)).

* **Do Levels 1–2 without AI writing your code.** Use AI to explain and quiz you, not to produce answers. A 2026 meta-analysis of 23 studies found no evidence that generative AI improves learning ([arXiv 2605.04779](https://arxiv.org/pdf/2605.04779)), and an IEEE TSE study found AI users finished twice as much but understood their code 12.5% less ([IEEE](https://ieeexplore.ieee.org/document/11458664), via [TechTarget](https://www.techtarget.com/ai/tip/The-risks-of-AI-overreliance-in-software-engineering)).
* **Aim for a "T shape":** strong CS fundamentals plus depth in one or two durable areas, not one tool ([Osmani, The Next Two Years](https://addyosmani.com/blog/next-two-years/); [Fowler et al., Expert Generalists](https://www.martinfowler.com/articles/expert-generalist.html)).

***

## **Foundational Level 3: Track/Domain Fundamentals**
Focus on understanding the core principles of your chosen specialization (e.g., web, mobile, game development). Read the domain's foundational material to get an introduction to it.

* **Pick a broad domain and treat it as your depth.** Backend, full-stack, or systems hold up best in the 2026 data. Frontend-only and native iOS/Android-only titles are shrinking fastest, while full-stack is becoming the norm ([Pragmatic Engineer, Jun 2026](https://newsletter.pragmaticengineer.com/p/the-job-market-in-2026-part-2)).
* Rust fits backend and systems well, and it is the fastest-growing major language on GitHub ([Octoverse 2026](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)).
* **Add AI engineering as a layer on whatever track you pick:** building features that call LLMs and agents, and reviewing, testing, and verifying code you did not write. AI engineering openings at top companies grew 60% in a year vs. 7% for software engineering ([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/the-job-market-in-2026-part-2)).
* Starting readings per track:
    * Web / backend: [MDN Learn web development](https://developer.mozilla.org/en-US/docs/Learn); [The Odin Project](https://www.theodinproject.com/)
    * Mobile: [Flutter docs](https://docs.flutter.dev/), "Get started" and "UI" sections; Android or iOS platform docs
    * Game development: [Game Programming Patterns](https://gameprogrammingpatterns.com/), Robert Nystrom; [LearnOpenGL](https://learnopengl.com/)

***

## **Foundational Level 4: Track/Technology**
Choose specific technologies within your domain (e.g., .NET, Flutter, Node.js). This choice should be based on your domain's fundamentals and personal interest, not just on current popularity.

* **Pick one framework, but hold it loosely.** Learn it well enough to ship real projects, because shipping proves depth. Agents make picking up a second framework cheap, so don't make the first one your identity. None of the senior voices in the sources argue for betting a career on a single framework ([Osmani](https://addyosmani.com/blog/next-two-years/); [Fowler et al.](https://www.martinfowler.com/articles/expert-generalist.html)).
* Learn it from the framework's official docs.

***

## **Entering the Job Market**
* Build a **strong portfolio** to showcase your work. Build in public: with recent grads down to about 1 in 10 engineering hires at larger companies, a junior needs visible proof of depth ([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/the-job-market-in-2026-part-2)).
* Focus on gaining practical experience through **internships and personal projects**.
* Prepare for interviews by practicing and demonstrating your **practical understanding**.
* Remember that **continuous learning** is essential in the tech field.
* Your **passion and a strong foundation** are more critical than chasing trends.
* Read for more guidance: [Tech Interview Handbook](https://www.techinterviewhandbook.org/) (resumes, coding and behavioral interviews); _Cracking the Coding Interview_, Gayle Laakmann McDowell **(paid)**.

***

## **Different Learning Paths**
* **Perfect Path**: Study all four foundational levels for a robust and adaptable career. This is the ideal approach for long-term success.
* **Quick Path**: Focus on the **first foundational level** and then jump to a specific **technology/domain**. _It is crucial to return to the second and third levels after securing a job to build a stronger career foundation._

***

### **Sources**
* How to Start Programming in the Age of AI by Mohamed Moshrif: [Part 2](https://www.youtube.com/watch?v=SH4cG10zpJY) _(the original talk this roadmap is based on; kept for credit, not as study material)_
* 2026 track guidance, newest first:
    * [Octoverse 2026](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/), GitHub, Oct 2026
    * [The risks of AI overreliance in software engineering](https://www.techtarget.com/ai/tip/The-risks-of-AI-overreliance-in-software-engineering), TechTarget, Oct 2026, on the [IEEE TSE study](https://ieeexplore.ieee.org/document/11458664)
    * [State of the job market in 2026, part 2](https://newsletter.pragmaticengineer.com/p/the-job-market-in-2026-part-2), Pragmatic Engineer, Jun 2026 (partly paywalled)
    * [Meta-analysis of 23 studies on AI and programming](https://arxiv.org/pdf/2605.04779) (arXiv 2605.04779), 2026
    * [Agentic Engineering](https://addyosmani.com/blog/agentic-engineering/), Addy Osmani, Feb 2026
    * [The Next Two Years of Software Engineering](https://addyosmani.com/blog/next-two-years/), Addy Osmani, Jan 2026
    * [Expert Generalists](https://www.martinfowler.com/articles/expert-generalist.html), Joshi, Venkatraman & Fowler, Jul 2025

### **Credit**
* Mohamed Moshrif: [LinkedIn Profile](https://www.linkedin.com/in/mmeshref/)
* Original roadmap: [ramadan-x/roadmap](https://github.com/ramadan-x/roadmap)
