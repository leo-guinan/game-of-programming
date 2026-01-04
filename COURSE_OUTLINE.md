# Course Outline: Computer Science as Games of Observable Change

---

## Course Philosophy

This course reframes computer science not as mathematics or syntax, but as the study of **observable change** through the lens of **games**.

**Core Premises:**
- A program is a game
- A game is a set of allowed changes
- Time is what players notice
- Code comes after intuition

**Pedagogical Approach:**
- Concepts map to games, players, changes, and observers
- Students learn through interaction with biased AI assistants
- Each week introduces a new observer model
- Final exam is an "Observer Turing Test"

---

## Module Structure

### Module 0 — What Is a Game, Really?

**Big Idea:** A game is rules + change + observation.

**Concepts:**
- State
- Move
- Observable outcome
- Win/loss as recognition events

**Games Used:**
- Rock–Paper–Scissors
- Tic-Tac-Toe
- Charades (important!)
- "Telephone" (message distortion)

**Key Exercise:**  
Students invent a game where players make moves, but only some moves are visible to others.

→ This quietly introduces observability, hidden state, and lag.

---

### Module 1 — Change Before Time

**Big Idea:** Time doesn't matter. Change does.

**Concepts (no math):**
- Change ≠ progress
- Invisible change
- Observable vs latent state

**Games Used:**
- Turn-based board games vs real-time games
- Speed chess vs correspondence chess
- Idle games (Cookie Clicker!)

**Key Exercise:**  
Students play the same game under two rules:
1. Every move is announced
2. Only outcomes are announced

Discuss: Did the "time" feel different? Did strategy change?

---

### Module 2 — Players as Observers

**Big Idea:** Different players see different games.

**Concepts:**
- Observer
- Resolution
- Perspective
- Fog of war

**Games Used:**
- Poker
- Battleship
- Among Us
- Hidden-role games

**Key Exercise:**  
Design a game where:
- One player has full visibility
- Others have partial visibility

Then ask: Who has power? Who has agency? Who feels "confused"?

→ This is theory of mind without calling it that.

---

### Module 3 — Rules as Programs

**Big Idea:** A program is just rules about allowed change.

**Concepts:**
- If/then
- Conditions
- Constraints
- Illegal moves

**Games Used:**
- Chess (illegal moves)
- Soccer (offsides)
- Card games with special rules

**Key Exercise:**  
Take a playground game and:
1. Write the rules precisely
2. Remove ambiguity
3. Decide what happens on edge cases

Then show: "Congratulations, you just wrote a program."

---

### Module 4 — State, Memory, and Score

**Big Idea:** Memory is remembered change.

**Concepts:**
- State
- Persistence
- Score
- History

**Games Used:**
- Scorekeeping games
- RPG character sheets
- Roguelikes vs save-anytime games

**Key Exercise:**  
Ask:
- What happens if the score resets?
- What if only the last move is remembered?
- What if memory is expensive?

→ This becomes variables and storage naturally.

---

### Module 5 — Time Is What Players Notice

**Big Idea:** Time emerges from noticeable change.

**Concepts:**
- Turn
- Tick
- Cooldown
- Latency

**Games Used:**
- Turn timers
- Cooldowns in video games
- Rhythm games

**Key Exercise:**  
Design a game where:
- Moves happen constantly
- But players only notice them occasionally

Discuss: frustration, fairness, strategy

→ This maps directly to async systems.

---

### Module 6 — Bugs Are Invisible or Unexpected Change

**Big Idea:** Bugs are not "wrong logic." They are change that surprises an observer.

**Concepts:**
- Expectation
- Invariant
- Glitch
- Exploit

**Games Used:**
- Speedrunning glitches
- Exploits in online games
- House rules breaking games

**Key Exercise:**  
Find or invent a game exploit. Then ask:
- What rule allowed it?
- What change leaked?
- Who noticed first?

→ This reframes debugging as perception alignment.

---

### Module 7 — Multiplayer = Distributed Systems

**Big Idea:** Multiplayer games are distributed systems.

**Concepts:**
- Desync
- Lag
- Consensus
- Authority

**Games Used:**
- Online shooters
- Turn-based multiplayer
- Collaborative drawing games

**Key Exercise:**  
Simulate lag by:
- Delaying some players' information
- Allowing conflicting views

Ask: Who decides what "really" happened? How do you recover?

→ This is Paxos, without the trauma.

---

### Module 8 — Designing for Humans (Vibecoding)

**Big Idea:** Good systems match human observability, not machine capability.

**Concepts:**
- Feedback
- Affordances
- Learning curves
- Trust

**Games Used:**
- Onboarding tutorials
- UX in games
- "Juicy" feedback vs silent systems

**Key Exercise:**  
Redesign a simple game so that:
- Players feel progress faster
- Even if rules don't change

→ This is UX + alignment + coding intuition.

---

### Module 9 — From Games to Code (Soft Landing)

**Big Idea:** Code is just a way to freeze game rules.

**Concepts:**
- Pseudocode
- Event loops
- State updates
- Transition

**Key Exercise:**  
Take a game they designed and:
1. Write it as plain English rules
2. Turn rules into pseudocode
3. Show the equivalent code

No syntax drills. Only mapping.

---

### Module 10 — Final Project: Design a Playable System

**Requirements:**  
Students design a system (game, tool, workflow, social rule) and explain:
- What changes exist
- Who observes them
- What "time" means in their system
- What could go wrong

Code optional but encouraged.

---

## Weekly Flow

Each week follows this pattern:
1. **Concept Introduction** — Big idea + games + concepts
2. **Exercise** — Hands-on game design or analysis
3. **Assistant Interaction** — Work with that week's AI assistant
4. **Reflection** — How did the assistant's bias affect the work?
5. **Assignment** — Document and submit

---

## Final Exam: The Observer Turing Test

Students are dropped into a chat with one unknown assistant (no labels) for 10–15 minutes.

**Task:** Identify:
- Which assistant it is
- What its observability bias is
- What kind of system it would fail at
- How to design around its bias

**Passing Insight:** "I don't just know what this system does—I know how it sees."

---

## Learning Outcomes

By the end of this course, students will:

1. **Understand systems as observers** — Not just what happens, but who sees it
2. **Recognize patterns of change** — Observable vs invisible, expected vs unexpected
3. **Design for human perception** — Not machine efficiency, but human understanding
4. **Debug by observation** — Ask "what change is (not) visible?"
5. **Vibecode confidently** — Intuition backed by clear mental models
6. **Work with AI systems** — Understand observer biases, not just prompts

---

## Why This Approach Works

This course doesn't just teach CS. It teaches:
- **Alignment** — How systems see the world
- **Design** — How to shape observable change
- **Trust** — How to work with biased systems
- **Debugging** — How to fix perception mismatches

Students stop asking "Is this AI smart?" and start asking "What kind of observer am I talking to?"

That's the real Turing test now.

