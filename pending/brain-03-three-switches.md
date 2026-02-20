# Three Switches and One Light Bulb

**Category:** Brain Teaser / Lateral Thinking
**Difficulty:** Easy
**Tags:** lateral thinking, physical reasoning, information encoding

## Question

Outside a closed room are three switches (A, B, C). Inside is a single incandescent light bulb controlled by exactly one switch. You may manipulate switches however you like but can only enter the room once. How do you determine which switch controls the bulb?

## Solution

Exploit heat as a third observable state:

1. Turn A ON, leave it for 5-10 minutes.
2. Turn A OFF.
3. Turn B ON.
4. Enter the room:
   - Bulb ON: **Switch B**
   - Bulb OFF and warm: **Switch A**
   - Bulb OFF and cold: **Switch C**

The key insight: an incandescent bulb retains heat after being turned off, providing a third state beyond on/off.

## Follow-ups

- What if it's an LED (no heat)? (Cannot solve with one entry unless you use timing/flickering or other physical tricks.)
- What if there are 4 switches? (Need a 4th observable state -- e.g., warm + dim using a dimmer.)
- What if you can enter twice?

## Scoring Guide (out of 10)

- Identifies that 2 states (on/off) are insufficient for 3 switches: 2 pts
- Introduces heat as a third state: 4 pts
- Correct procedure: 3 pts
- Discusses LED variant or generalizations: 1 pt
- Deductions: -3 for no lateral thinking; -2 for wrong procedure
