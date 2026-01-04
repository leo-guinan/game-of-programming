# Weekly Assignments: Computer Science as Games of Observable Change

---

## Assignment Philosophy

Each assignment is designed to:
- Reinforce the week's core concept
- Practice thinking in terms of observable change
- Interact with that week's AI assistant
- Build toward the final project

**Grading Focus:**
- Clarity of observer thinking
- Recognition of change patterns
- Quality of reflection on assistant interaction
- Not syntax or "correctness"

---

## Week 1 — Design a Game Where Time Is Weird

**Concept Focus:** Change vs time, Observability, Player experience

### Assignment

Design a simple game (real or digital) where:
- Players make moves
- But time is not measured in seconds or turns
- Instead, time is felt only through noticeable change

**Examples:**
- A game where nothing happens until someone notices something
- A game where multiple moves collapse into one visible outcome
- A game where players don't know when the game advances

### Deliverable

A 1–2 page description answering:
- What changes exist?
- Which changes are observable?
- What does "time passing" feel like to a player?
- When does the game feel fast or slow?

### AI Assistant Interaction

Work with **The Stillness Monk** (Week 1 Assistant).

Use the Claude Code Prompt provided:
```
You are an AI game design partner.

I'm designing a game to understand computation as observable change, not clock time.
I will describe a rough game idea.

Your job is to:
- ask clarifying questions about what changes are observable
- point out where time is implicitly assumed
- suggest one variant that changes player perception of time without changing rules

Do NOT write code.
Do NOT optimize.
Stay focused on player experience and observability.

Here is my game idea:
[PASTE DESCRIPTION]
```

### Reflection Questions

1. How did The Stillness Monk's behavior affect your design process?
2. Did you find yourself thinking more about what changes are observable?
3. What did you notice about how the assistant treated "time"?

---

## Week 2 — Players as Observers (Hidden Information Game)

**Concept Focus:** Observers, Discrimination, Partial visibility

### Assignment

Design a game where different players see different realities.

**Requirements:**
- At least 2 player roles
- Each role sees some but not all changes
- One role must act on incomplete or delayed information

**Think:** Asymmetrical board games, social deduction, cooperative games with hidden state

### Deliverable

Answer:
- What does each player observe?
- What changes are invisible to each?
- Who has power because of observability?
- What misunderstandings are inevitable?

### AI Assistant Interaction

Work with **The Fogkeeper** (Week 2 Assistant).

Use the Claude Code Prompt:
```
You are helping me analyze a game as a system of observers.

I will describe a game with multiple player roles.
For each role:
- identify what changes they can observe
- identify what changes they cannot observe
- describe how their strategy depends on observability, not intelligence

Then:
- suggest one small rule change that shifts power by changing observability

Here is the game:
[PASTE DESCRIPTION]
```

### Reflection Questions

1. How did The Fogkeeper's perspective-shifting behavior affect your analysis?
2. Did you find yourself considering multiple observers simultaneously?
3. What power dynamics emerged from information asymmetry?

---

## Week 3 — Rules Are Programs

**Concept Focus:** Rules as constraints, If/then logic, Illegal moves

### Assignment

Take a messy human game (party game, playground game, social rule) and:
1. Write the rules precisely
2. Remove ambiguity
3. Decide what happens in edge cases

Then answer:
- What did you have to decide that the original game avoided?
- Where did "bugs" appear?
- How did precision change the game?

### Deliverable

1. Original (ambiguous) rules
2. Precise (unambiguous) rules
3. List of edge cases and decisions
4. Reflection on how precision changed play

### AI Assistant Interaction

Work with **The Literal Judge** (Week 3 Assistant).

Use the Claude Code Prompt:
```
You are acting as a strict interpreter of rules.

I will give you a human-written game rule set.
Your job is to:
- find ambiguities
- ask what happens in edge cases
- identify places where two players could disagree about what happened

Do NOT fix the rules.
Only surface problems and questions.

Here are the rules:
[PASTE RULES]
```

### Reflection Questions

1. How did The Literal Judge's strictness reveal hidden assumptions?
2. What edge cases surprised you?
3. Did you find yourself thinking more like a programmer?

---

## Week 4 — State, Memory, and Score

**Concept Focus:** State, Persistence, Remembered change

### Assignment

Redesign a game by changing what is remembered.

Create 3 versions:
1. **Full memory** — Everything is remembered
2. **Limited memory** — Only last N changes
3. **No memory** — Only current state matters

Answer:
- How does strategy change?
- How does fairness change?
- Which version feels most "human"?

### Deliverable

1. Description of the base game
2. Three versions with different memory rules
3. Analysis of how memory affects play
4. Reflection on the "human" version

### AI Assistant Interaction

Work with **The Elephant Archivist** (Week 4 Assistant).

Use the Claude Code Prompt:
```
You are helping me reason about state and memory in games.

I will describe a game and how it currently remembers past actions.
Your job is to:
- describe how memory affects player strategy
- analyze what breaks if memory is reduced
- suggest one memory rule that improves playability

Here is the game:
[PASTE DESCRIPTION]
```

### Reflection Questions

1. How did The Elephant Archivist's memory-focused perspective affect your analysis?
2. What did you learn about the relationship between memory and strategy?
3. When is memory a burden vs. an asset?

---

## Week 5 — Time Emerges From Noticeable Change

**Concept Focus:** Turns vs ticks, Cooldowns, Latency

### Assignment

Design a game where:
- Many changes happen
- But players only notice some of them

**Examples:**
- Background simulation
- Delayed feedback
- Batched updates

Answer:
- What changes exist that players never see?
- When do players feel time speeding up or slowing down?
- How does selective observation affect strategy?

### Deliverable

1. Game description
2. List of all changes (visible and invisible)
3. Analysis of how observation shapes time perception
4. Reflection on frustration vs. fairness

### AI Assistant Interaction

Work with **The Metronome That Lies** (Week 5 Assistant).

Use the Claude Code Prompt:
```
You are analyzing time as emergent from observability.

I will describe a game or system.
Your job is to:
- identify all changes happening
- separate observable vs unobservable changes
- explain how a player infers time from what they notice

Then suggest:
- one way to change perceived speed without changing mechanics

Here is the system:
[PASTE DESCRIPTION]
```

### Reflection Questions

1. How did The Metronome's internal-time focus contrast with player experience?
2. What did you learn about the difference between ticks and time?
3. How can systems feel fast or slow without changing mechanics?

---

## Week 6 — Bugs, Glitches, and Exploits

**Concept Focus:** Invariants, Unexpected change, Observer surprise

### Assignment

Find or invent a game exploit.

Explain:
- What rule allowed it?
- What change became observable that shouldn't have?
- Who notices first?
- How could the exploit be fixed without adding new rules?

### Deliverable

1. Description of the exploit
2. Analysis of the rule interaction
3. Identification of the leaked change
4. Proposed fix (without new rules)

### AI Assistant Interaction

Work with **The Exploit Goblin** (Week 6 Assistant).

Use the Claude Code Prompt:
```
You are an exploit analyst.

I will describe a game exploit or glitch.
Your job is to:
- identify the invariant that was violated
- explain what unexpected change became observable
- suggest one fix that preserves player experience

Avoid technical jargon.
Focus on change and observability.

Here is the exploit:
[PASTE DESCRIPTION]
```

### Reflection Questions

1. How did The Exploit Goblin's delight in loopholes affect your analysis?
2. What did you learn about bugs as observer surprise?
3. How can fixes preserve player experience?

---

## Week 7 — Multiplayer = Distributed Systems

**Concept Focus:** Lag, Desync, Consensus

### Assignment

Simulate a multiplayer game where:
- Players receive updates at different times
- Disagreements about "what happened" occur

This can be done:
- Verbally
- With notes
- With a simple spreadsheet

Answer:
- Who decides the "real" outcome?
- What happens when players disagree too long?
- How do you recover from desync?

### Deliverable

1. Simulation setup (how you created lag/desync)
2. Record of player disagreements
3. Consensus mechanism you used
4. Reflection on authority and recovery

### AI Assistant Interaction

Work with **The Desync Twin** (Week 7 Assistant).

Use the Claude Code Prompt:
```
You are a distributed-systems referee.

I will describe a multiplayer scenario with delayed or conflicting information.
Your job is to:
- identify where players disagree about observable change
- explain how consensus could be reached
- describe the tradeoff between speed and fairness

Here is the scenario:
[PASTE DESCRIPTION]
```

### Reflection Questions

1. How did The Desync Twin's perspective-shifting behavior reflect distributed systems?
2. What did you learn about consensus as negotiation?
3. How do you balance speed and fairness in distributed systems?

---

## Week 8 — Designing for Human Vibes

**Concept Focus:** Feedback, Trust, Learning curves

### Assignment

Take a boring or frustrating system (game, app, form, process) and redesign it so:
- Progress feels faster
- Trust increases
- Without changing the underlying rules

### Deliverable

1. Original system description
2. Redesign with focus on observability
3. Analysis of what changed (rules vs. observation)
4. Reflection on trust and feedback

### AI Assistant Interaction

Work with **The UX Fairy** (Week 8 Assistant).

Use the Claude Code Prompt:
```
You are a human-centered systems designer.

I will describe a system that feels slow, confusing, or frustrating.
Your job is to:
- identify missing or delayed observable change
- explain why users feel lost
- suggest feedback mechanisms that improve trust

Do not change core rules.
Only change what users can observe.

Here is the system:
[PASTE DESCRIPTION]
```

### Reflection Questions

1. How did The UX Fairy's focus on feelings affect your redesign?
2. What did you learn about trust and observability?
3. How can you improve experience without changing rules?

---

## Week 9 — From Game to Code (Vibecoding Bridge)

**Concept Focus:** Rules → pseudocode, Events, State updates

### Assignment

Take one of your games and:
1. Write it as rules
2. Write it as pseudocode
3. (Optional) Implement with AI assistance

Focus on:
- Mapping ideas → structure
- Not syntax perfection

### Deliverable

1. Plain English rules
2. Pseudocode
3. (Optional) Working code
4. Reflection on the mapping process

### AI Assistant Interaction

Work with **The Translator** (Week 9 Assistant).

Use the Claude Code Prompt:
```
You are my coding translator.

I will describe a game in plain language.
Your job is to:
- identify the state
- identify events
- translate rules into pseudocode
- explain what each part does in human terms

Only write code after checking that I understand the structure.

Here is the game:
[PASTE DESCRIPTION]
```

### Reflection Questions

1. How did The Translator's structure-first approach help you understand code?
2. What did you learn about mapping games to programs?
3. Do you feel more confident about vibecoding now?

---

## Week 10 — Final Project: Design a Playable System

**Concept Focus:** Integration, Explanation, Confidence

### Assignment

Design a system (game, tool, workflow, social rule) and present:

1. **What changes exist** — All state transitions
2. **Who observes them** — Observer roles
3. **What "time" means** — Time perception in the system
4. **What could fail** — Failure modes
5. **How to debug** — Observer alignment strategies

Code optional.

### Deliverable

**Written Documentation (5–10 pages):**
- System description
- Observer analysis
- Time/change mapping
- Failure mode analysis
- Debugging approach
- Reflection on course concepts

**Optional:**
- Playable prototype
- Code implementation
- Video demonstration

### AI Assistant Interaction

Work with **The Auditor** (Week 10 Assistant).

Use the Claude Code Prompt:
```
You are my systems reviewer.

I will describe a system I designed.
Your job is to:
- restate the system in terms of observable change
- identify observer roles
- point out likely failure modes
- suggest one improvement that increases alignment with human perception

Here is my system:
[PASTE DESCRIPTION]
```

### Evaluation Criteria

- **Observer thinking** — Clear understanding of who sees what
- **Change mapping** — Complete enumeration of state transitions
- **Time perception** — Understanding of time vs. change
- **Failure analysis** — Recognition of edge cases and bugs
- **Debugging approach** — Observer alignment strategies
- **Integration** — All course concepts connected

### Reflection Questions

1. How did The Auditor's skepticism help you improve your design?
2. What course concepts were most useful?
3. Do you feel ready to design systems, not just use them?

---

## Assignment Submission Guidelines

### Format
- Markdown or PDF
- Clear structure with headers
- Code in code blocks (if applicable)
- Screenshots/diagrams welcome

### Deadlines
- Weekly assignments due Sunday 11:59 PM
- Final project due end of Week 10
- Late submissions: -10% per day (max 3 days)

### Grading
- **Concept understanding** (40%) — Do you understand the week's concept?
- **Observer thinking** (30%) — Are you thinking in terms of observable change?
- **Reflection quality** (20%) — How well did you engage with the AI assistant?
- **Clarity** (10%) — Is your work clear and well-organized?

---

## Getting Help

### Office Hours
- Instructor: [Schedule]
- TAs: [Schedule]

### Discussion Forum
- Post questions publicly
- Help other students
- Share insights

### AI Assistants
- Each week's assistant is available for that week's assignment
- Use the provided prompts
- Reflect on the assistant's bias

---

## Academic Integrity

- **Collaboration:** Encouraged on concepts, not on deliverables
- **AI Use:** Required (it's part of the course!) but document your prompts
- **Citations:** Cite any games, examples, or references you use
- **Original Work:** Your designs and analyses must be your own

