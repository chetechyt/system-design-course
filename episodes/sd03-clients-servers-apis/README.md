<p align="center">
<img src="https://img.shields.io/badge/SD03-Clients,_servers,_APIs_%26_stateless_design-FFD23F?style=for-the-badge&labelColor=0A2A6B" alt="SD03"/>
<img src="https://img.shields.io/badge/level-🟢_beginner-7FB2FF?style=for-the-badge&labelColor=0A2A6B" alt="beginner"/>
<img src="https://img.shields.io/badge/phase-1_Foundations-2F6FE4?style=for-the-badge&labelColor=0A2A6B" alt="phase 1"/>
</p>

# SD03 · Clients, servers, APIs & stateless design

▶️ **Watch:** [What is an API? Client-Server & Stateful vs Stateless Explained (YouTube)](https://youtu.be/YpFRT71Gw7g)

> **In one line:** a client asks, a server answers, and the API is the fixed menu of what you can ask for and how. Good servers **forget you on purpose** (stateless): your cart lives in a shared store, your app sends a small ticket with every request, and so any server can answer you, even when one crashes.

---

## 🛒 The puzzle: the cart that went empty

Sunday night, 9 o'clock. Biryani, raita and a cold drink in the cart. You tap **Checkout**… and your cart is **empty**. You didn't touch anything.

What happened: behind the app there isn't one computer, there are many. Your cart sat in the **memory of one of them**, and your Checkout tap landed on **a different one**, a computer that had never met you. By the end of these notes you'll know how big apps make sure this never happens.

---

## 🍽️ The everyday picture: a restaurant

You sit at a table. You don't walk into the kitchen and start cooking. You look at the **menu** and tell the **waiter** what you want. The waiter takes your order to the **kitchen** and brings back your food. You don't need to know how the kitchen works.

<p align="center"><img src="diagrams/01-menu-and-waiter.png" width="80%" alt="The menu and the waiter"/></p>

| Restaurant | Computing |
|:--|:--|
| You, at the table | **Client** (your phone app, your browser, even another computer) |
| The kitchen | **Server** (waits for requests, does the work, sends back an answer) |
| The menu + the waiter | **API** |

One server can answer **many clients at once**.

<p align="center"><img src="diagrams/02-client-and-server.png" width="80%" alt="Client and server"/></p>

---

## 📜 What is an API?

**API = Application Programming Interface.** A fixed list of things you're allowed to ask for, and exactly how to ask. The app can't reach into the kitchen; it can only order from the menu.

<p align="center"><img src="diagrams/03-what-is-an-api.png" width="80%" alt="What is an API"/></p>

### Ordering the biryani, step by step

```mermaid
sequenceDiagram
    participant App as Food app (client)
    participant S as Server
    App->>S: GET /restaurants?near=me
    S-->>App: 200 OK, list of restaurants
    App->>S: GET /menu
    S-->>App: 200 OK, the menu
    App->>S: POST /orders {1 biryani, 1 raita, address}
    S-->>App: 201 Created, your order is in
```

| Method | Means | Example |
|:--|:--|:--|
| **GET** | "Give me something" | the restaurants near me, this menu |
| **POST** | "Here's something new, please save it" | my order |

The answer usually comes back as **JSON**, a simple text format both sides understand:

```json
{ "order": 1042, "status": "cooking" }
```

<p align="center"><img src="diagrams/04-get-and-post.png" width="49%" alt="GET and POST"/> <img src="diagrams/05-json.png" width="49%" alt="JSON"/></p>

### Servers talk to servers too

When you pay, the food app doesn't move the money itself: it calls a **payment company's API**. To show the rider on a map, it calls a **maps API**. One tap on your phone can set off many API calls behind the scenes.

<p align="center"><img src="diagrams/06-servers-call-servers.png" width="70%" alt="Servers call other servers"/></p>

---

## 🧠 Stateful vs stateless

### Back to the empty cart: a stateful server

The first server kept your cart **in its own memory**. That's a **stateful** server: it remembers you between requests. Helpful, until the app grows:

- One server isn't enough, so we add more. Your next request can land on a **different server** that has never seen your cart.
- If a server **restarts or crashes**, everything it remembered is gone.

<p align="center"><img src="diagrams/07-stateful-server.png" width="70%" alt="A stateful server"/></p>

### 🤔 Pause and guess

How do you build servers that **never lose your cart**, even when one of them crashes?

<details><summary><b>Answer</b></summary>

**You make them forget, on purpose.** A **stateless** server keeps nothing about you between requests. Every request carries what's needed to answer it.

So where does the cart go? Somewhere **all** the servers can reach: a **shared store**, like a database. Your app sends a **small ticket** with every request, so **any server** can find your cart.

</details>

<p align="center"><img src="diagrams/08-stateless-server.png" width="49%" alt="A stateless server"/> <img src="diagrams/09-any-server-any-request.png" width="49%" alt="Any server, any request"/></p>

```mermaid
flowchart LR
    App["📱 Your app<br/>ticket #A81F"] --> LB{{"any server"}}
    LB --> A["Server A<br/>nothing about you"]
    LB --> B["Server B<br/>nothing about you"]
    LB --> C["Server C<br/>nothing about you"]
    A --> Store[("Shared store<br/>your cart: 3 items")]
    B --> Store
    C --> Store
```

Now any server can pick up any request. One crashes? Another one answers. Busy night? Just add more servers. **Stateless servers are easy to copy, and copying servers is how apps grow.**

---

## 🕰️ A bit of history

- **HTTP is stateless.** The language of the web treats each request on its own.
- **1994: the cookie.** Online shops wanted shopping carts, but the web forgot you after every click. **Lou Montulli**, an engineer at **Netscape**, came up with the **cookie**: a small note the website asks your browser to keep and send back every time. Usually the cookie doesn't hold your cart; it holds the ticket, a **session ID**, and the server uses it to look up your cart.
- **2000: REST.** Computer scientist **Roy Fielding** described REST, the style most web APIs follow today. Being **stateless** is one of its core rules.

<p align="center"><img src="diagrams/10-http-is-stateless.png" width="32%" alt="HTTP is stateless"/> <img src="diagrams/11-the-cookie.png" width="32%" alt="The cookie"/> <img src="diagrams/12-rest.png" width="32%" alt="REST"/></p>

## 🎟️ Sessions and tokens

A **session** is simply your visit: who you are and what you're doing, from login to logout. Two common ways to carry it:

| | Session ID | Token |
|:--|:--|:--|
| What the app sends | A ticket number | A **signed pass** (like a concert wristband) |
| What the server does | Looks up your session in the **shared store** on every request | Checks the **signature** and knows who you are, no lookup needed |

<p align="center"><img src="diagrams/13-sessions.png" width="49%" alt="Sessions"/> <img src="diagrams/14-tokens.png" width="49%" alt="Tokens"/></p>

## ⚖️ Nothing is free

| Cost | Why |
|:--|:--|
| Every request carries a little more | the ticket or token travels each time |
| The shared store becomes critical | it must be **fast** and must **not go down** |
| Some things are naturally stateful | a live video call or an online game keeps a connection open to one server |

The usual answer: **keep the servers stateless, and keep the state in a place built to hold it.**

<p align="center"><img src="diagrams/15-nothing-is-free.png" width="70%" alt="Nothing is free"/></p>

### 🔍 Going deeper (for senior interviews)

- **Stateless fixes server crashes, not every failure.** Moving the cart out of server memory means a crashed or restarted server loses nothing. The shared store is now the critical piece: if it is slow, down, or its copies lag behind, carts and orders can still go wrong. That's why it gets replicated and monitored.
- **Retries and duplicate orders.** If the app sends `POST /orders` and the answer gets lost, a retry could place the order twice. Real systems send an **idempotency key** with the request so the server can spot the repeat. (GET is safe to repeat; POST is not, per RFC 9110.)
- **Tokens and revocation.** A signed token can be checked without a lookup, but many systems still do a quick lookup to see if the token was **revoked** (logout, stolen phone) or to fetch fresh permissions. Short expiry times plus refresh tokens are the usual middle ground.
- **Everyday REST vs strict REST.** Most "REST APIs" are JSON over HTTP with resource URLs and methods. Fielding's full definition has more constraints (such as hypermedia links, HATEOAS), which many APIs don't follow.

## ⚠️ Common mix-up: stateless ≠ forgetful app

Many people think **stateless** means the app stores nothing. It doesn't. Your cart, your orders, your account are all still saved. They're just not kept **inside the server that answers you**.

| | |
|:--|:--|
| Stateless server? | ✅ Yes |
| Forgetful app? | ❌ No |

<p align="center"><img src="diagrams/16-common-mix-up.png" width="70%" alt="Common mix-up"/></p>

---

## 🎤 Interview angle

| Level | What a good answer covers |
|:--|:--|
| 🟢 **Junior** | Explain client and server, what an API is, and the difference between GET and POST |
| 🔴 **Senior** | Why stateless servers scale, where sessions live, and what happens when the shared store is slow or down |

<p align="center"><img src="diagrams/17-interview-answers.png" width="70%" alt="Junior vs senior answers"/></p>

## 🧠 Key terms

| Term | In plain words |
|:--|:--|
| **Client** | Anything that asks: a phone app, a browser, even another server |
| **Server** | A computer that waits for requests, does the work, and sends back an answer |
| **API** | The menu: what you can ask for, and exactly how |
| **GET / POST** | "Give me something" / "here's something new, please save it" |
| **Status code** | The server's short answer, like 200 OK or 201 Created |
| **JSON** | A simple text format for the answer that both sides understand |
| **Stateful server** | Remembers you between requests (in its own memory) |
| **Stateless server** | Keeps nothing about you; every request carries what's needed |
| **Shared store** | The database or cache all servers can reach, where state lives |
| **Cookie** | A small note the website asks your browser to keep and send back |
| **Session ID** | A ticket the server uses to look up your visit |
| **Token** | A signed pass the server can check without looking anything up |
| **REST** | The style most web APIs follow; stateless is one of its rules |

## 🔁 Recap

- A **client** asks, a **server** answers.
- An **API** is the menu: what you can ask for, and how.
- **Stateful** servers remember you; **stateless** servers don't, so any server can answer any request.
- The **state** lives in a **shared store**, with a small **ticket** in every request.

<p align="center"><img src="diagrams/18-recap.png" width="80%" alt="Recap"/></p>

💬 **Question for the comments:** think of an app you use every day. What do you think it remembers about you, and where does it keep it?

## 📚 Sources (facts as of December 2026)

- RFC 9110: HTTP semantics (methods such as GET and POST, status codes including 200 and 201); HTTP is described as a stateless protocol.
- RFC 6265: HTTP state management (cookies). Cookies were first developed at Netscape in 1994 by Lou Montulli.
- R. T. Fielding, *Architectural Styles and the Design of Network-based Software Architectures*, PhD dissertation, UC Irvine, 2000 (REST; statelessness as a constraint).
- RFC 8259: the JSON data interchange format.
- RFC 7519: JSON Web Token (JWT), a common signed-token format.

---

<p align="center">
⬅️ <a href="../sd02-what-happens-when-you-open-a-website/">SD02 · What happens when you open a website?</a> &nbsp;·&nbsp; <a href="../README.md">All episodes</a> &nbsp;·&nbsp; SD04 · Latency vs throughput (coming next) ➡️
</p>

<p align="center"><sub>© 2026 Chetech · CC BY-NC 4.0 · The food app in the video is made up. Scenes in the video marked as illustrations were made with AI image tools.</sub></p>
