# Report Outliner

- **Goal:** Create a clear structure for a university assignment or technical report.
- **Technique Used:** Role + Word-Budget Structure
- **Works best with:** ChatGPT / Gemini / Claude

## Prompt Template
```text
Create a structured outline for a [WORD COUNT, e.g., 1,500-word] university report on [TOPIC] for a BICT course.
Include:
- Section titles and subheadings
- Recommended word count per section
- 2 bullet points on what to cover in each section
- Suggested diagrams, tables, or screenshots to include
```

## Example Input Used for Testing
`[WORD COUNT]` = `1,500-word` | `[TOPIC]` = `How Generative AI Supports Small Business Automation`

## Sample Output

1. **Introduction (200 words)**
   - Briefly define Generative AI and why small businesses care about saving time.
   - State the goal and scope of the report.
2. **Common Automation Use Cases (400 words)**
   - Customer support drafts, email summaries, and data entry automation.
   - Explain one realistic example workflow using no-code tools (e.g., Form → AI → Sheet).
   - *Visual idea:* Simple 4-box workflow diagram.
3. **Tools & Implementation Options (350 words)**
   - Compare no-code tools (Make.com, Zapier) vs. simple API integrations.
   - Mention cost, setup effort, and skill level needed.
   - *Visual idea:* Compact comparison table (Tool, Cost, Difficulty, Best Use).
4. **Risks & Limitations (350 words)**
   - Address hallucinations, data privacy concerns, and over-reliance without human review.
   - Suggest simple guardrails (human-in-the-loop checks, clear prompts).
5. **Conclusion & Recommendations (200 words)**
   - Summarize the most practical starting point for a small business.
   - Recommend starting with one low-risk, repetitive workflow first.
