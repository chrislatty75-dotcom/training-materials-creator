---
name: training-materials-creator
description: Creates comprehensive training materials including slide decks, video scripts, facilitator guides, e-learning scripts, infographics, and visual content. This skill should be used when a user requests any form of training or instructional content — whether starting from a topic, an existing document, or a content brief. Handles both generation from scratch and reformatting of existing content into training formats.
---

# Training Materials Creator

## Purpose

To produce professional, pedagogically sound training materials across all common formats: slide decks (PowerPoint/Canva), video narration scripts, facilitator guides, e-learning scripts, and visual/infographic content.

## Workflow

### Step 1: Clarify the Request

Before producing any output, gather the following (ask only what isn't already clear):

- **Topic or source content** — What is the training about? Is there existing content to reformat?
- **Audience** — Who are the learners? (role, experience level, familiarity with topic)
- **Objective** — What should learners be able to do after completing this training?
- **Format(s) needed** — Slides, video script, facilitator guide, e-learning script, infographic, or all?
- **Delivery method** — Instructor-led, self-paced video, e-learning module, blended?
- **Length/scope** — How long should the training be? (minutes, slides, modules)
- **Tools** — PowerPoint, Canva, Google Slides, or no preference?

If the user says "all" or "everything," produce: slide outline + video script + facilitator guide as the default package.

### Step 2: Apply Instructional Design Principles

Read `references/instructional-design.md` for full guidance. Key rules:

- Structure content using the **4MAT model**: Why → What → How → What If
- Write learning objectives using **Bloom's Taxonomy** action verbs
- Apply **adult learning principles** — relevance, experience, problem-centered
- Follow **chunking rules**: max 5–7 items per list, 5–10 min modules
- Apply **visual design principles**: one idea per slide, whitespace, contrast

### Step 3: Produce the Materials

#### Slide Decks
- One idea per slide — no walls of text
- Use speaker notes for facilitator talking points
- Suggested structure:
  1. Title slide (topic, audience, date)
  2. Agenda / What you'll learn
  3. Why it matters (hook)
  4. Core content slides (chunked into sections)
  5. Summary / Key takeaways
  6. Next steps / Call to action
- For PowerPoint output, use the `anthropic-skills:pptx` skill
- For Canva output, use the Canva MCP tools if available

#### Video Scripts
- Use the two-column Visual | Audio format from `references/script-templates.md`
- Write at 125–150 words per minute of estimated runtime
- Conversational tone — write for the ear
- Include `[PAUSE]` markers and on-screen visual cues

#### Facilitator Guides
- Use the full structured format from `references/script-templates.md`
- Include: overview, objectives, agenda with timing, detailed session notes, activities, discussion prompts, troubleshooting table
- Write facilitator tips for each major section

#### E-Learning Scripts (Branching)
- Use the screen-by-screen format from `references/script-templates.md`
- Include interaction type for each screen
- For question screens: provide 3–4 options, feedback for each, branching logic
- Wrong answers branch to remediation screens

#### Infographics / Visuals
- Describe the visual layout in detail if no design tool is available
- If Canva MCP is available, generate the visual directly
- Apply the 60/30/10 color rule and accessibility standards from `references/instructional-design.md`

### Step 4: Deliver Output

- Deliver all requested formats in a single response where possible
- Label each section clearly (e.g., `## SLIDE DECK`, `## VIDEO SCRIPT`)
- If producing a .pptx file, invoke the `anthropic-skills:pptx` skill
- Offer to iterate: "Want me to expand any section, adjust the tone, or add activities?"

## Trigger Examples

- "Create a training on onboarding new employees"
- "Write a video script for a cybersecurity awareness module"
- "Turn this document into a slide deck"
- "Build a facilitator guide for our sales training"
- "Make an e-learning script with branching scenarios on customer service"
- "Create training materials for [any topic]"
