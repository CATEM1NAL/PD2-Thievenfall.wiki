# Dodge
Reworked. Instead of being RNG where your dodge value is the chance you succeed, dodge is now deterministic - when you get shot, your current dodge value is added to a stack. When the dodge stack goes over **100**, it removes **100** from the stack and you successfully dodge. For each successful dodge you gain a stack of **entropy**, reducing your next dodge value by **10%**. Entropy resets upon taking damage.

Example:
- You have **50** dodge.
- First shot: **+50** is added to the dodge stack (**50** total). You take damage.
- Second shot: **+50** is added to the dodge stack (**100** total). You dodge, gain a stack of entropy, and the dodge stack is reduced by **100** (**0** total).
- Third shot: The entropy stack reduces your dodge by **10%**, so you only gain **+45** dodge (**45** total). You take damage and the entropy stack resets.
- Fourth shot: **+50** is added to the dodge stack (**95** total). You take damage.
- Fifth shot: **+50** is added to the dodge stack (**145** total). You dodge, gain a stack of entropy, and the dodge stack is reduced by **100** (**45** total).
- Sixth shot: Dodge is reduced again, so **+45** (**90** total). You take damage and entropy resets.

This system guarantees that dodge will be useful and scales down higher dodge values so you don't become invincible. As a quick example for how entropy scales, with **90** dodge the initial shots taken go like this:

1. **+90**, **90** on stack. Take damage.
2. **+90**, **180** on stack. Dodge and gain entropy (**1** total), stack reduced to **80**.
3. **+81**, **161** on stack. Dodge and gain entropy (**2** total), stack reduced to **61**.
4. **+72**, **133** on stack. Dodge and gain entropy (**3** total), stack reduced to **33**.
5. **+63**, **96** on stack. Take damage, entropy resets.

# Two-Piece Suit
Deleted from the game to give some breathing room to the rest of the armours.

# Lightweight Ballistic Vest
The new default armour, functions like **Two-Piece Suit** with **0** dodge. Recovery speed is **1** second (0.5s + suppression).

# Ballistic Vest
Serves a similar role to vanilla LBV, offering **40** armour with **-10** dodge. Recovery speed is **2** seconds (1.5s + suppression).

# Heavy Ballistic Vest
Gives **60** armour with **-20** dodge, being the absolute best of the ballistic vests when combined with armour skills at the cost of **3** seconds of recovery (2.5s + suppression).

# Flak Jacket
Not much different from vanilla with **80** armour and **-35** dodge, the standout feature of the new Flak is its fixed **4.5** second recovery, unaffected by suppression. As long as you don't take damage, the recovery time will not be extended.

# Combined Tactical Vest
Renamed to **Tactical Vest**. Grants **100** armour and **-50** dodge with a fixed **6** second recovery time, unaffected by suppression.

# Improved Combined Tactical Vest
Renamed to **Advanced Tactical Vest**. Requires **Iron Man** from tier 2 of Enforcer's **Tank** tree, and grants **120** armour with **-100** dodge and a fixed **7.5** second recovery time. Making the most of this armour requires combination with other skills.