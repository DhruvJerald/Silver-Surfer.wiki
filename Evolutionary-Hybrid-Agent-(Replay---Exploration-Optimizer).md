## Def:A hybrid learning system that incrementally improves gameplay by replaying the best run and strategically exploring near failure points.

🔹 Core Idea 

Instead of learning from rewards like DQN:
DEMO:https://youtu.be/duKS_wdlYZY


1. Save the best run
2. Replay it exactly
3. Try small changes near where it failed(10-15 frame prior to death frames)
4. Keep improvements

Importantly only explores near failure so doesn't unnecessarily explore maximizing survival

           +------------------+
           |   Best Run       |
           | (Saved Actions)  |
           +------------------+
                    ↓
     +----------------------------+
     |        Hybrid Agent        |
     |                            |
     | Replay | Explore | RuleBot |
     +----------------------------+
                    ↓
                Action
                    ↓
                 Game


Episode Start
     ↓
Replay Best Run
     ↓
Near Death Frame
     ↓
Try New Action
     ↓
Continue with RuleBot
     ↓
Did score improve?
     ↓
YES → Save as new best
NO  → Discard