
<p align="center">
<img src="https://img.shields.io/badge/SD01-What_is_system_design%3F-FFD23F?style=for-the-badge&labelColor=0A2A6B" alt="SD01"/>
<img src="https://img.shields.io/badge/level-🟢_beginner-7FB2FF?style=for-the-badge&labelColor=0A2A6B" alt="beginner"/>
<img src="https://img.shields.io/badge/phase-1_Foundations-2F6FE4?style=for-the-badge&labelColor=0A2A6B" alt="phase 1"/>
</p>

# SD01 · What is system design? Why do apps break when they get popular?

▶️ **Watch:** [What Is System Design? Why Apps Break When They Get Popular (YouTube)](https://youtu.be/pzlocMfa_t8)

> **In one line:** system design is planning how the parts of an app fit together, so it keeps working well as more and more people use it. Apps usually don't break because the code is wrong, but because the system around the code wasn't built for the crowd.

---

## 🚆 The hook: Tatkal at 10 a.m.

At **10:00 a.m.**, Tatkal booking opens for AC classes on IRCTC, and people all over India press the same button in the same minute. The app slows down, pages keep loading, some people get a ticket and many don't. Open the same app at 3 p.m. and it works fine.

**Same app. Same code.** What changed is **how many people use it at the same time**.

---

## 🍵 The everyday picture: a tea stall

One small stall near a bus stop. **One person** makes the tea, takes the money and washes the glasses. Twenty customers a morning? No problem.

<p align="center"><img src="diagrams/01-tea-stall.png" width="80%" alt="One small tea stall"/></p>

Then someone posts a video and **200 people** queue at 8 a.m. The tea is just as good, but the queue is long, people get angry and many walk away.

<p align="center"><img src="diagrams/02-the-stall-gets-famous.png" width="49%" alt="The stall gets famous"/> <img src="diagrams/03-not-the-recipe.png" width="49%" alt="Not the recipe, the set-up"/></p>

Nothing is wrong with the **recipe** (the code). The **set-up** (the system) wasn't made for this crowd.

### 🤔 Pause and guess

If you owned this stall, what would you fix first?

<details><summary><b>Five ideas, and what each one is called in system design</b></summary>

| At the stall | In apps |
|:--|:--|
| 🫖 Buy a bigger kettle | A **bigger server** (scaling up) |
| 👥 Hire two more people, side by side | **More servers** (scaling out) |
| 🔀 Split the jobs: one takes money, one makes tea | **Separate services** for separate jobs |
| 🧴 Keep flasks of tea ready before the rush | A **cache** |
| 🏪 Open a second stall in the next street | A **second location** |

Each of these gets its own episode in the series.

</details>

<p align="center"><img src="diagrams/04-five-fixes.png" width="80%" alt="Five things you could do"/></p>

### From one stall to 500 shops

When the stall becomes a chain of 500 shops, new questions show up, and they are the big problems of system design too:

| At the chain | In system design |
|:--|:--|
| Does every shop's chai taste the same? | **Same answer everywhere** (consistency) |
| One shop's gas runs out. Do customers still get tea? | **Stay open when something breaks** (availability) |
| How much milk does every shop need tomorrow? | **Keep track of everything** (monitoring, planning) |

<p align="center"><img src="diagrams/05-three-new-questions.png" width="80%" alt="Three new questions"/></p>

---

## 📐 So, what is system design?

> **System design is planning how the parts of an app fit together, so it keeps working well as more and more people use it.**

<p align="center"><img src="diagrams/06-definition.png" width="80%" alt="Definition of system design"/></p>

**Writing code** is cooking one dish well. **System design** is running the whole restaurant: the kitchen, the counter, the stores, the staff, and what happens on the busiest night of the year.

<p align="center"><img src="diagrams/07-dish-vs-restaurant.png" width="70%" alt="One dish, or the whole restaurant"/></p>

---

## 📋 Every design starts with two lists

| 1️⃣ What should the app do? | 2️⃣ How well should it do it? |
|:--|:--|
| **Functional requirements** | **Non-functional requirements** |
| Search for restaurants | How fast? |
| Place an order | How many users at once? |
| Pay | Can it ever go down? |
| Track the delivery partner | How safe is the data? How much will it cost to run? |

<p align="center"><img src="diagrams/08-two-lists.png" width="80%" alt="Two lists"/></p>

Beginners mostly think about the first list. **Experienced engineers spend most of their time on the second**, because two apps with exactly the same features can behave completely differently: one handles a festival sale smoothly, the other crashes in five minutes.

<p align="center"><img src="diagrams/09-same-features-different-result.png" width="70%" alt="Same features, different result"/></p>

### Put a number on it

| Not this | But this |
|:--|:--|
| "The app should be fast" | "The home page should load in **under 1 second**" |
| "It should always work" | "It should be up **99.9%** of the time" |

99.9% sounds like *almost always*. But a year has about **8,760 hours**, so being down just 0.1% of the time is still **almost 9 hours a year** (8,760 × 0.001 ≈ 8.8 hours).

<p align="center"><img src="diagrams/10-put-a-number-on-it.png" width="49%" alt="Put a number on it"/> <img src="diagrams/11-nine-hours-a-year.png" width="49%" alt="Almost nine hours a year"/></p>

Numbers like these decide the whole design. We'll do this maths properly in **SD05 · Back-of-the-envelope estimation** and **SD07 · Availability and "the nines"**.

---

## ⚖️ The most important idea: there is no perfect design

Every choice **gives you something** and **costs you something**.

| Choice | Gives you | Costs you |
|:--|:--|:--|
| 🧴 Ready-made flasks (cache) | Chai is fast | Kept too long, the tea goes cold. In apps: showing someone **old information** |
| 👥 Ten helpers (more servers) | Handles the morning rush | At 3 p.m. you're paying them to stand around |

<p align="center"><img src="diagrams/12-no-perfect-design.png" width="80%" alt="There is no perfect design"/></p>

So when engineers say **"it depends"**, they don't mean "I don't know". They mean: *it depends on the numbers.* How many users, how fast, and how much can we spend?

## ⚠️ Common mix-up: boxes with famous names

Many people think system design means drawing boxes with famous tool names on them: a bit of Kafka here, some Redis there. **It isn't.** The tools come last:

```mermaid
flowchart LR
    A["1 · Understand<br/>the problem"] --> B["2 · The numbers"]
    B --> C["3 · The trade-offs"]
    C --> D["4 · Pick the tools"]
    style D fill:#FFD23F,stroke:#0A2A6B,color:#0A2A6B
```

<p align="center"><img src="diagrams/13-tools-come-last.png" width="70%" alt="The tools come last"/></p>

> A box with a famous name and no reason behind it is just a box.

---

## 🎤 Interview angle

Big tech companies ask system design questions because they show **how you think**. You get an open question, like *"design WhatsApp"* or *"design a ticket booking system"*, and about **45 to 60 minutes**. There is no single right answer.

The interviewer watches: Do you ask good questions? Do you think about scale? Can you explain your trade-offs?

| Level | What's expected |
|:--|:--|
| 🟢 **Junior** | Know the building blocks; that's a great start |
| 🔴 **Senior** | Lead the discussion and plan for things going wrong |

<p align="center"><img src="diagrams/14-interviews.png" width="70%" alt="Why companies ask system design"/></p>

## 🗺️ Where the series goes

1. **The basics:** what happens when you open a website, speed, scale and staying online
2. **Building blocks:** load balancers, caches, databases and queues
3. **Harder ideas:** many machines working together
4. **Real systems:** a chat app, a video platform and, yes, a Tatkal booking system

Along the way we grow **one imaginary food-delivery app** from 1 user to 100 million.

<p align="center"><img src="diagrams/15-course-roadmap.png" width="80%" alt="Where we're going"/></p>

## 🧠 Key terms

| Term | In plain words |
|:--|:--|
| **System design** | Planning how the parts of an app fit together so it keeps working as it grows |
| **Functional requirements** | What the app should do (search, order, pay, track) |
| **Non-functional requirements** | How well it should do it (speed, users at once, uptime, safety, cost) |
| **Scaling up** | A bigger machine (a bigger kettle) |
| **Scaling out** | More machines side by side (more people at the stall) |
| **Cache** | Ready-made answers kept close by (flasks of tea) |
| **Availability** | How much of the time the app is up, e.g. 99.9% |
| **Trade-off** | Every choice gives you something and costs you something |

## 🔁 Recap

- **System design** is planning how the parts of an app fit together, so it keeps working as it grows.
- Apps usually don't break because the **code** is wrong, but because the **system** wasn't built for the crowd.
- Start with **two lists**: what the app does, and how well it must do it, **with numbers**.
- Every choice is a **trade-off**. It depends on the numbers.

<p align="center"><img src="diagrams/16-recap.png" width="80%" alt="Recap"/></p>

💬 **Question for the comments:** which app slowed down or crashed on you at the worst possible moment? A ticket booking, a sale, a cricket match?

## 📚 Sources (facts as of December 2026)

- Indian Railways / IRCTC Tatkal scheme: Tatkal booking opens one day before the journey, at 10:00 for AC classes and 11:00 for non-AC classes.
- Availability arithmetic: 365 × 24 = 8,760 hours in a (non-leap) year; 0.1% of 8,760 ≈ 8.76 hours.

---

<p align="center">
<a href="../README.md">All episodes</a> &nbsp;·&nbsp; <a href="../sd02-what-happens-when-you-open-a-website/">SD02 · What happens when you open a website?</a> ➡️
</p>

<p align="center"><sub>© 2026 Chetech · CC BY-NC 4.0</sub></p>
