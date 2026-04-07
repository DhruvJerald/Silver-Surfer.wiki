## Def: A deterministic, speed-aware decision system that selects the safest lane based on obstacle proximity using heuristic evaluation.
SEE THE MODEL PERFORM https://youtu.be/lBYoaGUBwL4 terribly sorry of bad recording and quality game is TOTALLY not like this

🔹 Overview: IT is rule based that is

1.  It does NOT learn
2.  It follows hand-crafted logic

Its goal:

Stay alive as long as possible by choosing the safest lane.

🔹 Core Idea

At every frame:

Look at obstacles in all 3 lanes
Measure how far they are
Decide:
* Stay
* Move up
* Move down

model looks at immediate present and dosent have any lookahead

Lane 0 (Top):               |----🚧---------|
Lane 1 (Mid):   ---->player |--🚧-----------|
Lane 2 (Bot):               |-------🚧------|

Player is in Lane 1

the logic it follows is 
Top:  200  ❌ danger(not as bad)
Mid:  100  ❌ danger
Bot:  500  ✅ safest(relative to other 2 lanes)

full visual flow 
Step 1: Measure distances
        ↓
[300, 100, 500]

Step 2: Apply lookahead
        ↓
[300, 100, 400]

Step 3: Check danger
        ↓
Current lane = 100 ❌

Step 4: Find best lane
        ↓
Lane 2 (400) ✅

Step 5: Safety check
        ↓
400 > safe threshold ✅

Step 6: MOVE DOWN