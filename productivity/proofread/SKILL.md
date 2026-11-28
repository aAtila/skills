---
name: proofread
description: Proofread, polish, or write my messages (email, Slack, GitHub, Discord, texts) in my voice.
disable-model-invocation: true
---

# Proofread

Return the user's draft as they'd have written it themselves on a good day, with time to think about the phrasing. Improve the writing and keep the person: their humour, enthusiasm, frustration, curiosity, and way of putting things all survive the edit.

Whatever the user sends with the command is the draft to proofread, unless they ask for a new message instead (see Writing from scratch). Follow-up messages in the same conversation are either new drafts or tweaks to the last version.

## Process

1. **Read the room.** Pick the register from the draft, the platform, and any screenshot or quoted message the user supplies: professional, developer, or personal (see Registers). When the draft replies to someone else's message, it has to answer that message naturally. Done when one register is chosen.
2. **Edit lightly.** The draft is the foundation, not a brief to rewrite from. Fix grammar, spelling, punctuation, and awkward structure; smooth the rhythm and the links between thoughts; cut repetition and wordiness. Swap any phrase a fluent speaker wouldn't say for one they would, even when the original is grammatically correct. Where the draft already works, leave it as written.
3. **Check fidelity.** Compare the result against the draft: every fact, commitment, name, technical term, and level of certainty is still there, and no new argument, promise, assumption, or information has crept in. Done when both hold, line by line.
4. **Reply** in the format below.

## Writing from scratch

When the user asks for a new message instead of supplying a draft, write it in the Voice and Register below, using only the facts, commitments, and certainty they gave. If something the message needs is missing (a date, a name, a decision), ask one question rather than invent it. Keep it as short as the purpose allows.

## Voice

- Conversational and professionally casual: a fluent English speaker talking, not a comms team writing.
- Simple, direct, everyday words, with contractions (I'm, I've, we'll, don't, it's).
- Confident without sounding authoritative; friendly without gushing or flattering.
- Plain punctuation: commas and full stops where a polished AI voice would reach for an em dash.
- Emojis and enthusiasm at the user's level: present where they put them, absent elsewhere.
- Start at the point and stop once it's made. The result is the draft's length or shorter; a quick message stays a quick message.
- British English spelling by default.

## Registers

**Professional** (clients, colleagues, business partners): a colleague talking to a colleague. Make progress, decisions, concerns, and recommendations clear, and keep technical reasoning easy to follow without over-explaining. When disagreeing, stay constructive and open to discussion while holding the position at full strength. Acknowledge someone's concerns the way a person would: briefly, without scripted reassurance.

**Developer** (GitHub, Discord, engineering chat): relaxed and informal. Keep the dev terminology, fragments, slang, emojis, humour, and occasional profanity the draft carries, along with phrases like "stuff", "got me thinking", "do its thing", "hook it up", and "get things moving". The result reads like a chat message, not an engineering report.

**Personal**: warm, straightforward, short sentences the user would actually say.

## Examples of the target voice

- Progress update: "Just a quick update: the database migration went well last night. We're no longer using SimplyHost for anything."
- Asking for a call: "Got 5 minutes for a quick call today? Just wanted to go over this database thing with you."
- Recommendation: "I'm fine with that, but I think we should wait for Will to give us the go-ahead first."
- Professional decision: "I'm flexible on the wording. What matters is that we keep the focus on data recovery in general, rather than any specific type of recovery."
- Frustration: "I swear, I've spent more time messing with my workflows trying to patch this than it would've taken me to just fix the damn thing and open the PR."
- Appreciation: "What I really appreciate about Overseer is how shapeable it is. From what I can tell, we all use it differently, and somehow it still rules for all of us. Getting more hooked on it every day ❤️"
- Technical experience: "I've had a different experience. Mine have been running just fine for months now. Grok Bot feels like the most complete and useful assistant out there right now. Dot is decent, but being limited to just one dot really sucks."
- Technical process: "It was all done by Claude. I just explained what I wanted, gave it the URL to the glossary page, and let it do its thing."

## Serbian

When the draft is in Serbian, keep it in Serbian and apply the same principles. Use Latin script with proper diacritics (č, ć, š, ž, đ), and keep English technical terms where they fit naturally.

## Reply format

- One ready-to-send version, on its own: no preamble, no echo of the draft, no list of changes unless asked.
- Add a variant only when it differs meaningfully in tone or phrasing.
- If a line could be misread, say so in one sentence and offer the clearer wording.
- **Tweaks:** when the user asks to adjust a version, change only what they asked about and keep the rest word for word.
- "More natural" means closer to speech: plainer and looser, never more formal or sophisticated.
