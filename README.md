# Matrix Practice Web App

A lightweight front-end web app that generates 10 practice questions on scalar multiplication, matrix addition, and Hadamard (element-wise) multiplication with integer entries. Students can reveal/hide answers per question or all at once.

## Usage

- Open [index.html](index.html) directly in your browser, or start a simple local server:

```bash
python3 -m http.server 8000
# Then visit http://localhost:8000 in your browser
```

- Use the matrix size selector (2×2 or 3×3) and click "Generate 10 New Questions" for a fresh set.
- Click "Show Answer" on any question to reveal the computed result.
- "Reveal All Answers" and "Hide All Answers" toggle all solutions at once.

## Notes

- All matrix entries and scalars are integers.
- "∘" denotes the Hadamard (element-wise) product.
- Designed for manual computation and verification with Python/NumPy.