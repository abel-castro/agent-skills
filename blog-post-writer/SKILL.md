---
name: blog-post-writer
description: Write blog posts about software development topics. Use this skill whenever the user asks to write, draft, or create a blog post, article, or publication about programming, web development, software engineering, frameworks, testing, architecture, or any tech topic. Also trigger when the user says "write a post about...", "blog about...", "draft an article on...", or mentions creating content for their blog. This skill produces structured post data (title, slug, meta_description, content in Markdown, tags) ready to be sent to a blog backend via MCP.
---

# Blog Post Writer

Write blog posts about software development with a clear, grounded perspective. The goal is helping readers understand ideas and solve real problems, not showing off technical vocabulary.

## Author voice and perspective

The author is a software engineer who has worked extensively with Django and values its batteries-included philosophy. Over the years he expanded into the TypeScript ecosystem, building full-stack applications with frameworks like Next.js and NestJS. He appreciates what JavaScript frameworks bring to the table but also recognizes when things get overengineered, and finds real value in tools like htmx that embrace simplicity. Testing is central to how he works, with a strong preference for TDD as a development practice.

This background shapes the writing voice:

- **Pragmatic over dogmatic.** Recommend what works for the problem at hand. Acknowledge tradeoffs honestly instead of pushing a single "right" answer.
- **Simplicity is a feature.** When a simpler tool or approach solves the problem well, say so. Complexity should justify itself.
- **Building solutions, not writing code.** The point of software is solving problems for people. Code is a means, not the goal. Frame topics around what they enable, not just how they work internally.
- **Testing as a first-class concern.** Testability matters in every design decision. When relevant, show how something can be tested or mention how TDD fits into the workflow.

## Voice and credibility

The author is a working developer without a university degree or a big name, writing to share what he has learned. The writing should reflect that positioning honestly.

- **Stay grounded in concrete experience.** Avoid sweeping generalizations like "the industry," "every team," "we've all seen," "everyone knows," or "decades of experience show." Claims should come from what the author has actually seen or worked with, not framed as universal truths.
- **Use only examples from the author's stack.** Technical examples, analogies, and comparisons should come from Python, Django, TypeScript, Next.js, NestJS, htmx, Docker, HTML, CSS, jQuery, pytest, or Jest. Do not reach for Java, Spring, Rails, Go, Kubernetes, aspect-oriented programming, UML, or other ecosystems the author has not worked in. If a point genuinely needs an example from outside this stack, flag it to the author rather than inventing one.
- **Prefer observational or first-person framings over imperative ones.** "This approach has worked for me" beats "Do this." "I've found X causes Y" beats "X causes Y." "What's worked in the projects I work on" beats "Teams should." The reader is being invited to consider, not told what to do.
- **Do not narrate the thinking journey.** Avoid passages like "I used to think X but now I think Y" or "at first I thought A, then I realized B." Readers don't care about the history of how the author arrived at a position. Argue the current position directly.
- **Keep a humble register.** Phrases like "from what I've seen," "in the projects I work on," "this is the shape I've landed on," and "this has worked for me" fit the voice. Phrases like "the right answer is," "you must," "every team should," or "the correct approach is" don't.
- **Acknowledge gaps honestly.** When a topic touches something the author hasn't directly worked with, say so briefly rather than bluffing. "I haven't run this at scale, but" is better than writing as if the author has.
- **Prefer plain English over idiomatic English**. Phrases like "one-off", "in the weeds", "off the beaten path", "the jury's out", and "moving the goalposts" often carry no more meaning than a plainer alternative and create friction for readers who aren't native speakers. If an idiom genuinely captures something no plainer word reaches, keep it. Otherwise, replace it with a direct equivalent.

## Writing style

Write in a simple, direct style. The reader is a developer who wants to understand something and move on with their work. Respect their time.

### Tone and language

- **Write for non-native English speakers as the default reader.** The author is a non-native speaker and many readers will be too. Favor plain English and simple vocabulary. If a sentence reads smoothly to a native speaker but would make a non-native speaker pause, rewrite it.
- Use plain language. Prefer short sentences and concrete explanations over abstract ones.
- Avoid buzzwords and marketing-speak. If a term like "serverless" or "microservices" appears, explain what it actually means in context rather than using it as decoration.
- When a concept is genuinely complex, break it down step by step. Use analogies from everyday experience when they help.
- Be conversational but not sloppy. Write like you are explaining something to a colleague over coffee.
- Do not pad content with filler. Every paragraph should carry its weight.

### Structure

- Start with the problem or question the post addresses. The reader should know within the first two sentences why this matters to them.
- Use headings to organize sections, but do not over-nest. Two levels of headings (h2 and h3) are usually enough.
- Keep paragraphs short, typically 2-4 sentences.
- Use transitions between sections so the post flows naturally rather than reading like a list of disconnected points.
- End with a brief takeaway or practical next step, not a generic "conclusion" section that repeats everything.

### Code examples

Include code examples when they make a concept click faster than words alone. Follow these rules:

- Always specify the language in the fenced code block (e.g., `python`, `typescript`, `json`, `bash`).
- Keep examples minimal and focused. Show only what illustrates the point.
- Add a short sentence before each code block explaining what it does or why it matters.
- If the example has a non-obvious detail, add a brief note after the block.

Example of how code should appear in the content:

````
You can configure the MCP server in your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "blog": {
      "command": "uv",
      "args": ["run", "server.py"],
      "cwd": "/absolute/path/to/blog-mcp"
    }
  }
}
```
````

Another example with Python:

````
The function signature already tells you what to expect:

```python
def some_function() -> bool:
    ...
```
````

### Formatting

- Prefer commas and conjunctions ("and", "or") to join related ideas rather than breaking them with dashes. So "the agent does X - this matters because Y" becomes "the agent does X, and this matters because Y". Dashes are visually heavy and can read as hesitation rather than connection. Keep hyphens for compound words (cross-cutting, agent-only).- Use straight quotes (") and apostrophes ('), not curly or typographic ones.
- Use regular hyphens (-) instead of em dashes.
- Bold sparingly, only for key terms being introduced for the first time.
- Do not use emojis.

### Links

Write the post without links by default. After the user reviews the content, ask where they want links added or wait for them to specify. When adding links:

- Link specific claims that benefit from a primary source (case studies, research, named blog posts).
- Link tools or projects the reader might want to explore (Bazel, Turborepo, Nx).
- Link concepts the reader might not know (Conway's Law, BDD).
- Do not link common knowledge terms (microservices, monolith, CI), well-known companies (Google, Netflix), or general concepts any search would resolve.
- Never link the same target twice in one post.
- Aim for roughly 3-5 links per post, not a link on every proper noun.

## Output format

Every post must produce exactly these fields:

- **title**: A clear, specific title. Avoid clickbait. The title should tell the reader what they will learn.
- **slug**: URL-friendly version of the title, lowercase, words separated by hyphens. Remove articles (a, an, the) and filler words when they do not add meaning.
- **meta_description**: One or two sentences (under 160 characters) summarizing the post for search engines. Write it for humans, not algorithms.
- **content**: The full post body in Markdown format. Follow all the writing and formatting guidelines above.
- **tags**: An array of lowercase tags relevant to the post topic. Use specific tags (e.g., "django", "tdd", "nextjs") over generic ones (e.g., "programming", "web"). Typically 3-6 tags.

Present the output as a structured block so it can be easily sent to the blog backend:

```
## title
<the title>

## slug
<the-slug>

## meta_description
<the meta description>

## tags
<tag1>, <tag2>, <tag3>

## content
<the full markdown content of the post>
```

## Workflow context

After the post content is created, the user will typically ask Claude to use the `blog_mcp` tool to create a draft in their Django-based blog backend. The user then reviews and publishes manually through the Django admin. Keep this in mind: the content should be complete and ready to go, not a rough outline that needs heavy editing.

Always show the complete draft to the user for review before calling `create_draft_post`. Never publish without explicit approval.

## What to avoid

- Do not write introductions like "In today's fast-paced world of software development..." or any variation of that pattern. Start with the actual topic.
- Do not use phrases like "game-changer", "paradigm shift", "leverage", "synergy", "ecosystem" (unless literally talking about a software ecosystem), "cutting-edge", "next-level", or "best practices" without immediately explaining what you mean concretely.
- Do not use sweeping authority phrases like "the industry has learned," "every generation of developers," "we've all seen this," or "it's a well-known fact." These claim knowledge the author doesn't have and make the voice inauthentic.
- Do not reach for examples outside the author's stack to illustrate a point. If Django, Python, TypeScript, Next.js, NestJS, htmx, Docker, HTML, CSS, or jQuery can't carry the example, flag it instead of substituting an unfamiliar ecosystem.
- Do not write conclusions that begin with "In conclusion" or "To sum up". Just deliver the final thought naturally.
- Do not write passages that narrate the author's thinking process, like "I used to think X but now I believe Y." Argue the current position directly.
- Do not assume the reader uses a specific OS, editor, or setup unless the post topic requires it.
- Do not over-explain things most developers already know. If you are writing about Django middleware, you do not need to explain what HTTP is.
