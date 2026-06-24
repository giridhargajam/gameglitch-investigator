# 💭 Reflection: Game Glitch Investigator

Answer each question in 3 to 5 sentences. Be specific and honest about what actually happened while you worked. This is about your process, not trying to sound perfect.

## 1. What was broken when you started?

- What did the game look like the first time you ran it?
- List at least two concrete bugs you noticed at the start
  (for example: "the hints were backwards").

When I first ran the game it was basically unplayable — I couldn't win no
matter what I guessed. Two bugs stood out right away. The hints pointed the
wrong direction: when my guess was too high it told me to "Go HIGHER," which
just sent me further from the answer. And the difficulty levels were off —
"Hard" actually had a smaller number range than "Normal," so it was easier
instead of harder. On top of that, the secret number seemed to behave
strangely between guesses, which made it impossible to land a win.

**Bug Reproduction Log**

Document at least 3 bugs you found. Add rows as needed.

| Input | Expected Behavior | Actual Behavior | Console Output / Error |
|-------|-------------------|-----------------|------------------------|
| Select "Hard" difficulty | Range wider than Normal | Range was 1–50, smaller than Normal's 1–100 | (no error — logic bug) |
| Fresh game on Easy | "Attempts left: 6" | Showed "Attempts left: 5" | (no error — off-by-one) |
| Win, then click "New Game" | Game restarts cleanly | Frozen on "You already won" | (no error — st.stop() fired) |
| Guess higher than the secret | Hint: "Go LOWER" | Hint: "Go HIGHER" | (no error — inverted text) |

---

## 2. How did you use AI as a teammate?

- Which AI tools did you use on this project (for example: ChatGPT, Gemini, Copilot)?
- Give one example of an AI suggestion that was correct (including what the AI suggested and how you verified the result).
- Give one example of an AI suggestion that was incorrect or misleading (including what the AI suggested and how you verified the result).

I used Claude as my main AI tool on this project. It was most helpful for
solving the errors — when I got stuck, it walked me through what each buggy
function was actually doing and why it broke, instead of just dumping an
answer. A good example of a correct suggestion was moving the game logic into
`logic_utils.py` and having `check_guess` return a plain string like "Win"
instead of a tuple. I verified that one by running the tests, and all three
passed. One suggestion that was a bit misleading: while fixing the hints, the
AI changed the wording on its own before I asked it to. It did point out
afterward that it had flipped the text, so I went back, read the original and
the change, confirmed the new direction was actually correct, and kept it —
but it reminded me not to just trust an AI edit without checking it myself.

---

## 3. Debugging and testing your fixes

- How did you decide whether a bug was really fixed?
- Describe at least one test you ran (manual or using pytest)
  and what it showed you about your code.
- Did AI help you design or understand any tests? How?

I decided a bug was really fixed when the tests passed — guessing in the app
alone wasn't enough proof. The main test I ran was `pytest` on
`tests/test_game_logic.py`, which checks `check_guess`: that (50, 50) returns
"Win", (60, 50) returns "Too High", and (40, 50) returns "Too Low". Before I
moved the logic into `logic_utils.py` the tests couldn't even import the
function, so they errored out; after the refactor all three passed. That
showed me my `check_guess` was returning the right outcome for each case.
The AI helped me understand what the tests were actually checking and why my
function's return value (a tuple) didn't match what the test expected (a
string).

---

## 4. What did you learn about Streamlit and state?

- How would you explain Streamlit "reruns" and session state to a friend who has never used Streamlit?

The way I'd explain it to a friend: every time you click a button or type
something in a Streamlit app, it re-runs the whole script from the top, like
refreshing a page. That means any normal variable gets reset every time, so
the game would "forget" the secret number on each click. To get around that,
Streamlit gives you `st.session_state`, which is like a backpack the app
carries between reruns — it remembers things like the secret number, the
score, how many attempts you've made, and whether you've won or lost. That's
exactly where the "secret keeps changing" bug came from: the secret has to be
stored in session_state so it survives the reruns instead of being picked
fresh each time.

---

## 5. Looking ahead: your developer habits

- What is one habit or strategy from this project that you want to reuse in future labs or projects?
  - This could be a testing habit, a prompting strategy, or a way you used Git.
- What is one thing you would do differently next time you work with AI on a coding task?
- In one or two sentences, describe how this project changed the way you think about AI generated code.

The habit I want to keep is getting better at finding and fixing errors —
reading the code carefully, figuring out what each function is supposed to do,
and tracking down where the actual behavior goes wrong instead of guessing.
Next time I work with AI on a coding task, I'd verify each change as I go
rather than trusting it, since the AI once edited the hint text without me
asking. Overall this project made me realize AI-generated code can look
finished and confident while still being full of bugs, so I should always test
it and understand it before I rely on it.
