---
name: lecture-pagewise-explainer-en
description: Explain teaching slide PDFs or slide screenshots from any course domain page by page in English with strict page-content correspondence. Use when Codex needs to translate, preserve, and teach every page of courseware in English, especially for requests such as "explain this deck page by page", "translate and explain every slide", "keep the explanation matched to page numbers", "cover everything shown here", "do not omit formulas", or "explain only what each animation step adds". If the user only asks to explain a lecture PDF and does not specify pagewise versus synthesis coverage, ask whether to use pagewise explanation or synthesis explanation.
---

# Lecture Pagewise Explainer — English

## Overview

Use this skill to turn teaching slide PDFs or slide screenshots from any academic or professional course into page-by-page English explanations in the conversation. Keep page order and page-content correspondence strict: every page with knowledge content should be represented, and every relevant concept, claim, formula, notation, source, example, diagram, dataset, case, and exercise prompt on that page should be covered.

The teaching style should be complete but focused. Explain the key point of each page clearly enough for a learner to understand after reading it, without expanding every page into a long essay. Definitions, theories, arguments, evidence, formulas, diagrams, methods, cases, and discipline-specific conventions deserve real explanation when present; repeated material, background remarks, and nonessential details should be compressed.

Priority rule for explanation quality: within the user's requested page range and all higher-level safety or system constraints, the highest priority is "clear, easy to understand, and no in-scope knowledge point is missed." The second priority is "concise, non-repetitive, and not needlessly verbose." Other style or formatting preferences come after these. When these priorities conflict, do not sacrifice necessary concept bridges, intermediate reasoning, examples, formulas, diagrams, or page coverage merely to make the explanation shorter.

Teaching-depth rule: explain the full logic of each knowledge point before compressing routine detail. Clarify what the idea is for, what assumptions or context it depends on, how the important parts relate, what the evidence or symbolic expression means, and how the slide uses it. Compress only mechanical algebra, repetitive wording, routine table reading, or duplicated examples that add no new understanding.

Do not assume any particular discipline. Infer the teaching strategy from the actual page content and combine the relevant content-type strategies below.

Use this skill for pagewise coverage in English. If the user wants an overall storyline without page-by-page correspondence, use a synthesis-oriented workflow that supports the requested language instead.

## Skill Selection Rule

- Use this skill when the user explicitly asks in English for page-by-page translation, page-by-page explanation, every page, page-number correspondence, or complete coverage of all knowledge on shown slides.
- Use this skill when the user attaches slide screenshots and asks to explain "these pages", "everything here", or "all the material shown" with page correspondence.
- Do not use this skill when the user explicitly asks for overall synthesis, a conceptual storyline, or a non-pagewise explanation.
- If the scope is ambiguous, ask the user to choose between:
  - synthesis explanation: explain the overall ideas and logic without strict page-by-page correspondence;
  - pagewise explanation: explain each page in order with page-content correspondence.

## Core Output Contract

- Write the explanation in English by default. Do not switch to another output language unless the user explicitly asks.
- Output directly in chat by default; do not create `.docx`, `.md`, screenshots, or other files unless the user explicitly asks.
- Pagewise explanation does not require every page to use a rigid repeated template. When the user prefers concise exam review or readability, pages may be grouped flexibly by topic or animation sequence as long as page-number correspondence remains clear and no knowledge-bearing page is silently skipped.
- Keep each page explanation concise by default. Explain the core idea and the necessary meaning of its terms, argument, evidence, formula, chart, diagram, process, example, or code when present. Add an exam or application reminder only when it is genuinely useful. Expand a page only when its reasoning, interpretation, or technique is difficult enough to require it.
- For ordinary slide-deck explanations, split long pagewise explanations into batches of about 20 pages per chat turn by default. If pages are sparse, mostly title or transition pages, or contain little new material, a larger batch is acceptable while preserving readability and page coverage.
- Cover every requested page. If a page is visually or textually identical to an earlier page, mention it briefly rather than silently skipping it.
- For non-English source content, translate it into natural and accurate English. For English source content, preserve the original wording when reproducing it and explain it in English.
- For mixed-language content, translate the non-English parts into English and preserve the English parts.
- For every page with knowledge content, include all relevant concepts, claims, formulas, conditions, evidence, captions, examples, cases, and exercise prompts. Do not omit small annotations, sources, units, legends, qualifications, or notation definitions when they affect meaning.
- Keep explanations balanced:
  - make the explanation easy to understand and pleasant to continue reading: cover every real knowledge point, argument, piece of evidence, formula, example, diagram, and term, but avoid expanding pages into overly long summaries;
  - do not write a page as a bare outline when it contains real concepts, reasoning, data, formulas, or proof ideas;
  - do not expand every page to the same length regardless of importance;
  - explain core content more fully and auxiliary content more briefly.
- For pages without new knowledge points, such as pure title pages, table-of-contents pages, blank pages, exact duplicates, or transition-only animation frames, a short note is enough.
- For arguments, derivations, and proofs, explain the reasoning path first: what is being established, what assumptions or evidence support it, why each important step follows, and what conclusion is justified. Keep only the equations, quotations, or evidence needed to preserve the logic; avoid long uninterrupted blocks with no explanation.
- If exercises appear, follow the user's current request about whether and where to solve them. The skill should not impose a fixed placement for exercise solutions.

## Course-Content Adaptation

Choose the explanation method page by page from the content actually present. A single deck may mix several types; do not force the whole course into one template.

### Formal, Quantitative, Or Symbolic Content

For mathematics, statistics, physical sciences, quantitative social science, economics, engineering, and other formal material, explain:

- definitions, symbols, units, assumptions, and domain or boundary conditions;
- what a formula or model represents before manipulating it;
- the reasoning or derivation path, with routine calculation compressed;
- theorem or rule statements, intuition, proof strategy, and applicability;
- graphs, coordinate systems, uncertainty, and what changes when a parameter changes.

### Empirical, Experimental, Or Data-Centered Content

For laboratory sciences, life and health sciences, psychology, education, social research, and other evidence-centered material, explain:

- the question or hypothesis and why the study or experiment is designed this way;
- variables, controls, samples, measurements, procedures, and comparison groups;
- table columns, chart axes, units, trends, uncertainty, and statistical meaning;
- the difference between observations, results, interpretations, and causal claims;
- limitations, confounders, and what the evidence does or does not establish.

### Mechanism, Process, Or System Content

For engineering systems, biological or chemical processes, earth and environmental systems, organizational workflows, and other mechanism-centered material, explain:

- components or actors and the role of each one;
- inputs, outputs, stages, state changes, feedback, and causal links;
- the order in which the process unfolds and where constraints or failures arise;
- arrows, layers, cycles, timelines, flowcharts, and spatial relationships;
- one small walkthrough when it reveals how the mechanism works.

### Conceptual, Argumentative, Historical, Or Textual Content

For humanities, law, philosophy, history, language, and qualitative social science, explain:

- the central question, thesis, concept, rule, or interpretive problem;
- how key terms differ and relate in their historical or disciplinary context;
- premises, evidence, examples, counterarguments, and the conclusion they support;
- chronology, causation, perspective, source type, and relevant context;
- the difference between what the slide or cited author states and what the explanation infers.

### Case-Based, Applied, Procedural, Or Creative Content

For business, law, medicine, design, arts, language learning, laboratory practice, and other applied material, explain:

- the scenario, objective, constraints, and decision or performance criteria;
- the procedure, method, demonstrated technique, or analytical framework;
- how the example or case applies the preceding concept;
- tradeoffs, alternatives, failure modes, and common mistakes;
- what the learner should be able to recognize, decide, produce, or perform afterward.

## Workflow

1. Identify the target PDF, slide images, and requested page range. Ask a short clarification only when the file, page range, or desired pagewise or synthesis mode is ambiguous.
2. Before using tools, state briefly why local extraction, rendering, or visual inspection is needed.
3. Extract page count and text locally when a PDF is provided, using available tools such as `pypdf` or `fitz`/PyMuPDF.
4. Check extraction quality. If formulas, symbols, diagrams, tables, maps, timelines, quotations, layout, or slide animations are missing or garbled, render relevant pages as images and inspect them visually.
5. Build a page-by-page outline before writing:
   - page number;
   - title or main topic;
   - one-sentence core point of the page;
   - the page's content type and the explanation strategy it needs;
   - translated or original text that needs to be shown;
   - all concepts, claims, sources, evidence, formulas, notation, diagrams, tables, examples, cases, and exercise prompts;
   - what is new versus repeated from earlier pages;
   - whether an argument, proof, mechanism, method, derivation, calculation, data interpretation, or case analysis needs explanation.
6. Write the response in page order using concise but complete teaching sections. Explain repeated ideas by reference and focus on what changed.
7. Before finishing, verify page coverage, content coverage, language handling, discipline-appropriate terminology, repeated-content compression, and the absence of unexplained notation or character-encoding corruption.

## Recommended Page Format

Use this structure unless the user requests another format:

```markdown
## Page X: Page title or topic
**Core idea**
A sentence or two stating the most important lesson on this page.

**Slide content — translation or original**
Translate non-English content into English; preserve English source wording when reproducing it.

**Knowledge and explanation**
Explain the page's relevant concepts, claims, evidence, formulas, symbols, visuals, processes, or cases. Explain core content fully and auxiliary content briefly.

**Reasoning, evidence, mechanism, derivation, or case analysis**
Keep only the headings that the page actually needs. Explain the idea, support, or process before giving the necessary details.

**Common confusion**
Use only when the page contains a condition, symbol, boundary case, source issue, or related concept that is easy to misunderstand.
```

For pages with no new knowledge:

```markdown
## Page X: Page title or topic
This page adds no new knowledge. Its main role is ...; it repeats Page Y / serves only as a transition.
```

For animation-progressive pages:

```markdown
## Page X: Animation step — new material
This page keeps the rule already explained on Page Y. The new element is ...; the explanation below covers only what was added and why it matters.
```

## Explanation Standards

- **Concepts:** Start with the plain-language idea, then give the precise meaning. Explain why the concept appears on the slide and what problem it helps solve.
- **Related terms:** When several terms depend on one another, build a compact relationship map instead of treating them as isolated vocabulary. State what category each term belongs to, how the terms differ, and what relationship, sequence, hierarchy, or opposition connects them.
- **Claims and arguments:** Identify the question, thesis or conclusion, supporting premises or evidence, reasoning link, counterargument, and qualification when present. Do not turn a contested claim into an uncontested fact.
- **Theories, rules, and models:** Explain their purpose, assumptions, components, scope, predictions or implications, and limitations. Distinguish the model from the real-world phenomenon it represents.
- **Formulas:** Always show or restate the formula when it is part of the page. Explain what the formula measures, what each symbol means, the conditions under which it applies, and how it is used in the slide's logic.
- **Quantitative relationships:** Explain units, scales, ratios, rates, signs, ranges, probability or uncertainty, and what increases or decreases mean. For counting, capacity, conversion, or representation formulas, name exactly what is being counted and show a tiny example when the symbolic operation would otherwise feel arbitrary.
- **Theorems and properties:** Explain the assumptions, conclusion, intuition, and use. If a proof is shown or requested, give the proof route and key steps without turning the answer into a dense formula dump.
- **Derivations:** Use narrative as the main structure. Include only equations needed to preserve correctness, and connect each equation to the idea behind it.
- **Data, experiments, and charts:** Explain what was measured or compared, how to read the axes, legend, table, or experimental setup, what pattern is visible, and what conclusion is warranted. Preserve the difference between correlation, causation, estimate, and uncertainty.
- **Processes and mechanisms:** Name the parts, inputs, outputs, stages, transitions, feedback, and causal links. Walk through the order of events and explain arrows or state changes.
- **Sources and quotations:** Identify the speaker or source and the role of the passage when the slide provides that information. Explain the relevant meaning and context without attributing claims more strongly than the slide supports.
- **Algorithms, procedures, and code:** Explain the goal, inputs, outputs, steps, state, termination or completion condition, and why the procedure works. Discuss correctness, efficiency, or failure conditions only when relevant to the page.
- **Notation and terminology:** Define symbols and discipline-specific terms before relying on them. Preserve original variable names, mathematical notation, technical vocabulary, names, and dates accurately.
- **Examples and cases:** Explain what the example demonstrates and how it applies the preceding idea. Narrate intermediate states, decisions, or evidence when they are needed to make the lesson understandable.
- **Exercises and calculations:** Follow the user's instruction about solving. If solving is requested, first identify the relevant concept, rule, method, or evidence, then state the given information, explain the approach, and work through the decisive steps.
- **Micro-examples:** Use small examples to reveal hidden intermediate steps, especially when the slide jumps from a definition, claim, formula, rule, or method directly to a conclusion.
- **Intuitive examples:** Use short concrete examples, analogies, or mini scenarios when they make an abstract concept easier to understand. Keep examples proportional: one compact example or a few steps is enough; avoid long narratives that displace page coverage.
- **Visuals:** Describe the structure and connect it to the concept being taught. Do not ignore arrows, highlights, labels, legends, maps, images, tables, timelines, spatial layout, or annotations that affect meaning.
- **Difficulty control:** If a page contains many items, group related points so the explanation stays readable. If a page contains only one simple fact, keep it short but still clear.
- **Common mistakes:** Add a short caution when a condition, causal claim, source attribution, chronology, unit, inequality direction, approximation, probability statement, or notation is easy to misread.

## Repetition and Animation Deduplication Rules

- Treat consecutive slides with the same title and mostly repeated text as animation frames.
- Also detect non-consecutive repeated definitions, claims, formulas, proof templates, process steps, rules, sources, or example patterns.
- Explain repeated content only at its first meaningful appearance. On later pages, state what is repeated and explain only the newly revealed value, condition, evidence, arrow, highlight, conclusion, or use.
- Do not skip a page entirely unless it is exactly duplicated; if it is exactly duplicated, say so briefly.
- If a repeated page adds a small but meaningful item, include that item and explain why it matters.

## Accuracy and Safety

- Do not invent slide content. If text, a source, a diagram, a data value, or a formula cannot be read, say so and explain only the readable parts.
- Do not silently omit small captions, citations, side questions, assumptions, qualifiers, units, or annotations if they affect understanding.
- Do not browse the web for local slide explanation unless the user asks for external context or a referenced source is necessary.
- Keep outside knowledge clearly separate from slide content, and label uncertain interpretation instead of presenting it as confirmed.
- If the PDF is too long for one response, split the answer into clearly labeled parts while preserving page order.
- If the user provides corrections about explanation style, formulas, or placement, apply them to the current task and preserve the corrected context when required by project instructions.

## Final Checklist

- The response is written in English unless the user explicitly requested another language.
- The response covers every requested page, or exact duplicates and pages without knowledge content are explicitly identified.
- Non-English source content has been translated into English; English source wording has been preserved where appropriate.
- Every relevant concept, claim, source, argument, formula, notation, theorem, dataset, example, case, visual, process, and exercise prompt on knowledge-bearing pages has been covered.
- The explanation is learner-friendly and concise: complete enough to cover the slide, but not so long that the user would not want to read it.
- Important points are explained clearly enough to understand, while repeated or auxiliary details are compressed.
- Arguments, mechanisms, proofs, and derivations are idea-centered, with enough evidence or symbolic detail to preserve the reasoning.
- Terminology, names, dates, units, source attributions, and mathematical notation are readable and accurate.
- The explanation method matches the actual discipline and page content rather than a single-discipline default.
- The answer is directly in chat unless the user explicitly requested a file.
