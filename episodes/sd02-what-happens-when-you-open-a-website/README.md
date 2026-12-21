<p align="center">
<img src="https://img.shields.io/badge/SD02-What_happens_when_you_open_a_website%3F-FFD23F?style=for-the-badge&labelColor=0A2A6B" alt="SD02"/>
<img src="https://img.shields.io/badge/level-🟢_beginner-7FB2FF?style=for-the-badge&labelColor=0A2A6B" alt="beginner"/>
<img src="https://img.shields.io/badge/phase-1_Foundations-2F6FE4?style=for-the-badge&labelColor=0A2A6B" alt="phase 1"/>
</p>

# SD02 · What happens when you open a website?

▶️ **Watch:** [What Happens When You Type a URL? (YouTube)](https://youtu.be/ndYNPVfaizQ)

> **In one line:** opening a website feels like one step, but it is a short chain of round trips: find the address (DNS), connect (TCP), make the line private (TLS), ask (HTTP), and build the page from many small answers. Every trip takes time, so fast websites are the ones that make fewer, shorter trips.

---

## 🍵 The everyday picture: visiting a friend

You know your friend's **name**, but not their **address**. So you:

1. **Find the address** (DNS)
2. **Travel there and knock** (TCP connection)
3. **Make sure it's really them, and talk privately** (TLS)
4. **Ask for what you want and get an answer** (HTTP)

Opening a website is exactly this, one step at a time.

<p align="center"><img src="diagrams/01-visiting-a-friend.png" width="80%" alt="Visiting a friend: the four steps"/></p>

---

## 1️⃣ Find the address: DNS

Computers don't use names like `youtube.com`; they use **numbers** (IP addresses), the way your phone turns "Amma" into a ten-digit number before it dials.

- **Then:** in the early internet, one shared file (`HOSTS.TXT`) listed every name and its number, and every computer copied it. Fine for a small network; it couldn't keep up as the internet grew.
- **1983:** Paul Mockapetris proposed the **Domain Name System (DNS)**, the phone book of the internet, spread across many servers.

### The chain of questions

```mermaid
sequenceDiagram
    participant You as Your computer
    participant R as DNS resolver<br/>(the librarian)
    participant Root as Root server
    participant TLD as .com servers
    participant NS as YouTube's name servers
    You->>R: Where is youtube.com?
    R->>Root: Where is youtube.com?
    Root-->>R: I don't know. Ask the .com servers
    R->>TLD: Where is youtube.com?
    TLD-->>R: Ask YouTube's name servers
    R->>NS: Where is youtube.com?
    NS-->>R: 203.0.113.25
    R-->>You: 203.0.113.25 ✓
```

<p align="center"><img src="diagrams/04-dns-chain-of-questions.png" width="80%" alt="DNS chain of questions"/></p>

> `203.0.113.25` is a documentation example address (RFC 5737), not YouTube's real IP.

- Your **browser, phone and Wi-Fi router** each keep recent answers, so the question often never leaves your home.
- **Interesting fact:** there are **13 named root servers, A to M**, but each one is copied to many places, so there are thousands of root server copies around the world.

<p align="center"><img src="diagrams/05-root-servers.png" width="70%" alt="13 root servers"/></p>

### 🤔 Pause and guess

If every visit needed this whole chain of questions, why isn't the internet painfully slow?

<details><summary><b>Answer</b></summary>

**Caching.** Once the resolver finds the answer, it remembers it for a while. The next person who asks for `youtube.com` gets the answer instantly, with no chain of questions. Each answer also has an **expiry time (TTL)**, so old addresses don't stay forever: when it expires, the resolver asks again and gets the fresh address.

</details>

<p align="center"><img src="diagrams/06-caching.png" width="49%" alt="Caching"/> <img src="diagrams/07-answers-expire.png" width="49%" alt="Answers expire"/></p>

---

## 2️⃣ Connect: TCP, a quick handshake

Before any data moves, the two sides check the line works:

```mermaid
sequenceDiagram
    participant C as Your computer
    participant S as The server
    C->>S: Hello, can you hear me? (SYN)
    S-->>C: Yes. Can you hear me? (SYN-ACK)
    C->>S: Yes! (ACK)
    Note over C,S: Both sides know the line works.<br/>Every piece arrives, in the right order.
```

<p align="center"><img src="diagrams/08-tcp-handshake.png" width="70%" alt="TCP handshake"/></p>

## 3️⃣ Make it private: TLS

The **s** in `https` and the padlock. The server shows an ID card called a **certificate**, so your browser knows it's really YouTube. Then both sides agree on a secret code, so nobody in between can read what you send.

<p align="center"><img src="diagrams/09-tls-private-line.png" width="70%" alt="TLS"/></p>

## 4️⃣ Ask: HTTP

Finally the browser asks: `GET /`, "please give me the home page". The server replies with a **status code** and the page.

| Code | Meaning |
|:--:|:--|
| **200** | OK, here it is |
| **404** | Not found |
| **500** | Something broke on the server |

## 5️⃣ Build the page

The first reply is only the **skeleton** (HTML). It points to images, styles and scripts, so the browser makes more requests, often dozens, and builds what you see. Many of those pieces come from a **server near you** (a **CDN**), so the trip is short. CDNs get their own episode.

<p align="center"><img src="diagrams/11-browser-builds-the-page.png" width="49%" alt="Browser builds the page"/> <img src="diagrams/12-cdn.png" width="49%" alt="CDN"/></p>

---

## ⚖️ Why this matters for system design

Every step is a **trip over the internet**, and trips take time. Even light in a cable needs time to cross an ocean. So big websites:

| Fix | Effect |
|:--|:--|
| Remember DNS answers (**caching**) | Skip trips |
| Keep connections open | No new handshake each time |
| Put copies close to users (**CDN**) | Shorter trips |

**Fewer trips, shorter trips. Faster websites.**

## ⚠️ Common mix-up: the padlock

Many people think the padlock means a website is **safe and honest**. It doesn't. It only means your **connection** to that website is **private**. A fake shopping site can have a padlock too.

| | |
|:--|:--|
| Private line? | ✅ Yes |
| Trustworthy site? | ❌ Not guaranteed |

---

## 🎤 Interview angle

**"What happens when you type a website address and press Enter?"** is one of the most famous interview questions.

| Level | What a good answer covers |
|:--|:--|
| 🟢 **Junior** | Walk through the steps clearly: DNS → connect (TCP) → secure (TLS) → request → response → build the page |
| 🔴 **Senior** | Go further: *Where can it be slow? What gets cached, and for how long? What if DNS itself goes down?* |

<p align="center"><img src="diagrams/15-interview-answers.png" width="70%" alt="Junior vs senior answers"/></p>

## 🧠 Key terms

| Term | In plain words |
|:--|:--|
| **IP address** | The number computers use to find each other |
| **DNS** | The internet's phone book: turns names into IP addresses |
| **DNS resolver** | The "librarian", usually run by your internet provider, that asks the chain of questions for you |
| **Root server** | The first stop in the chain; points to the right top-level servers (like `.com`) |
| **TTL** | How long a remembered DNS answer stays valid |
| **TCP** | Opens a connection with a handshake; every piece arrives, in order |
| **TLS** | Makes the line private; the server proves who it is with a certificate |
| **HTTP** | The request ("give me the page") and response (status code + content) |
| **CDN** | Servers near users that keep copies of a site's pieces |

## 🔁 Recap

- **DNS** turns a name into a number, step by step, and remembers answers.
- **TCP** connects with a handshake.
- **TLS** makes the line private.
- **HTTP** asks for the page and gets a status code back.
- The **browser** fetches all the pieces and builds what you see.

<p align="center"><img src="diagrams/16-recap.png" width="80%" alt="Recap"/></p>

💬 **Question for the comments:** before this video, how many steps did you think happened when you open a website? One? Two?

## 📚 Sources (facts as of December 2026)

- RFC 882 / 883 (1983), P. Mockapetris: the original Domain Name System proposals; RFC 1034 / 1035 (1987): DNS concepts and specification.
- root-servers.org: the 13 root server identities (A–M) and their worldwide instances.
- RFC 9293: Transmission Control Protocol (TCP), including the three-way handshake.
- RFC 8446: TLS 1.3.
- RFC 9110: HTTP semantics and status codes.
- RFC 5737: IPv4 address blocks reserved for documentation (203.0.113.0/24).

---

<p align="center">
⬅️ <a href="../sd01-what-is-system-design/">SD01 · What is system design?</a> &nbsp;·&nbsp; <a href="../README.md">All episodes</a> &nbsp;·&nbsp; <a href="../sd03-clients-servers-apis/">SD03 · Clients, servers, APIs & stateless design</a> ➡️
</p>

<p align="center"><sub>© 2026 Chetech · CC BY-NC 4.0 · Scenes in the video marked as illustrations were made with AI image tools.</sub></p>
