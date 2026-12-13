# Lernjournal Tristan Evans

**Name:** Tristan Evans
**Class:** AP23d
**Project period:** 13.11.2026 – 29.01.2027

Team meeting files led by me on that day are in [Dokumentation/meeting_documentations.md](../meeting_documentations.md).

---

## Day 1 – 13.11.2026

| Time          | Duration        | Location   |
|---------------|:---------------:|------------|
| 08:10 – 11:40 | 4 school hours  | School TBZ |

**Task:** [P1 – Projekt Setup und Infrastruktur](https://gitlab.com/ch-tbz-it/Stud/m324/-/blob/main/Projekt/P1_Praxis_Infrastruktur.md)

### My Goal for Today

- [x] Finish everything in P1 together with the team, so that we all start the project from the same base.

### What I Did and Why

At the start of the morning I thought the most important thing was to get the basics standing quickly: if the repository and the board are not ready, nobody in the team can really start working. That is why Tim Kunz and I took over setting up the GitHub repository and the Kanban board together. For the board we chose simple columns (To Do, In Progress, Review, Done), because I wanted everyone to understand it immediately without a long explanation.

My own main part was the Maven configuration and the base structure of the project (the folders `Theorie/`, `Dokumentation/`, `Code/` and the `Readme.md`). I chose to do this part because I already had some experience with it, and I thought it would help the team most if the build works the same way on every computer from the beginning. I did not want to decide this alone, so I explained my suggestion to the others and we chose the tools together, also taking their ideas into account.

### What Surprised Me

Looking back, the morning went differently than I expected. I talked a lot, explained the tools and tried to connect the different ideas in the team. At the end of the morning I even planned and led a team meeting. This surprised me, because I normally don't take the leading role in projects. I think it happened because I felt I understood the technical setup well, and that gave me the confidence to speak up. I want to watch whether this continues, and whether it is good for the team or whether I take too much space.

### What I Learned

- **Thinking about the team, not just myself:** When I set something up, like Maven, I have to think about whether everyone can use it the same way, not only whether it works for me.
- **Basics first:** I learned the hard way that small things like a `.gitignore` have to be done *before* the first commit. Fixing it afterwards is more work than doing it right from the start.
- **Staying in scope:** It is tempting to plan far ahead, but it helps more to focus on what the current task actually asks for.
- **Leading can be learned:** I found out that I can lead a meeting if I prepare it and know the topic well.

### Problems and How I Thought About Them

While setting up the repository I wanted to be fast so the others could start. Because of that, I forgot to create a `.gitignore` before the first commit, and the `.idea/` folder from my IDE ended up in the repository. My first thought was that adding a `.gitignore` afterwards would solve it, but I found out that files which are already committed are not removed that way – they have to be removed from the repository separately. The `.gitignore` is now planned, but the cleanup is still **open**.

Another problem was planning. As a team we started discussing our strategy for the whole project. At that moment it felt productive, but afterwards I noticed that this planning is actually part of the tasks after P1. So we used time on things that were not asked for yet. On the other hand, I think it might still help us later, because we already have a first idea of how to proceed.

### Reflection

> **What went well:** Setting up Maven and the other tools worked, and we managed to bring our ideas together and agree on a common direction as a team. I am also positively surprised that I was able to lead the team meeting.
>
> **What didn't go well:** I worked too fast and forgot the `.gitignore`, so now I have to clean up the repository. We also planned too far ahead instead of focusing only on P1.
>
> **What I will do differently next time:** I will slow down during setup and check the basics before the first commit. Before we start planning, I will first read what the current task really asks for, so we stay within its scope.

### Next Steps

1. Create the `.gitignore` and remove `.idea/` from the repository
2. Link all documents, the time log and the Lernjournal in the `Readme.md`
3. Prepare the reasons for our tool choice for the team discussion FG1 (week 2)

*Sources:* P1 – Projekt Setup und Infrastruktur

---

## Day 2 – 27.11.2026

| Time          | Duration        | Location                 |
|---------------|:---------------:|--------------------------|
| 08:10 – 11:40 | 4 school hours  | School TBZ               |
| 17:30 – 19:30 | 2 hours         | Discord call (from home) |

**Tasks:** T1 – DevOps-Kultur: CALMS und The Three Ways, T2 – DevOps Prozesse

### My Goal for Today

- [x] Finish T1 and T2 as a team (done in the evening, not during the lesson as planned)

### What I Did and Why

At the start of the morning we received a detailed review from the teacher about our work from last time. Our first reaction as a team was that we wanted to fix everything right away. I think the reason was that we wanted to make a good impression and did not want to leave known mistakes in our work. It felt like the responsible thing to do. So we spent a large part of the morning improving our previous work instead of starting with T1 and T2.

Only near the end of the lesson did I realise that we would not finish the actual tasks in time. That was frustrating, because the work we did was useful, but it was not what was asked for today. Luckily, the teacher gave us extra time until 20:00. After school we met in a Discord call, worked through T1 and T2 together and discussed our answers. Working together in the call helped, because we could compare how each of us understood the theory and agree on one version.

### What I Understood from the Theory

In T1 we worked with two DevOps models. At first they looked like two lists of buzzwords to me, but while working on the case study (TechNova Solutions) I started to see how they fit together:

- **CALMS** describes *what* an organisation needs: a culture of cooperation, automation, lean processes (removing waste), measuring with real numbers, and sharing knowledge. What stuck with me most is that culture is the foundation. A company can have a CI/CD pipeline, but without the right culture it only automates its mistakes.
- **The Three Ways** describe *how* work should flow: first understand the whole system and make work flow from Dev to Ops in small steps; then get feedback back quickly; and finally keep learning and experimenting without fear of mistakes.

For me the most important connection between both models is how they deal with **mistakes**: blaming people (like at TechNova before the transformation) blocks everything, while sharing mistakes openly lets the whole team learn.

In T2 we looked at the difference between the classic **SDLC** and the **DevOps Lifecycle**, and at the idea of an **MVP**. My main takeaway was that the SDLC is more like a line that ends with delivery, while the DevOps Lifecycle is a loop where operation and feedback lead straight back into planning. The MVP fits into this loop well: you build the smallest version that is useful, so you can learn from real feedback as early as possible.

### What I Learned About Myself and the Team

- **Feedback is valuable, but timing matters:** Improving our work after the review was not wrong, but we should have planned *when* to do it instead of letting it take over the lesson.
- **I repeated the same mistake as on Day 1:** On Day 1 I wrote that I want to stay within the scope of the current task. Today we left the scope again, just in the other direction: last time we worked too far ahead, this time we stayed too long on the past. I find this interesting, because it shows that knowing a lesson is not the same as applying it.
- **The theory matched our own situation:** While reading about the Second Way (feedback loops), I noticed that the teacher's review was exactly such a feedback loop for us. The important part is not only getting feedback, but fitting it into the work so it doesn't block the next steps.

### Problems and How I Thought About Them

| Problem | Why it happened | What we did | Status |
|---------|-----------------|-------------|--------|
| T1 and T2 were not finished during the lesson | We spent too much time improving the previous work after the teacher's review | Met in a Discord call after school and finished before the 20:00 deadline | Solved |

### Reflection

> **What went well:** The teacher's review really improved our previous work. In the evening the team was motivated, we finished both tasks together and the discussion helped me understand the theory better than reading alone.
>
> **What didn't go well:** We lost track of time fixing from the review of the teacher and did not prioritise. We only noticed at the end of the lesson that the actual tasks were still open, and we needed extra time.
>
> **What I will do differently next time:** At the start of each lesson I want us to look at the tasks for the day first and decide together how much time we give to fixing older work. Feedback can then go on the Kanban board as its own tasks, so it doesn't take over the whole lesson.

*Sources:* T1 – DevOps-Kultur: [CALMS](https://ch-tbz-it.gitlab.io/Stud/m324/Kultur/CALMS/) und [The Three Ways](https://ch-tbz-it.gitlab.io/Stud/m324/Kultur/TheThreeWays/), T2 – DevOps Prozesse

---

## Day 3 – 04.12.2026

| Time          | Duration        | Location   |
|---------------|:---------------:|------------|
| 08:10 – 11:40 | 4 school hours  | School TBZ |

**Task:** [T3 – Continuous Integration](https://ch-tbz-it.gitlab.io/Stud/m324/Projekt/T3_Theorie_Continuous_Integration/) (my part: topics 1, 3, 5, 7 and 9)

### My Goal for Today

- [x] Understand my five T3 topics well enough to explain them in the FG without notes, not just write them down.

### What I Did and Why

T3 has nine topics, so we split them in the team. I took topics 1, 3, 5, 7 and 9 (CI, Continuous Testing, linking commits to user stories, Semantic Versioning and artifact repositories). I picked these because they felt connected to me, and because they are closest to what we will actually build later in P3 and P3b.

This time I used AI (Claude Code) differently than I expected. We set it up with the TBZ AI guidelines as a tutor, so it did not give me answers. Instead it gave me real sources, told me what to look for in them, and asked me questions back. Honestly, at first this felt slower than just getting a text. But I noticed quickly that I understood things much better, because I had to think the answer through myself before it confirmed or corrected me.

### What Surprised Me

The moment I remember most was a question about Semantic Versioning. I asked why renaming a JSON field (`skilllevel` to `skillLevel`) should be a MAJOR update, because in the code it is such a tiny change. The AI did not answer directly. It asked me what would happen in our ticket service if the employee service renamed the field. When I thought about it, I realised the ticket service would not find the field anymore and the check would break. That was the "click": SemVer is not about how big the change is in the code, it is about what the change means for whoever uses your API.

What surprised me even more was the next step. The ticket service would not crash, it would just silently get an empty value. That is actually worse, because nobody notices. Suddenly topic 3 (testing) made much more sense to me, because this is exactly the kind of error that only a test between the services would catch.

I was also surprised how many of the topics were already in our own project without me knowing it. Our `pom.xml`, which I set up on Day 1, has the version `1.0-SNAPSHOT`. I had never asked myself what "SNAPSHOT" means. And our branch names already start with the issue number (for example `53-theorieaufgabe-t3`), which is exactly what topic 5 is about. It was a strange but good feeling to see that the theory describes things we were already doing.

### What I Learned

- **The topics are connected, not separate:** SNAPSHOT versions link Semantic Versioning (topic 7) with the artifact repository (topic 9): released versions never change, SNAPSHOTs do. Once I saw that, the topics stopped feeling like a list and started to feel like one system.
- **Same code does not mean the same result:** At first I did not understand why rebuilding for production is risky if the source code is the same. Then I realised that the environment and dependencies can be different, so the new build is not the one that was tested. That is why "build once, deploy many" makes sense to me now.
- **Being asked questions teaches more than getting answers:** I learned more from the AI because it made me think first. I want to keep using it like this.

### Problems and How I Thought About Them

My biggest difficulty was not the content but my own impatience. Several times I just wanted the answer, especially when I was stuck. I had to accept that the slow way was the reason I actually understood it in the end.

Another thing I noticed: while reading, I kept finding interesting side topics (reproducible builds, mutation testing, Jackson settings in Spring Boot). After Day 1 and Day 2 I know that I tend to go off scope, so this time I tried to notice when I was drifting and come back to my five topics.

### Reflection

> **What went well:** I really understood my topics instead of just collecting information, and I can now explain them with examples from our own project. Using AI as a tutor worked much better than I expected.
>
> **What didn't go well:** I was sometimes impatient and wanted quick answers. I also realised that I had used things in our project (like `1.0-SNAPSHOT`) without understanding them.
>
> **What I will do differently next time:** When I set something up, I want to understand what each part means instead of just taking the default. And I want to keep asking myself "what does this mean for our project?" while reading theory, because that is when things really make sense to me.

*Sources:* [T3 – Continuous Integration](https://ch-tbz-it.gitlab.io/Stud/m324/Projekt/T3_Theorie_Continuous_Integration/), [Semantic Versioning 2.0.0](https://semver.org/lang/de/), [Maven – Getting Started](https://maven.apache.org/guides/getting-started/index.html)

---

## Day 4 – 11.12.2026

| Time          | Duration        | Location   |
|---------------|:---------------:|------------|
| 08:10 – 11:40 | 4 school hours  | School TBZ |

**Tasks:** Analysing [P2 – Applikation 1.0](https://ch-tbz-it.gitlab.io/Stud/m324/Projekt/P2_Praxis_App_v1/), [P3 – Continuous Integration](https://ch-tbz-it.gitlab.io/Stud/m324/Projekt/P3_Praxis_CI/) and [P3b – Artefakt-Repository](https://ch-tbz-it.gitlab.io/Stud/m324/Projekt/P3b_Praxis_ArtifactRepository/), reviewing Matthew's changes, team meeting

### My Goal for Today

- [x] Understand what P2, P3 and P3b really ask for before we start building, and discuss it with the team, so we don't go off scope again.

### What I Did and Why

Today was the switch from theory to practice. Instead of starting to code right away, I decided to first read and analyse the practical tasks carefully. The reason is simple: on Day 1 and Day 2 our biggest problem was not the work itself, but that we worked on the wrong things at the wrong time. I didn't want this to happen a third time, especially now that the tasks get bigger.

I tried to read P2, P3 and P3b not as separate tasks, but as one chain: P2 is the application, P3 is the pipeline that builds and tests it, and P3b publishes what P3 builds as a versioned artifact.

Besides that, I reviewed the changes from Matthew. He had initialised both microservices, defined the environment and documented which technologies we use and why. Reviewing his work helped me a lot, because I now know how our project is actually set up, not only how the tasks describe it.

At the end of the morning we had a team meeting where everyone shared their status. I liked that we finally did this in a structured way. Everyone said what they had done, and we agreed on clear goals for next week: finish T3, define the data models and API contracts, decide who programs what, and start programming.

### What Surprised Me

The biggest surprise was how much the theory from T3 suddenly helped me. When I read P3 and P3b, almost every point was something I had already learned about: continuous testing, which branch triggers the pipeline, and publishing one tested artifact instead of rebuilding it ("build once, deploy many"). On Day 3 I wrote that the topics feel like one system. Today I saw that the practical tasks are built exactly on that system. That gave me a lot more confidence than I expected.

I was also surprised by one sentence in P2: that the software architecture is decisive for unit tests. At first I thought tests are just something you write after the code. But our ticket service calls the employee service (User Story 3). If the test depends on the real employee service, it cannot run on everyone's computer. So we have to think about isolation *before* we write the code, not after. This also connects to what I learned on Day 3 about the silent empty value: the dependency between the services is exactly where things can break.

In the meeting I noticed how many small things a pipeline depends on that I had never thought about. Tim K had to verify GitHub Education so we can use GitHub Actions at all, and he set up rules that protect the main branch. Before today I saw CI only as "a pipeline that runs tests". Now I see that a lot of setup and team decisions have to be there first.

### What I Learned

- **Reading the task carefully is real work:** Analysing the tasks took time, but now I know what is expected and in which order. I think this will save us much more time later.
- **Tests and architecture belong together:** Code that is not built to be tested in isolation is hard to test afterwards. That is why defining the API contracts between the services first makes sense to me.
- **P3 is not "one pipeline":** We have to build and compare two variants with the same criteria (correctness, stability, traceability, runtime). I first thought the goal was just to get a pipeline running. Now I understand that the goal is to be able to explain *why* we chose our final version.
- **A status meeting helps more than I thought:** When everyone says what they did, I see the whole project, not only my part. This is a small example of the "Sharing" and "make work visible" ideas from T1.

### Problems and How I Thought About Them

My main difficulty was that P2 and P3 are meant to happen at the same time. If someone builds the pipeline while the code is still changing, the pipeline might fail for reasons that are not the pipeline's fault. I was relieved that the team agreed to decide the task split for programming next week, instead of everyone just starting.

I also noticed that I am still not completely sure which branches should trigger the pipeline. This depends on our branching strategy and on the protection rules for the main branch. I want to talk to Tim K about it, since he set up the rules, so I don't just guess.

Looking back at Day 2, I can see a difference in how we work as a team. Back then, everyone worked on the same task without splitting it, and we only noticed it too late. Today everyone had a clear part and we planned the next week together. I think we really learned from that day.

### Reflection

> **What went well:** For the first time, I took the time to understand the tasks before starting. The theory from T3 made the practical tasks much easier to understand, and the team meeting gave us clear goals for next week.
>
> **What didn't go well:** Reading and analysing felt slow, and at the end of the day I had no "visible" result like code. I had to remind myself that understanding is also progress.
>
> **What I will do differently next time:** When we start programming, I want to make sure our plan (data models, API contracts, who does what) is on the Kanban board first. That way the analysis from today turns into real work without anyone being blocked.

### Next Steps

1. Help define the data models and API contracts between the microservices
2. Agree on the task split for programming and put it on the Kanban board
3. Talk to Tim K about which branches should trigger the pipeline
4. Plan how to isolate the tests for the call from the ticket service to the employee service

*Sources:* [P2 – Applikation 1.0](https://ch-tbz-it.gitlab.io/Stud/m324/Projekt/P2_Praxis_App_v1/), [P3 – Continuous Integration](https://ch-tbz-it.gitlab.io/Stud/m324/Projekt/P3_Praxis_CI/), [P3b – Artefakt-Repository](https://ch-tbz-it.gitlab.io/Stud/m324/Projekt/P3b_Praxis_ArtifactRepository/)