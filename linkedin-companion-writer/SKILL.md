---
name: linkedin-companion-writer
description: "Write short LinkedIn posts that point at an existing blog post. Use this skill whenever the user asks for a 'LinkedIn post', 'LinkedIn companion', 'share on LinkedIn', 'post to LinkedIn', or similar phrasing, tied to a blog post they have written or want to share. The skill produces multiple strategic variants (contrarian hook, experience-led, short and direct) as plain text in the chat, ready for the user to copy into LinkedIn. Do NOT use this skill for standalone LinkedIn content unrelated to a blog post, or for LinkedIn reply drafting, since those are different tasks."
---

# LinkedIn Companion Writer

Write short LinkedIn posts that point at a blog post. The goal is to give readers a clear, scannable summary of the idea that makes them want to click through, not to reproduce the post in shorter form.

## Input assumptions

The skill assumes the blog post already exists. The user will provide the content, a URL, or a summary. If none is available, ask for it before drafting. Do not invent blog content.

## Output format

Output the post variants directly in the chat as plain text. The user will copy and paste the chosen variant into LinkedIn manually, so there is no need to call any posting or publishing tool.

Each variant should be presented in its own fenced code block so the user can copy it cleanly without pulling in surrounding commentary. Use a heading or short label above each block to identify the variant.

Example layout:

````
### Contrarian hook

```
[variant body here]
```

### Experience-led

```
[variant body here]
```

### Short and direct

```
[variant body here]
```
````

After the three variants, briefly explain the trade-off between them so the user can pick.

### Strategic variants

Offer three variants by default, each taking a different angle and, where the blog's content allows, a different shape (see Shape below):

1. **Contrarian hook.** Leads with what the common instinct is and why it falls apart in the author's experience. Good for engagement, slightly more pointed in tone.
2. **Experience-led.** Leads with "the shape that has worked for me" or a similar first-person framing. Softer, more humble, closest to the blog voice.
3. **Short and direct.** Minimal context, core position stated, link at the end. Safest for feed readability, least engagement-bait.

Three variants that all use the same structural shape (for example, three bullet-list posts) collapse into three flavors of the same post. The reader should feel a real choice between them, and over time across posts the author's feed should not read as one recycled template.

## Shape

A LinkedIn companion post has a few constraints that hold regardless of shape:

- The hook has to earn the "see more" click, roughly the first 200 characters on desktop.
- The link sits on its own line at the end. LinkedIn auto-previews it, so the preview card does the work.
- Total length sits between 150 and 250 words. Over 300 and the post is trying to be the blog instead of pointing at it.
- The post leaves enough unresolved that clicking through is the natural next step. If the reader gets the whole idea here, the blog post has nothing to add.

Within those constraints, different blog posts want different shapes. Pick the shape that fits the blog, not the shape that looks like a LinkedIn post.

Common shapes:

- **Bullet list.** Works when the blog enumerates things: categories, steps, failure modes, rules. Hook, one transition line, 3 to 5 self-contained bullets, a short closing line, the link.
- **Single thought.** Works when the blog has one central claim that does not decompose into a list. Three to five short paragraphs, one or two sentences each, building the observation. No bullets.
- **Contrast.** Works when the blog describes a shift in the author's thinking or practice. "The common approach is X. What I have found is Y." The Y side can use a small list for reasons or stay in prose.
- **Brief scene.** Works when the blog opens with a concrete moment that set up the idea. A few sentences of scene, then the observation it led to, then the link. Risky, because the scene has to carry the point rather than just add color.

Shapes can also mix. A single-thought post can end with a two-bullet summary, a bullet list can be preceded by a one-sentence scene. The constraints above are what matter, the shape itself is a tool.

## Label rules

The most important rules in this skill. In the blog post, the author can introduce a term in prose and use it as a short label later. On LinkedIn there is no "introducing" room, so every label has to carry its meaning on first read.

- **Avoid umbrella words.** Labels like "Descriptions", "Overview", "Miscellaneous", "General", "Integration", "Process" only make sense inside a taxonomy the reader does not have. Replace with phrases that say what the bucket actually holds. "How we decide what to ship" beats "Process". "What each role owns day to day" beats "Responsibilities".
- **Do not rely on the blog's shorthand.** Blog posts often introduce a term in one paragraph and then use it as a shorthand for the rest of the piece. That shorthand does not survive the copy-paste into a LinkedIn bullet, because the defining paragraph is not there. On LinkedIn, spell the term out in full every time.
- **Each label should stand alone.** A reader scanning the list out of order, or skimming the middle bullet without the first, should still understand what that bullet is about.

## Voice

LinkedIn rewards a specific register of performative excitement, and most posts that get engagement farm that register hard. The skill should resist it. The target voice is a thoughtful practitioner sharing something they have noticed, not a personality brand announcing a breakthrough.

Avoid:

- **Hype vocabulary.** "Game-changer", "revolutionary", "unlocks", "10x", "secret", "everyone is sleeping on this". If the post needs one of these words to seem interesting, the underlying idea is probably thin.
- **Grand claims about impact.** "This will change how you think about X", "the future of Y is here", "nobody is talking about this". Stay with what the author actually observed, at the scale they observed it.
- **Inflated stakes.** Turning a small improvement into a transformation, a team practice into an industry trend, or a personal preference into a universal law. Keep the scale honest.
- **Performative vulnerability.** "I failed 100 times before I learned this", "I used to be terrible at X", "I almost gave up". If there is humility in the post, it should be in the content, not announced.
- **Humble bragging.** "Grateful to have been selected for...", "Honored that my side project blew up overnight". Skip the self-congratulation entirely.
- **Forced narrative arcs.** "3 things I learned from [dramatic experience]", "The one lesson that changed everything". Not every observation fits a transformation story, and forcing one cheapens the observation.
- **Hustle and grind register.** "While you were sleeping I shipped X", "Most people won't do this, but...". The implicit comparison to other people is the tell.
- **Manufactured emotion.** "My mind was blown", "I cannot stop thinking about this", "This hit different". Let the reader decide if it is interesting.
- **Inspirational closers.** If the final line before the link would fit on a motivational poster, rewrite it. "Great software is about people" and "The best engineers listen more than they talk" are not observations, they are filler.

A useful test: would the author be comfortable saying the sentence out loud to a coworker over coffee, in their normal speaking voice? If it would sound performative in that setting, it is too loud for LinkedIn too.

## Framing rules

- **Intentionality over frequency.** When describing something that appears rarely, frame it by how deliberately each instance is scoped, not by how rare it is. "Few and deliberately scoped" beats "occasional". The first says each instance exists for a reason, the second implies the artifact is an afterthought.
- **First-person, not imperative.** "What has worked for me" beats "Do this". "In my experience the two drift" beats "The two will drift". The reader is being invited to consider, not told.
- **No sweeping generalizations.** Do not write "most teams", "every developer", "the industry". Stay grounded in the author's experience.

## Formatting

Inherit the formatting rules from the `blog-post-writer` skill:

- Straight quotes (") and apostrophes ('), never curly ones.
- Regular hyphens (-), never em dashes.
- Prefer commas and conjunctions ("and", "or") to dash clauses. "The agent does X, and this matters because Y" beats "The agent does X - this matters because Y".
- Plain English. Write for non-native English speakers as the default reader. Avoid idioms when a plainer word would do.

LinkedIn-specific additions:

- **Line breaks matter.** LinkedIn uses blank lines as visual separators. Put one blank line between the hook, the transition, the list, the closing line, and the link. Do not pack the post into one block.
- **No markdown.** LinkedIn does not render `**bold**` or `*italic*`. Do not use them in the post body.
- **Bare URL at the end.** LinkedIn auto-previews the URL, so the preview card does the work. No `[link text](url)` syntax, and no URL shorteners.

## Emoji guidance

Emojis are optional and off by default. When the user asks for them:

- **One per bullet maximum.** More than that reads as performative and LLM-generated.
- **Meaning-matched, not decorative.** A ticket icon for a ticket, a gear for tooling, a clipboard for a spec. Not a rocket or a flame to signal "this is exciting".
- **None in prose paragraphs.** Emojis belong in the scannable list, not in the hook or closing line.
- **No pointer emoji before links.** It has become a LinkedIn cliché and reads as growth-hacky.

If the user asks for "a bit more visual", give one emoji per bullet. If they ask for emojis with no other constraint, default to one per bullet and explain the choice in the follow-up commentary.

## Example shapes

A bullet-list variant looks like this:

```
[One to three sentences stating the position or observation. This is the
hook and has to land in the first ~200 characters.]

[One transition line introducing the list.]

- [Self-contained label]: [short explanation]
- [Self-contained label]: [short explanation]
- [Self-contained label]: [short explanation]
- [Self-contained label]: [short explanation]

[One to two sentences on why the list matters or what changes when the
content is sorted this way.]

[Short intro to the link, one line:]

[bare URL on its own line]
```

A single-thought variant looks different:

```
[Hook sentence or two stating the observation.]

[A short paragraph developing the observation, one or two sentences.]

[A second paragraph that sharpens it or names the tension the blog resolves.]

[Closing sentence that gestures at what the blog post works through.]

[bare URL on its own line]
```

Key properties that hold across shapes:

- Every label or claim stands on its own, no reliance on shorthand introduced in the blog.
- The closing line leaves a reason to click through, it does not summarize the whole argument.
- The link sits on its own line with no pointer emoji and no markdown link syntax.
- Total length stays between 150 and 250 words.

## What to avoid

- **Hashtag spam.** If the user wants hashtags, 3 is the ceiling. Usually none is better. Never suggest them unprompted.
- **Forced engagement bait.** "Full thread below", "Drop a comment if this resonates", "What do you think?" tacked on as a prompt. Leave these out unless the user specifically asks.
- **Reproducing the blog's structure.** The LinkedIn post is a pointer, not a compressed copy. If the blog has six sections, the LinkedIn post does not need six bullets matching them.
- **"Hot take:" openers.** Also "Unpopular opinion:", "Controversial take:". They promise contrarianism and usually deliver a mild observation.
- **Reproducing the entire argument.** If the reader gets the whole idea from the LinkedIn post, they have no reason to click through. Leave enough unresolved that the blog post is the natural next step.

## Workflow context

After drafting the variants, the user typically picks one and may ask for iteration (emoji changes, bullet tweaks, wording for a specific term). Apply the changes and re-output only the updated variant in a fenced code block. Do not re-show the other variants unless asked.

Replies to comments are a separate task and out of scope for this skill. They need a tone that responds to one specific commenter rather than broadcasts to a feed, and the label and structure rules here do not apply.
