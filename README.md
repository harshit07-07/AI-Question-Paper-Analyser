# AI Question Paper Analyser

A browser-based analytical tool designed to parse multi-year examination papers, calculate topic weightage, detect repeated question patterns using TF-IDF and cosine similarity, and generate prioritized revision strategies.

## Live Demo
[Open AI Question Paper Analyser](https://harshit07-07.github.io/AI-Question-Paper-Analyser/)

## Key Features
- **Smart Paper Parsing:** Automatically detects year headers, sections, marks (`[5M]`, `(10 marks)`), sub-parts, and `OR` alternatives.
- **Topic Weightage & Auto-Grouping:** Maps questions to custom syllabus topics or automatically clusters similar questions when no topic map is provided.
- **Repeated Question Detection:** Uses TF-IDF vectorization and cosine similarity to identify recurring patterns across past papers.
- **Bloom's Taxonomy & Format Breakdown:** Categorizes questions by cognitive level (*Remember, Understand, Apply, Analyze*) and length (*Short, Medium, Long*).
- **Exportable Revision Checklists:** Generates ready-to-use Markdown checklists and filtered CSV exports.

## Tech Stack
- HTML5, CSS3 (Responsive Dark/Light Theme)
- Vanilla JavaScript (Client-side NLP, TF-IDF, Cosine Similarity)
