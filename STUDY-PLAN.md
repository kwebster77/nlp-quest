# NLP Exam — 7-Day Study Plan

**Source of truth:** your lecture decks (the exam content comes from these) + Jurafsky & Martin *Speech and Language Processing* (SLP3), chapters **1–9, 11, 20, 24, Appendix B**. https://web.stanford.edu/~jurafsky/slp3/

**How to use this:** each day = read/skim the chapter → review the deck → run the matching quiz topic in **Practice** mode. On the last two days switch to **Exam** mode (timed, mixed topics) and re-drill your wrong answers.

> **Where the marks are.** Your revision decks (Revision1/2/3) weight things heavily toward **LLMs / Transformers / BERT / post-training** and **vector semantics/embeddings**, plus **linguistics foundations** (Hockett's design features, subfields, constituency tests). Spend proportionally more time there. Naive Bayes evaluation maths (precision/recall/F1) and word2vec/SGNS mechanics are classic MCQ fodder — make sure they're automatic.

---

## Topic ↔ deck ↔ chapter ↔ quiz map

| Day | Topic | Deck(s) | SLP3 ch. | Quiz topic |
|----|-------|---------|----------|-----------|
| 1 | Intro to NLP + linguistics foundations | s1b-AI-NLP, AI-minds, optional-topics | 1 | *Intro to NLP, Ethics & Optional Topics* |
| 2 | Words & lexical semantics | s2-words | 2, App B | *Words & Lexical Semantics* |
| 3 | Documents: text classification & evaluation | s4-documents | 4, 5 | *Documents: Text Classification & Evaluation* |
| 4 | Sentences: POS tagging, NER, parsing | s3-sentences | 8, 20 | *Sentences: POS Tagging & Parsing* |
| 5 | Vector semantics & embeddings | Revision2, s2-words | 6 | *Lexical & Vector Semantics, Embeddings* |
| 6 | Transformers & LLMs | s6-transformers, w5-llms | 9, 24 | *Transformers & Large Language Models* |
| 7 | BERT + post-training, then **full mock** | s8-bert, w7-posttraining, Revision1/3 | 11 | *BERT…* + *High-Yield Revision* |

*(Chapter numbers follow the SLP3 list you were given; editions renumber, so treat the **decks** as authoritative and use the book to go deeper.)*

---

## Day-by-day

### Day 1 — Foundations (Ch 1)
- NLP vs linguistics; **descriptive not prescriptive** (no "correct" language).
- **Hockett's design features**: arbitrariness (Saussure), semanticity, discreteness, displacement, productivity, recursion, interchangeability, cultural transmission. *Know which feature matters for computation (discreteness).*
- Subfields: phonetics vs phonology, morphology, syntax, semantics, pragmatics.
- Morphology: free vs bound morphemes; analytic vs synthetic/agglutinating; stemming vs lemmatization.
- The **Chomsky vs statistical/Norvig (Sutton "bitter lesson")** debate.
- ▶ Quiz: *Intro to NLP, Ethics & Optional Topics* (Practice).

### Day 2 — Words & lexical semantics (Ch 2, App B)
- Tokenization; subword tokens ≈ morphemes.
- Lemmas vs senses; **polysemy**; WordNet.
- Sense relations: **synonymy** (no perfect synonyms; Principle of Contrast), **similarity vs relatedness** (SimLex-999; coffee/tea vs coffee/cup), **semantic fields**, **antonymy** (opposite in one feature; reversives), hyponymy.
- Connotation as a point in space: **valence / arousal / dominance** (Osgood; NRC VAD).
- ▶ Quiz: *Words & Lexical Semantics* (Practice).

### Day 3 — Documents: classification & evaluation (Ch 4–5)
- Text classification setup; multiclass/multilabel; applications.
- **Naive Bayes**: bag-of-words, Bayes rule + MAP, prior × likelihood, the two independence assumptions, log-space, **add-1 (Laplace) smoothing**, the zero-probability problem; NB as a linear classifier.
- Sentiment: Binary Multinomial NB (clip counts at 1), `NOT_` negation, lexicons (MPQA, General Inquirer).
- **Evaluation (high-yield maths):** confusion matrix; why accuracy fails on imbalanced data; **precision, recall, F1 = harmonic mean**. *Practice computing these from a 2×2 table.*
- ▶ Quiz: *Documents: Text Classification & Evaluation* (Practice).

### Day 4 — Sentences: tagging & parsing (Ch 8, 20)
- **POS tagging**: open vs closed class; ambiguity (~15% of types, ~60% of tokens); 97% SOTA vs ~92% most-frequent-class baseline; tagger families (HMM/CRF/MEMM/neural/BERT).
- **NER**: PER/LOC/ORG/GPE; **BIO scheme** (2n+1 tags); why segmentation is harder than POS.
- **Dependency** syntax: head–dependent relations, tree properties; constituency vs dependency.
- ▶ Quiz: *Sentences: POS Tagging & Parsing* (Practice).

### Day 5 — Vector semantics & embeddings (Ch 6)
- **Distributional hypothesis**: Wittgenstein ("meaning is use"), Firth ("company it keeps"), Harris; the *ongchoi* example.
- Term-document vs **term-term (word-word)** matrices; bag-of-words.
- Similarity: **dot product** (and its bias toward long/frequent vectors) → **cosine** (length-normalised; 0–1 for non-negative counts).
- Weighting: the frequency paradox; **df vs collection frequency**; **idf**; **tf-idf**; PMI.
- **Sparse vs dense**; **word2vec / skip-gram with negative sampling (SGNS)**: predict-not-count, self-supervision, positive vs negatively-sampled examples (k by frequency), sigmoid/logistic prob, train by SGD, keep the embeddings.
- Analogies (parallelogram) + caveats; **diachronic change**; **embedding bias** (programmer/homemaker).
- ▶ Quiz: *Lexical & Vector Semantics, Embeddings* (Practice).

### Day 6 — Transformers & LLMs (Ch 9, 24)
- Static vs **contextual** embeddings (the "it" example).
- **Attention = weighted sum of values**; query/key/value and W^Q/W^K/W^V; similarity via q·k; **causal masking** (−∞ → softmax 0); **quadratic** cost in sequence length.
- Transformer block: feedforward (nonlinearity), **layer norm** (z-score), **residual stream**, constant dimension d when stacking; **positional embeddings** added to token embeddings; **unembedding** → logits → softmax.
- LLMs: three architectures (**decoder** GPT/Claude/Llama, **encoder/MLM** BERT, **encoder-decoder**); tasks as conditional generation; **prompting + in-context learning** (no weight updates).
- **Decoding:** greedy (deterministic, repetitive), random sampling (tail problem), **temperature** (divide logits by τ; τ→0 ⇒ greedy); quality vs diversity. **Perplexity** (lower = better; tokenizer-sensitive). Corpora: Common Crawl, C4, The Pile.
- ▶ Quiz: *Transformers & Large Language Models* (Practice).

### Day 7 — BERT + post-training, then a full mock (Ch 11)
- **BERT/MLM**: bidirectional attention = drop the causal mask; **MLM objective** (mask 15%, 80/10/10 split), WordPiece (~30k), **NSP**, **[CLS]/[SEP]**; fine-tuning (NLI uses [CLS]; sequence labeling via BIO). Anisotropy.
- **Post-training:** base model vs tuned; **alignment vs instruction tuning**; SFT on instruction–response pairs; **LoRA/PEFT**; **RAG**; **RLHF** (human preferences) vs **RLVR** (verifiable rewards); reward models.
- ▶ Quizzes: *BERT…* + *High-Yield Revision* (Practice), then:
- ▶ **Full mock**: Exam mode, all topics, 40 questions, 40 min. Review every miss, then "Retry the ones I missed."

---

## Final-48-hours checklist
- [ ] Score ≥ 80% on each topic in Practice.
- [ ] Two full Exam-mode mocks (mixed topics) ≥ 75%.
- [ ] "Drill wrong answers" until that list is empty.
- [ ] Can you, from memory: compute precision/recall/F1; explain SGNS in 3 sentences; explain self-attention in 2; list Hockett's features; distinguish the 3 transformer architectures; define perplexity? If any is shaky, re-read that deck.
