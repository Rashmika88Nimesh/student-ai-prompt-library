# Presentation Script Generator

- **Goal:** Write a natural, time-boxed script for a project demo or viva.
- **Technique Used:** Tone + Time Constraint
- **Works best with:** ChatGPT / Gemini / Claude

## Prompt Template
```text
Write a natural, easy-to-speak [DURATION, e.g., 3-minute] presentation script explaining my project to university lecturers.
Use simple, confident language (not robotic or overly formal). Break it into short slides with:
- Slide title
- What to say (bulleted speaking cues)
- One key takeaway for the audience



## Example Input Used for Testing
`[DURATION]` = `2-minute` | `[PROJECT SUMMARY]` = `Mini Make.com workflow: student pastes messy lecture notes into a Google Form, Gemini summarizes them into 3 bullets and action items, saves to Google Sheets, and emails the clean summary back.`

## Sample Output

### Slide 1: The Problem *(20 sec)*
- **Say:** Students take messy lecture notes during class and spend too much time rewriting them before exams.
- **Takeaway:** Manual note cleanup is repetitive and easy to automate.

### Slide 2: My Solution *(45 sec)*
- **Say:** I built a 4-step workflow in Make.com: Google Form input → Gemini AI summary → Google Sheet log → automated email.
- **Takeaway:** No heavy backend coding was needed to solve a real student problem.

### Slide 3: Live Demo / Before & After *(35 sec)*
- **Say:** Show one raw paragraph going into the form and the clean 3-bullet email that arrives seconds later.
- **Takeaway:** Structured prompts keep the AI output consistent every time.

### Slide 4: What I Learned *(20 sec)*
- **Say:** I learned how apps connect via triggers and actions, and why clear prompt formatting matters for reliable automation.
- **Takeaway:** Next, I plan to connect APIs directly using Python.
