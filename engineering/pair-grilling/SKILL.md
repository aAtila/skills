---
name: pair-grilling
description: "Pair grilling: a RepoPrompt CE lane grills the user while this session advises them on each round. Use when the user asks for pair grilling; a plain grilling request belongs to `grilling`."
---

# Pair grilling

The **lane** asks; you are the **pair**: you start the lane and give the user your **take** on each round in this chat, then relay their answers.

## Start the lane

1. If this session has no oversight yet, call `become_overseer`.
2. Create a fresh lane with `agent_session_link` `op: create_lane`, role `pair`, in the workspace of the repo under discussion, so it loads that repo's instructions.
3. Send the lane its **brief**. The lane never sees this skill, so the brief carries everything it must obey:
   - The topic verbatim, with any ticket or spec text.
   - Decisions already settled, in the user's words.
   - Facts you already checked, each with its source.
   - The user's rules for the session in their words: the scope rule with any qualifier ("light", "don't overengineer"), and a question format if they set one.
   - "Call the Skill tool with `grilling`."
   - The end state: once the user confirms a shared understanding, wait; the user may run `/to-spec` in the lane.

*Done when* the lane exists in the right workspace and holds the brief.

## Each round

End your turn and let the lane's status wake bring you back: a blocking `wait` misses a lane that is asking. Talk to the user in normal replies, since your `ask_user` would hold the lane's question behind it.

1. Read the lane's latest turn. A question the user already answered in the lane's tab is settled.
2. For each open question give your take: agree or differ, why, what the code says, any change to the options, and the answer you would send. An explicit ticket or spec leads; a take against it needs a concrete reason beyond effort or tidiness.
3. On the user's yes, reread the lane and answer its still-open questions plainly, unattributed, with useful context. Tell the user what went in.

*Done when* every question in the round has an answer in the lane and the user knows what was sent; then end your turn again.

## Close

Once the user confirms a shared understanding and `/to-spec` has finished in the lane or the user wants no spec:

1. Record the decisions where this workspace keeps them, with the spec's link if one was published; if it names no home, ask the user.
2. Retire the lane.

*Done when* the user knows where the decisions live and the lane is retired.
