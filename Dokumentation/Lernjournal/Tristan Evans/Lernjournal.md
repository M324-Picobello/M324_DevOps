# Lernjournal Tristan Evans

**Name:** Tristan Evans
**Class:** AP23d
**Project period:** 13.11.2026 – 29.01.2027

Team meeting files led by me on that day are in [Dokumentation/meeting_documentations.md](../meeting_documentations.md).

---

## Day 1 – 2026-11-16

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

## Day 2 – 2026-11-23

| Time          | Duration        | Location            |
|---------------|:---------------:|---------------------|
| 08:10 – 11:40 | 4 school hours  | School TBZ          |
| 17:30 - 19:30 | 2 Hours | Discord call (from home) |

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