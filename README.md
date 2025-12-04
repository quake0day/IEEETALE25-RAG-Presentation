# Vector vs. Graph RAG for Educational AI

**IEEE TALE 2025 Conference Presentation**

This repository contains the presentation slides for our paper *"Vector vs. Graph RAG for Educational AI: An Empirical Study Across Subjects and Question Types"*.

## 📄 Abstract

Large language models like ChatGPT are increasingly used in classrooms, but they often provide outdated or fabricated information that can mislead students. This study compares two accessible Retrieval-Augmented Generation (RAG) approaches—vector-based (OpenAI) and graph-based (Microsoft GraphRAG)—to identify best practices for classroom question answering.

## 📊 Key Findings

- **Vector RAG**: Excels at quick fact retrieval (78% accuracy), ideal for flashcard learning
- **GraphRAG Global**: Achieves 72-83% win rates for thematic questions, providing richer explanations
- **GraphRAG Local**: Delivers highest fidelity (89% accuracy) for complex textbooks where curriculum adherence is critical

## 📁 Repository Contents

- `ieeetaleRAG.tex` - LaTeX source for presentation slides
- `ieeetaleRAG.pdf` - Compiled presentation (20 slides)
- `fig*.png` - Figures extracted from the research paper
- `2509.07846v1.pdf` - Full research paper

## 🎯 Research Questions

1. **RQ1**: How do Vector and Graph RAG differ in retrieval accuracy and explanation quality across subjects?
2. **RQ2**: Which method better resists outdated information when curriculum knowledge shifts?
3. **RQ3**: What are the cost-performance trade-offs under typical school constraints?

## 📚 Dataset: EduScopeQA

We created a novel multi-subject, multi-scope QA benchmark:
- **3,176 question-answer pairs** from ~1.6M words
- **4 subjects**: History, Literature, Science, Computer Science
- **3 question types**: Specific, Sectional, Thematic

## 🛠️ Compiling the Slides

The slides are created using LaTeX Beamer. To compile:

```bash
pdflatex ieeetaleRAG.tex
```

Requirements:
- LaTeX distribution (e.g., TeX Live, MacTeX)
- Beamer class
- Standard packages: graphicx, booktabs, caption

## 📖 Citation

If you use this work, please cite our paper:

```bibtex
@article{jain2025rag,
  title={Vector vs. Graph RAG for Educational AI: An Empirical Study Across Subjects and Question Types},
  author={Jain, Amay and Cui, Liu and Chen, Si},
  journal={arXiv preprint arXiv:2509.07846},
  year={2025}
}
```

## 📧 Contact

For questions or feedback, please open an issue in this repository.

## 📜 License

This presentation is provided for academic and educational purposes.
