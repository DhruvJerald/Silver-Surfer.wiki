# Rule-Based Agent

## Definition

A deterministic, speed-aware decision system that selects the safest lane based on obstacle proximity using heuristic evaluation.

---

## Demo

Watch the agent in action:
https://youtu.be/lBYoaGUBwL4

Note: The recording quality does not reflect the actual game experience.

---

## Overview

This agent is fully rule-based.

* It does not learn
* It does not adapt
* It follows fixed logic defined beforehand

Its only objective:

Stay alive as long as possible by always choosing the safest lane.

---

## Core Idea

At every frame, the agent:

1. Observes all three lanes
2. Measures obstacle distances
3. Decides whether to:

   * Stay in the current lane
   * Move up
   * Move down

There is no memory, no prediction, and no long-term planning.

It reacts purely to the current state of the environment.

---

## Mental Model

Think of it like a cautious driver who:

* Only looks at what is directly ahead
* Never plans ahead
* Always picks the clearest path available

It works well — until it doesn’t.

---

## Example Scenario

Lane 0 (Top):     |----🚧---------|
Lane 1 (Mid):     |--🚧-----------|   ← Player
Lane 2 (Bottom):  |-------🚧------|

Distances to obstacles:

Top:    200   (danger)
Mid:    100   (immediate danger)
Bottom: 500   (safest)

The agent will move down.

---

## Decision Flow

Step-by-step logic:

Step 1: Measure distances
↓
[300, 100, 500]

Step 2: Apply simple lookahead (adjust distances)
↓
[300, 100, 400]

Step 3: Check current lane safety
↓
Current lane = 100  → unsafe

Step 4: Find best lane
↓
Lane 2 = 400  → best option

Step 5: Validate safety threshold
↓
400 > threshold  → safe

Step 6: Execute action
↓
MOVE DOWN

---

## Visual Decision Diagram

```
      +----------------------+
      |   Read Distances     |
      | [t, m, b]            |
      +----------+-----------+
                 |
                 v
      +----------------------+
      |  Is current safe?    |
      +----+-----------+-----+
           |           |
         YES          NO
           |           |
           v           v
       [STAY]    +------------------+
                 | Find safest lane |
                 +--------+---------+
                          |
                          v
                 +------------------+
                 | Above threshold? |
                 +--------+---------+
                          |
                +---------+---------+
                |                   |
               YES                 NO
                |                   |
                v                   v
            [MOVE]               [STAY]
```

---

## Key Characteristics

Strengths:

* Fast and lightweight
* No training required
* Completely predictable
* Easy to debug

Limitations:

* No learning capability
* Cannot improve over time
* No long-term planning
* Fails in complex or fast-changing scenarios

---

## Behavior Summary

* Always chooses the safest visible lane
* Avoids immediate danger
* Does not anticipate future obstacles
* Can get trapped in suboptimal patterns

---

## Why This Matters

This agent serves as a baseline.

It helps answer:

How far can pure logic take you before learning becomes necessary?

It also highlights:

* The ceiling of deterministic systems
* The need for adaptive models
* The gap between reaction and intelligence

---

## Final Thought

The rule-based agent is reliable, fast, and simple.

But it plays the game like someone who only reacts —
never predicts, never experiments, and never improves.

And that is exactly where learning-based systems take over.
