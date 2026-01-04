# Modules: Computer Science as Games of Observable Change

Detailed breakdown of all 10 modules in the course.

---

## Module 0 — What Is a Game, Really?

**Big Idea:** A game is rules + change + observation.

### Concepts
- **State** — The current configuration of the game
- **Move** — An allowed change to the state
- **Observable outcome** — What players can see after a move
- **Win/loss as recognition events** — Victory and defeat are observer recognitions, not absolute truths

### Games Used
1. **Rock–Paper–Scissors** — Simple state transitions
2. **Tic-Tac-Toe** — Observable state changes
3. **Charades** — Hidden information and interpretation
4. **"Telephone"** — Message distortion through observers

### Key Exercise
Have students invent a game where:
- Players make moves
- But only some moves are visible to others

→ This quietly introduces observability, hidden state, and lag.

### Learning Outcomes
- Students understand games as systems of change
- Students recognize that visibility is not automatic
- Students begin to think about "who sees what"

---

## Module 1 — Change Before Time

**Big Idea:** Time doesn't matter. Change does.

### Concepts (no math)
- **Change ≠ progress** — Not all change moves toward a goal
- **Invisible change** — Change that happens but isn't observed
- **Observable vs latent state** — What's visible vs what's hidden

### Games Used
- Turn-based board games vs real-time games
- Speed chess vs correspondence chess
- Idle games (Cookie Clicker!)

### Key Exercise
Students play the same game under two rules:
1. Every move is announced
2. Only outcomes are announced

**Discussion questions:**
- Did the "time" feel different?
- Did strategy change?
- When did players feel like time was passing?

### Learning Outcomes
- Students separate clock time from experienced time
- Students recognize that time is inferred from change
- Students understand that different feedback loops create different time perceptions

---

## Module 2 — Players as Observers

**Big Idea:** Different players see different games.

### Concepts
- **Observer** — An agent that perceives change
- **Resolution** — The granularity of observation
- **Perspective** — The frame through which change is viewed
- **Fog of war** — Intentionally hidden information

### Games Used
- **Poker** — Asymmetric information
- **Battleship** — Hidden state discovery
- **Among Us** — Social deduction with partial visibility
- Hidden-role games (Mafia, Secret Hitler)

### Key Exercise
Design a game where:
- One player has full visibility
- Others have partial visibility

Then ask:
- Who has power?
- Who has agency?
- Who feels "confused"?

→ This is theory of mind without calling it that.

### Learning Outcomes
- Students understand that perspective shapes strategy
- Students recognize power comes from information asymmetry
- Students begin to think about multiple observers simultaneously

---

## Module 3 — Rules as Programs

**Big Idea:** A program is just rules about allowed change.

### Concepts
- **If/then** — Conditional logic
- **Conditions** — Predicates that enable or disable moves
- **Constraints** — Limits on allowed changes
- **Illegal moves** — Changes that are explicitly forbidden

### Games Used
- Chess (illegal moves)
- Soccer (offsides)
- Card games with special rules

### Key Exercise
Take a playground game and:
1. Write the rules precisely
2. Remove ambiguity
3. Decide what happens on edge cases

Then show: "Congratulations, you just wrote a program."

### Learning Outcomes
- Students understand programs as rule sets
- Students recognize ambiguity as a source of bugs
- Students learn to think about edge cases explicitly

---

## Module 4 — State, Memory, and Score

**Big Idea:** Memory is remembered change.

### Concepts
- **State** — Remembered configuration
- **Persistence** — State that survives across sessions
- **Score** — Accumulated remembered change
- **History** — A sequence of remembered states

### Games Used
- Scorekeeping games
- RPG character sheets
- Roguelikes vs save-anytime games

### Key Exercise
Ask:
- What happens if the score resets?
- What if only the last move is remembered?
- What if memory is expensive?

→ This becomes variables and storage naturally.

### Learning Outcomes
- Students understand state as remembered change
- Students recognize trade-offs in memory systems
- Students see how memory shapes strategy

---

## Module 5 — Time Is What Players Notice

**Big Idea:** Time emerges from noticeable change.

### Concepts
- **Turn** — A discrete unit of observable change
- **Tick** — An internal update cycle
- **Cooldown** — A delay before a move becomes available again
- **Latency** — Delay between action and observable outcome

### Games Used
- Turn timers
- Cooldowns in video games
- Rhythm games

### Key Exercise
Design a game where:
- Moves happen constantly
- But players only notice them occasionally

Discuss:
- Frustration
- Fairness
- Strategy

→ This maps directly to async systems.

### Learning Outcomes
- Students understand time as emergent from observability
- Students recognize the difference between internal ticks and player experience
- Students see how timing affects strategy and fairness

---

## Module 6 — Bugs Are Invisible or Unexpected Change

**Big Idea:** Bugs are not "wrong logic." They are change that surprises an observer.

### Concepts
- **Expectation** — What an observer predicts will change
- **Invariant** — A property that should never change
- **Glitch** — A visible break in expected behavior
- **Exploit** — Unintended change that benefits a player

### Games Used
- Speedrunning glitches
- Exploits in online games
- House rules breaking games

### Key Exercise
Find or invent a game exploit. Then ask:
- What rule allowed it?
- What change leaked?
- Who noticed first?

→ This reframes debugging as perception alignment.

### Learning Outcomes
- Students understand bugs as observer surprise
- Students recognize that exploits emerge from rule interactions
- Students see debugging as aligning expectations with reality

---

## Module 7 — Multiplayer = Distributed Systems

**Big Idea:** Multiplayer games are distributed systems.

### Concepts
- **Desync** — Observers seeing different states
- **Lag** — Delay in state propagation
- **Consensus** — Agreement about what happened
- **Authority** — Who decides the "true" state

### Games Used
- Online shooters
- Turn-based multiplayer
- Collaborative drawing games

### Key Exercise
Simulate lag by:
- Delaying some players' information
- Allowing conflicting views

Ask:
- Who decides what "really" happened?
- How do you recover?
- What if players never agree?

→ This is Paxos, without the trauma.

### Learning Outcomes
- Students understand distributed systems as multiplayer games
- Students recognize consensus as a negotiation problem
- Students see lag and desync as observer misalignment

---

## Module 8 — Designing for Humans (Vibecoding)

**Big Idea:** Good systems match human observability, not machine capability.

### Concepts
- **Feedback** — Observable change that confirms actions
- **Affordances** — Perceived possibilities for action
- **Learning curves** — How quickly players understand the system
- **Trust** — Confidence that the system will behave predictably

### Games Used
- Onboarding tutorials
- UX in games
- "Juicy" feedback vs silent systems

### Key Exercise
Redesign a simple game so that:
- Players feel progress faster
- Even if rules don't change

→ This is UX + alignment + coding intuition.

### Learning Outcomes
- Students understand UX as observability design
- Students recognize that feeling matters more than correctness
- Students see how feedback shapes trust and engagement

---

## Module 9 — From Games to Code (Soft Landing)

**Big Idea:** Code is just a way to freeze game rules.

### Concepts
- **Pseudocode** — Rules written in structured language
- **Event loops** — The cycle of observing and responding to change
- **State updates** — Changing remembered configuration
- **Transition** — Moving from one state to another

### Key Exercise
Take a game they designed and:
1. Write it as plain English rules
2. Turn rules into pseudocode
3. Show the equivalent code

No syntax drills. Only mapping.

### Learning Outcomes
- Students see code as frozen rules
- Students understand the mapping from games to programs
- Students gain confidence that code is just structure, not magic

---

## Module 10 — Final Project: Design a Playable System

**Big Idea:** Integration of all concepts into a complete system.

### Requirements
Students design a system (game, tool, workflow, social rule) and present:

1. **What changes exist** — All possible state transitions
2. **Who observes them** — Different observer roles
3. **What "time" means** — How time is experienced in the system
4. **What could fail** — Failure modes and edge cases
5. **How to debug** — How to identify and fix observer misalignment

Code optional but encouraged.

### Presentation Format
- Written documentation (5–10 pages)
- Optional: Playable prototype
- Must explain system in terms of observable change

### Evaluation Criteria
- Clarity of observer roles
- Understanding of time vs change
- Recognition of failure modes
- Quality of debugging approach

### Learning Outcomes
- Students integrate all course concepts
- Students demonstrate observer thinking
- Students show they can design systems, not just use them

---

## Module Progression

Each module builds on previous ones:

1. **Games → Observers** (Modules 0–2)
2. **Rules → State → Time** (Modules 3–5)
3. **Bugs → Distributed → Design** (Modules 6–8)
4. **Code → Integration** (Modules 9–10)

The course moves from **concrete games** to **abstract concepts** to **practical application**, all through the lens of observable change.

