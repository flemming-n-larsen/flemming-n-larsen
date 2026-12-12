# Flemming N. Larsen

**AI Developer · Principal Software Engineer · Open Source Developer · Author**

I've been programming since 1986. Today I work full-time as an AI developer, and I spend much of my spare time on AI development in my own open source projects. I build tools and workflows that help coding agents understand what we're trying to achieve and verify that the software they produce does what we asked for.

I created [Robocode Tank Royale](https://github.com/robocode-dev/tank-royale) and have led development of [Robocode](https://github.com/robo-code/robocode) since 2006.

## What I'm working on

A pull request can pass every test and still solve the wrong problem. When a coding agent writes both the implementation and the tests, the same misunderstanding can end up in both.

That's the problem behind my work on **intent engineering**. I want a reviewer to be able to trace a change back to the original request, see which decisions shaped it, and check what evidence we have that it works.

I'm developing OpenSpec schemas that keep specifications, decisions and their rationale together in the repository. That way, the next developer or coding agent can see why a choice was made long after the original conversation has ended.

I'm also experimenting with automated pull request reviews. Two questions I want a reviewer to ask are *“What did we agree to that the code leaves out?”* and *“What did the code change that nobody asked for?”*

My longer-term goal is an **autonomous software factory**. I'm exploring how far a change can travel from a request to a verified release on its own, and how to recognise when an agent needs to stop and ask a human for a decision. As an engineer, I remain accountable for what I ship.

## Books

**[*Intent Engineering for Coding Agents*](https://intent-engineering-for-coding-agents.github.io/book/) (2026)**  
How to turn a request into a specification, give a coding agent the context it needs, and verify that the result matches the original intent.

**[*The Book of Robocode*](https://book.robocode.dev/) (started in 2025)**  
I started this guide to bring together two decades of knowledge scattered across the community wiki and forums. It covers both Robocode and Robocode Tank Royale, from the physics of the arena to competitive strategy.

## Robocode

In Robocode, you write the AI for a robot tank and watch it compete against other people's code. Mathew Nelson created the game at IBM in 2001. I took over as lead developer in 2006 and have maintained it in my spare time ever since.

Maintaining a game with an active tournament community teaches you a lot about backwards compatibility. A small change to the physics can alter the outcome of battles between bots written years ago. Players depend on the simulation being deterministic.

In 2010, I started working on a question of my own. **What would Robocode look like if you could write a bot in practically any language?**

My answer was [Robocode Tank Royale](https://github.com/robocode-dev/tank-royale). A WebSocket protocol separates the game server from the bots, so they can run in different languages and on different platforms. I worked on it privately for twelve years before making it public in 2022.

## Plain Text as Code

**I believe people and AI agents should be able to read and edit everything in a repository directly as plain text.** A text editor should be enough to change a specification, update a diagram or record a decision. Specialised tools can help visualise the result, but they should never be required to make the change.

I wrote [*The Plain Text as Code Manifest*](https://github.com/Plain-Text-as-Code) to explain how I put this principle into practice.

On Tank Royale, I use architecture decision records to capture why I made a choice, Structurizr DSL for C4 diagrams, and Mermaid for domain models. A change to the design can be reviewed in the same pull request as the implementation. A coding agent can read the reasoning behind an old decision before proposing a new one.

I write about this approach on my [Architecture as Code blog](https://architecture-as-code.hashnode.dev/). There's also a [working example](https://github.com/flemming-n-larsen/architecture-as-code-example).

## Where it started

In 1986, my school introduced us to programming on a Butler computer from Regnecentralen. Our teacher had built a Turtle language on top of COMAL. I got an access card so I could use the machine after school, often on my own.

One day I accidentally interrupted the Turtle program and discovered the COMAL code underneath. I borrowed a book on COMAL 80 from the library and added a routine to draw circles.

They took away my access card.

At home, I eventually got a second-hand Lambda 8300, a ZX81 clone with a 16 KB RAM expansion that reset the machine if I touched it. I had no way to save my programs, so I had to type them in again from scratch. A Sharp pocket computer, a VIC-20, a Commodore 64 and an Amiga 500 followed. By then I was writing assembly.

I earned my master's degree in computer science at Aalborg University in 2001. Since then I've worked on embedded systems, telecom middleware, enterprise architecture and cloud-native backends, mostly in Java and Kotlin. I earned my DISAC Foundation and Practitioner certifications in IT architecture in 2014.

I live near Aalborg in northern Denmark with my partner. I'm a father of four and a regular runner. Some of my best ideas come to me a few kilometres into a run.
