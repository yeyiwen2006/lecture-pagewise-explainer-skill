# lecture-pagewise-explainer-skill (v1.1)

**Language: [Chinese](./README.md) | English**

## Version History

- **v1.0**: Released on May 28, 2026.
- **v1.1**: Released on September 3, 2026.

A cross-disciplinary Codex Skill for translating, preserving, and explaining PDF courseware, lecture notes, and teaching slides page by page in English.

Its core goal is to keep page numbers strictly matched to their content while adapting the teaching method to what each page actually contains. Courses in mathematics, natural sciences, engineering, medicine and life sciences, social sciences, economics and management, law, humanities, languages, arts, computer science, and other fields can all use this Skill.

## Model Support

GPT-family models are recommended because they generally work well with this Skill.

Different GPT models may vary in long-context handling, formula recognition, chart interpretation, and visual analysis. For long, formula-dense, or highly visual decks, use a GPT model that supports file and image understanding and explain the material in batches to maintain stable page coverage and readability.

## Core Capabilities

- Explain slides in strict page order without silently skipping knowledge-bearing pages
- Translate non-English content into natural English while preserving English source wording when appropriate
- Cover concepts, claims, evidence, formulas, notation, charts, sources, cases, processes, examples, and exercise prompts
- Detect repeated slides and animation-progressive slides, expanding only what is new or changed
- Explain the core idea and reasoning before necessary detail, while compressing repetition and mechanical calculation
- State clearly when text, data, sources, or visuals are unreadable instead of inventing slide content
- Split long decks into batches while keeping page order and coverage explicit

## Cross-Disciplinary Adaptation

The Skill selects its teaching emphasis from the type of content on each page instead of forcing an entire discipline into one template. A single deck may combine several strategies.

### Formal, Quantitative, Or Symbolic Content

Suitable for mathematics, statistics, physics, chemistry, quantitative economics, engineering, and related material. It emphasizes definitions, notation, units, assumptions, applicability, formula meaning, derivation strategy, theorem intuition, and changes shown in graphs.

### Empirical, Experimental, Or Data-Centered Content

Suitable for experimental sciences, life and health sciences, psychology, education, social research, and related material. It emphasizes research questions, variables, controls, samples, measurements, experimental design, chart interpretation, uncertainty, and the distinction among results, interpretations, and causal conclusions.

### Mechanism, Process, Or System Content

Suitable for engineering systems, biological and chemical processes, environmental systems, organizational workflows, and related material. It emphasizes components, inputs and outputs, stage order, state changes, feedback, causal chains, and possible failure points.

### Conceptual, Argumentative, Historical, Or Textual Content

Suitable for humanities, law, philosophy, history, languages, qualitative social science, and related material. It emphasizes central questions, concept relationships, theses, premises, evidence, counterarguments, conclusions, historical context, source types, and competing interpretations.

### Case-Based, Applied, Procedural, Or Creative Content

Suitable for business, law, medicine, design, arts, language learning, laboratory practice, and related material. It emphasizes scenarios, objectives, constraints, decision criteria, procedures, application of methods, alternatives, common mistakes, and evaluation criteria.

Algorithms, program code, data structures, and complexity remain fully supported, but they are one content type within the general framework rather than the default disciplinary background.

## How to Use

The English version is located in [`english/`](./english/). Install that directory as `lecture-pagewise-explainer-en`, then invoke `$lecture-pagewise-explainer-en` in a conversation and provide a course PDF or slide screenshots. For example:

- `Use $lecture-pagewise-explainer-en to explain this biology deck page by page without omitting the experimental diagrams.`
- `Translate and explain every page of this economics handout, including formulas, charts, and model assumptions.`
- `Explain these history slides by page number, paying attention to the timeline, viewpoints, and primary sources.`
- `Explain this algorithms deck page by page and cover only the new material on animation-progressive slides.`

The Chinese version remains in the repository root and is invoked as `$lecture-pagewise-explainer`. See the [Chinese README](./README.md) for its instructions and examples.

If the user asks only to "explain this deck" without specifying whether page correspondence is required, distinguish between:

- Pagewise explanation, which strictly preserves page order and page-number correspondence
- Synthesis explanation, which reorganizes the deck around its conceptual storyline without explaining every page separately

## How It Works

1. Confirm the file, page count, and requested range.
2. Extract text and visually inspect pages where formulas, charts, maps, timelines, layout, or animations carry important meaning.
3. Build a page-by-page content inventory recording each page's core point, content type, new material, and items that require explanation.
4. Select the appropriate teaching strategy for the content and translate or explain every page in English.
5. Before finishing, check page coverage, concepts, terminology, formulas, sources, visuals, repeated pages, and text encoding.

The Skill outputs directly in chat by default. Long explanations are usually organized in batches of about 20 pages, with larger batches allowed for sparse pages. It creates Word, Markdown, PDF, or other files only when the user explicitly requests a file.

## Project Files

```text
SKILL.md                        Chinese Skill definition
agents/openai.yaml              Chinese Skill interface metadata and default prompt
english/SKILL.md                English Skill definition
english/agents/openai.yaml      English Skill interface metadata and default prompt
README.md                       Default Chinese project documentation
README_EN.md                    English project documentation
LICENSE                         MIT License
.gitignore                      Common local-file exclusions
```

## License

This project is licensed under the [MIT License](./LICENSE). Copyright © 2026 Yiwen Ye (GitHub: [@yeyiwen2006](https://github.com/yeyiwen2006)).
