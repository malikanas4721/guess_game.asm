# Number Guessing Game

A retro number guessing game written in x86 assembly language for **EMU8086**. Features a colorful box-drawing UI, three difficulty levels, and persistent scoring across rounds.

## Gameplay

- The computer picks a random number between **1 and 50**
- You guess the number within the allowed attempts
- Hints: **"TOO HIGH!"** or **"TOO LOW!"** after each wrong guess
- Score is awarded based on remaining attempts
- Play again to keep building your total score

## Difficulty Levels

| Level | Range | Attempts |
|-------|-------|----------|
| Easy (E)   | 1–50 | 10 |
| Medium (M) | 1–50 | 7  |
| Hard (H)   | 1–50 | 5  |

## Features

- Retro box-drawing UI with colored borders and diamond decorations
- Direct video-memory writing for fast screen rendering
- Multi-digit number input with backspace support
- Pseudo-random number generation via system timer tick
- Persistent total score across multiple rounds
- How-to-Play screen with instructions
- No screen redraw between guesses (fast gameplay)

## How to Run

1. Open **EMU8086**
2. Load `guess_game.asm`
3. Assemble and run (**F5**)
4. Navigate menus with **1**, **2**, **3**
5. Select difficulty with **E**, **M**, **H**
6. Type a number and press **Enter** to guess
7. Press **Y** / **N** when asked to play again

## Screens

- **Main Menu** — Start Game, How to Play, Exit
- **How to Play** — Brief game rules
- **Difficulty Select** — Easy / Medium / Hard
- **Game Screen** — Shows range, attempts remaining, score, round number
- **Victory / Game Over** — Stats and play-again prompt

## Controls

| Key | Action |
|-----|--------|
| `1` | Start game / Play again |
| `2` | How to Play |
| `3` | Exit |
| `E` | Easy difficulty |
| `M` | Medium difficulty |
| `H` | Hard difficulty |
| `0–9` | Enter a guess |
| `Enter` | Confirm guess |
| `Y` | Yes, play again |
| `N` | No, return to menu |

## Technical Details

- **Assembler:** EMU8086 (MASM syntax)
- **Memory model:** SMALL
- **Video mode:** 80×25 text (BIOS INT 10h)
- **Keyboard input:** BIOS INT 16h / DOS INT 21h
- **Random source:** System timer tick (INT 1Ah)
- **Screen output:** Direct writes to segment `0B800h`
- **Code size:** ~538 lines
