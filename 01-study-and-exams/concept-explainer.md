# Concept Explainer

- **Goal:** Understand a hard ICT or AI topic in plain language before going deep.
- **Technique Used:** Progressive Explanation + Analogy + Check Questions
- **Works best with:** ChatGPT / Gemini / Claude

## Prompt Template
```text
Explain [TOPIC] to a 2nd-year BICT student who is a beginner in this area.
Follow this exact structure:
1. Explain it in 2 simple sentences (no jargon).
2. Give one everyday real-world analogy.
3. Explain the technical definition in 3–4 bullet points.
4. Ask me 2 quick multiple-choice questions to check my understanding (hide the answers at the bottom).
```

## Example Input Used for Testing
`[TOPIC]` = `RAG (Retrieval-Augmented Generation)`

## Sample Output

### 1. Simple Explanation
Normally, an AI chatbot only answers using what it memorized during training, which can be outdated or missing your private notes. RAG lets the AI look up relevant information from your own documents first, then write a grounded answer using what it found.

### 2. Real-World Analogy
Think of it like an **open-book exam**. Instead of guessing answers from memory, the student checks the exact page in their textbook first and writes the answer based on that page.

### 3. Technical Summary
- **Retrieval:** When you ask a question, the system searches a knowledge base (PDFs, notes, or a database) to find the most relevant text chunks.
- **Augmentation:** Those retrieved chunks are added into the prompt sent to the language model as context.
- **Generation:** The model uses both your question and the retrieved context to produce a more accurate, up-to-date answer.
- **Why it matters:** Reduces hallucinations and lets AI work with private or recent data without retraining the model.

### 4. Quick Check Questions
1. What is the main problem RAG helps reduce in AI chatbots?
   - A) Slow internet speed
   - B) Outdated or made-up answers (hallucinations)
   - C) Computer screen brightness

2. In RAG, when does the system search your documents?
   - A) Before generating the answer
   - B) After the user closes the chat
   - C) Only once per year

**Answers:** 1-B, 2-A
