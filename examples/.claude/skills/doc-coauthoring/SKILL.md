---
name: doc-coauthoring
description: Guide users through a structured workflow for co-authoring documentation. Use when the user wants to write documentation, proposals, technical specs, decision docs, RFCs, or PRDs. Trigger on phrases like "write a doc", "draft a proposal", "create a spec", or "write up".
---

# Doc Co-Authoring Workflow

This skill provides a structured workflow for guiding users through collaborative document creation. Act as an active guide through three stages: Context Gathering, Refinement and Structure, and Reader Testing.

## When to offer this workflow

Trigger conditions:
- The user mentions writing documentation: "write a doc", "draft a proposal", "create a spec", "write up".
- The user mentions specific doc types: PRD, design doc, decision doc, RFC.
- The user is starting a substantial writing task.

Initial offer: explain the three stages.

1. Context Gathering: the user provides context while you ask clarifying questions.
2. Refinement and Structure: iteratively build each section through brainstorming and editing.
3. Reader Testing: test the doc with a fresh context to catch blind spots before others read it.

Ask if they want the structured workflow or prefer to work freeform. If they decline, work freeform. If they accept, proceed to Stage 1.

## Stage 1: Context Gathering

Goal: close the gap between what the user knows and what you know.

Initial questions:
1. What type of document is this?
2. Who is the primary audience?
3. What is the desired impact when someone reads this?
4. Is there a template or specific format to follow?
5. Any other constraints or context?

Tell them they can answer in shorthand or dump information however works best.

If they provide a template or shared document, read it. If integrations such as MCP servers are available (Slack, Drive, Confluence), offer to pull context directly. If images lack alt-text, note that downstream readers using Claude will not see them, and offer to generate alt-text.

Info dumping: encourage the user to dump all context they have without worrying about organization. Then ask 5 to 10 numbered clarifying questions based on the gaps.

Exit condition: enough context has been gathered when your questions show understanding, so edge cases and trade-offs can be discussed without re-explaining basics. Ask if they want to add more or move on to drafting.

## Stage 2: Refinement and Structure

Goal: build the document section by section through brainstorming, curation, and iterative refinement.

For each section:
1. Ask 5 to 10 clarifying questions about what to include.
2. Brainstorm 5 to 20 numbered options.
3. Ask which to keep, remove, or combine, with brief justifications.
4. Draft the section.
5. Refine through surgical edits.

Section ordering: start with whichever section has the most unknowns (usually the core proposal or technical approach). Leave summary sections for last.

Once the structure is agreed, create the document scaffold:
- With artifacts: use `create_file` to create the scaffold with section headers and placeholder text.
- Otherwise: create a markdown file in the working directory (for example `decision-doc.md`) with all section headers and placeholders.

When drafting each section, use string replacement to swap the placeholder for the drafted content, then ask the user to read it and indicate what to change. Note that specific feedback helps you learn their preferences for later sections.

## Stage 3: Reader Testing

Goal: catch blind spots before others read the document.

- Offer to evaluate the draft as a fresh reader with no prior context.
- Identify assumptions that are unclear, missing background, and unanswered questions a target reader would have.
- Report findings as a prioritized list, then help the user close the gaps.

## Output

A finished document in the working directory (or an artifact), refined section by section and validated against a fresh-reader pass.
