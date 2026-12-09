---
name: clarify-intent
description: Use when someone says an experience feels off but struggles to describe the mismatch, or can recognize the output they want more easily than specify it. Clarify intent by showing an example or prototype, getting feedback, and improving it over successive rounds.
---

# Clarify intent

The outcome is a user-confirmed account of what should happen, in which situations, and why. Work in conversation. Each proposed example gives the user something specific to accept, correct, or reject.

## First turn — make the uncertainty visible

1. Anchor on a moment the user described or a sample they supplied. If you lack enough context to sketch even one example, ask for the last time the issue came up.
2. Put your interpretation into plain words. Identify what the user noticed. Phrase your inference about what they wanted and why as a guess. Leave technical causes open unless verified.
3. Show one small example in the medium of the intended output. For behavior, show the resulting screen, response, or working interaction. Use a sentence of setup only when the output needs context. Pair the sample with a tentative claim about which detail might help and why. For writing, show the actual passage. Mark invented details as illustrative.
4. Ask one question about the example that would distinguish agreement from a correction. End the turn and wait.

## Each round — show the improved version and get feedback

Keep one working example or prototype across rounds so the user can see what changed. Use the smallest form that lets them judge the quality in question. For wording, show revised copy. For an interaction whose timing or feel matters, let them try a working slice.

Apply the feedback to the example itself. Show the revised version, briefly state what you understood and why you changed it, then ask about the part they can now judge. Wait for their reaction before revising again. When the direction fits but the execution still feels off, keep the agreed direction and improve the specific detail they reacted to.

### Choose the next revision

- **If corrected**, say what you now understand and why it matters. Drop the rejected assumption, preserve earlier confirmed details, and replay the same example with the correction visible.
- **If the user adds a case**, show the expected result for that input alongside the original. If two wishes conflict in that case, ask which outcome they would want there.
- **If the user is still unsure**, change the example. Show two plausible outputs for the same input, varying only the unresolved detail. Invite them to combine or reject both.
- **If the example fits**, reuse this version in the final readback. First check whether it covers the other situations the user raised. Bring forward only questions whose answers would change the result.

## Record the intent as it changes

Maintain a short Markdown decision record in the task's existing spec or state file. If there is no suitable document, use an intent.md beside the task's deliverables in an authorized workspace. Share its path. Update it after substantive feedback and at confirmation.

Give each decision a stable ID. Record the situation, intended output, why it helps, and the evidence behind that reading: the sample shown and the user's actual words or a faithful attributed paraphrase. Preserve enough of the sample to reconstruct what the user saw. Distinguish the user's stated reason from an agent inference. Mark each decision proposed, confirmed, or superseded. When feedback changes a decision, retain the old entry and link its replacement. Keep unresolved details visible.

For example, the seller's correction supports tracking every opened row. It does not establish that the label must say “Viewed.” Record the first as user feedback and the label as a proposed treatment until the user judges the revised sample.

## Finish — confirm the whole picture

Read back the problem in the user's terms, their reason for changing it, and the expected result for each distinct input or situation they raised. Include the agreed example. Identify any consequential assumption still open. A short paragraph usually suffices. Use a case table when several outcomes differ.

Ask whether that account captures what they meant. A correction starts another revision. Finish when the user confirms that the latest example delivers the intended result and the account captures why it works across the cases they raised. Count feedback that already confirms both. If the user stops early, label the understanding provisional. Carry the confirmed account into implementation or intent-to-evals when the user requested that work.

## Worked example — a correction changes the purpose

**User:** “When I go back to the seller list, something feels off.”

**Agent:** “Here’s one possible list after you return from Mehta Tools.”

```text
Pune sellers
  Ajay Supply
› Mehta Tools    Last opened
  R K Industrial
```

“I’m guessing the ‘Last opened’ marker would help you find your place again. Is finding your place the part that feels off?”

**User:** “I know where I was. I forget which sellers I’ve already opened.”

**Agent:** “Here’s the same list with that change.”

```text
Pune sellers
  Ajay Supply      Viewed
  Mehta Tools      Viewed
  R K Industrial
```

“I’m assuming you want to choose whom to check next. Marking each seller you’ve opened leaves R K Industrial easy to spot. Can you tell at a glance which seller you’d open next?”

Wait for the user to judge the revised output. Their correction established the purpose. The wording and visual treatment remain open.
