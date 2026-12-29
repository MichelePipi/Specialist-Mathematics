# Specialist Mathematics

_Note: This repository is a mirror of the Overleaf project that we use to work on the textbook._

We are writing this textbook for Year 12 students studying SACE Specialist Mathematics. Our aim is to place the subject on a fair but rigorous foundation. We want students to understand why the results they use are true and how to apply them. We also aim to resolve the unfortunate discrepency other textbooks have in covering the full scope of the specialist maths syllabus. 

Where a formal proof requires mathematics beyond the course, we outline the main idea behind the proof. Otherwise, we aim to fully cover the entire course, and give highly relevant and purposeful exercises to the student. 

**Work in progress.** We are still drafting several chapters and revising the worked examples and exercises.

*Written by Michele A and Victor C.*

## Chapters

1. Prologue
2. Induction
3. Real Polynomials
4. Functions
5. Complex Numbers
6. Vectors in 3D
7. Integration Techniques
8. Rates of Change and Differential Equations
9. Vector Calculus

## Building the textbook

The preamble and document structure are in [`main.tex`](main.tex). Chapter source and TikZ diagrams are in the [`chapters/`](chapters/) directory.

### Overleaf

Set `main.tex` as the main document, select **pdfLaTeX** as the compiler and click **Recompile**.

### Local build

With a full TeX Live installation, run the following command from the repository root.

```sh
latexmk -pdf main.tex
```

This produces `main.pdf`. The build runs LaTeX as many times as needed to resolve the table of contents and cross-references.

### GitHub Actions

Every push to `main` builds the textbook. Download the PDF from the **Specialist-Mathematics** artifact on the build's run summary.

[Download the latest build](https://github.com/MichelePipi/Specialist-Mathematics/releases/latest/download/Specialist-Mathematics.pdf)
