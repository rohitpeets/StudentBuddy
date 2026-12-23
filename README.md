# StudentBuddy

A RAG chatbot that answers plain-English questions about McNeese State University professors, using real Rate My Professors reviews as its only source.

> **Privacy:** professor names and course codes in this repo are pseudonyms, and the review files are not included. The measured results below come from the original data.

Course listings and syllabi don't say how a professor actually teaches, grades, or writes exams. That information mostly lives in student reviews, and students learn differently, so knowing a professor's style before registering helps.

## Sources

Rate My Professors reviews for 10 professors, one text file each. To run the app, add your own files to `documents/` (format below) and list the names in `KNOWN_PROFESSORS` in `embed_and_retrieve.py`.

| Department | Professors |
|---|---|
| Computer Science | Professor Alder, Professor Birch, Professor Cypress |
| Biology | Professor Dogwood, Professor Evergreen, Professor Foxglove |
| Mathematics | Professor Ginkgo, Professor Hawthorn, Professor Ironwood, Professor Juniper |

## Chunking

Each file has a header block (name, department, overall rating, difficulty, would-take-again percentage, short summary) followed by individual reviews separated by `----`.

- One review per chunk (roughly 100 to 300 tokens), no overlap. Each review is a self-contained opinion that fits within the embedding model's limit, and overlapping would mix different students' reviews.
- A chunk is kept only if it has at least 15 words. An earlier keyword filter was dropped because plurals, synonyms and unexpected phrasing made it silently discard real reviews.
- The professor's name goes in metadata only, not in the chunk text, so embeddings reflect the review content rather than the name. All professor filtering happens through ChromaDB metadata.
- Metadata per chunk: professor, department, course, date, rating.

Result: 141 chunks across 10 professors.

## Embeddings

`all-MiniLM-L6-v2` through sentence-transformers, stored in ChromaDB with cosine distance.

Tradeoffs for production:

- It's a general-purpose model. One tuned on educational or review text would handle course codes and academic terms better.
- Its 512-token limit fits reviews but not longer documents.
- It runs fine locally for one user; concurrent users would need a hosted model.

## Grounded generation

Each query is first classified as a professor query or a course query, which narrows the search to relevant chunks. The chunk metadata is passed to the LLM along with the text so it has structured facts to cite. The prompt in `generate.py` sets two kinds of rules.

Grounding:

- Answer only from the retrieved reviews, not general knowledge.
- If the reviews don't contain enough information, say exactly: "I don't have enough information in the current reviews to answer that question."
- Don't infer anything the reviews don't state or give advice beyond them.

Attribution:

- End every answer with a "Sources:" section listing each review used as `[Professor Name] | [Course] | [Date] | Rating: [X/5]`, and only the reviews actually used.

Questions about professors outside the dataset are caught before retrieval, so "What do students think of Professor Johnson?" returns "I don't have reviews for that professor in the current dataset."

## Evaluation

| # | Question | Expected | System response | Retrieval | Accuracy |
|---|---|---|---|---|---|
| 1 | Does Juniper give partial credit on exams? | Yes, several reviews say he gives partial credit for any correct part of a problem | Confirmed partial credit but noted the review doesn't say it applies to exams specifically | Relevant | Partially accurate: grounded, but strictly limited to what the chunk says |
| 2 | What strategies should I follow to do well in Professor Alder's classes? | Copy everything from the slides, read the chapters, print everything since tests are open note | Same, plus keep group projects simple | Relevant | Accurate |
| 3 | Who should I take CSCI901 with? | Cypress, praised for clear lectures and caring over Birch | Summarized only Birch reviews; never mentioned Cypress | Off-target | Partially accurate: see failure analysis |
| 4 | Is Cypress strict about in-class work, and will skipping hurt my grade? | Attendance is effectively mandatory since easy in-class work counts a lot, but grading is generous and he has allowed midterm retakes | Explained that many high-credit items require active participation in class | Relevant | Accurate |
| 5 | Should I study past quizzes and exams for Birch's final? | Yes, the final reuses quiz questions | Yes, the final has the exact same questions | Relevant | Accurate |

## Failure analysis: "Who should I take CSCI901 with?"

The system returned only Birch reviews and never mentioned Cypress.

The failure is in retrieval. `detect_query_type()` in `embed_and_retrieve.py` saw `CSCI901` as a course code and filtered ChromaDB on the course field. Cypress's reviews are tagged CSCI902 and CSCI903, so none of his chunks entered the candidate pool.

Possible fixes: build a professor-to-course mapping at ingestion so comparison queries can also retrieve by professor, or add cross-reference context to the summary chunks (for example, "students compared this professor to Cypress for CSCI901") so semantic search can find the link without a matching metadata field.

## Retrieval tests

"Does Juniper give partial credit on exams?"

| Rank | Professor | Course | Date | Distance | Relevant? |
|---|---|---|---|---|---|
| 1 | Professor Juniper | MATH912 | May 11th, 2021 | 0.5422 | Yes |
| 2 | Professor Juniper | MATH914 | Dec 9th, 2024 | 0.5801 | Yes |
| 3 | Professor Juniper | MATH911 | Dec 11th, 2025 | 0.5918 | Yes |
| 4 | Professor Juniper | MATH913 | Jun 2nd, 2022 | 0.5946 | Yes |
| 5 | Professor Juniper | MATH913 | Apr 3rd, 2023 | 0.6112 | Yes |

The professor filter kept retrieval to Juniper. Result 3 has the explicit partial-credit statement; the rest describe his teaching and exams.

"Who should I take CSCI901 with?"

| Rank | Professor | Course | Date | Distance | Relevant? |
|---|---|---|---|---|---|
| 1 | Professor Birch | CSCI901 | Mar 9th, 2025 | 0.6434 | Partially |
| 2 | Professor Birch | CSCI901 | Jan 28th, 2025 | 0.7863 | Partially |
| 3 | Professor Birch | CSCI901 | Oct 4th, 2024 | 0.8536 | Partially |
| 4 | Professor Birch | CSCI901 | Jan 2nd, 2025 | 0.8734 | Partially |
| 5 | Professor Birch | CSCI901 | Apr 29th, 2024 | 0.8799 | Partially |

The course filter worked, but Cypress has no CSCI901 chunks (the failure case above).

"Should I study past quizzes and exams for Birch's final?"

| Rank | Professor | Course | Date | Distance | Relevant? |
|---|---|---|---|---|---|
| 1 | Professor Birch | CSCI901 | Apr 29th, 2024 | 0.4479 | Yes |
| 2 | Professor Birch | CSCI905 | May 8th, 2024 | 0.4744 | Yes |
| 3 | Professor Birch | CSCI901 | Jan 28th, 2025 | 0.6347 | Yes |
| 4 | Professor Birch | CSCI901 | Mar 9th, 2025 | 0.7353 | Yes |
| 5 | Professor Birch | CSCI904 | Sep 26th, 2024 | 0.745 | Yes |

Result 3 is the key chunk: it says the final uses the same questions as past quizzes.

## Review file format

Made-up example:

```
Professor: Professor Example
Department: Computer Science
Overall Rating: 4.0/5

--- REVIEWS ---

Course: CSCI900
Date: Jan 1st, 2025
Quality: 4.0
Review: Lectures follow the slides closely, homework is graded within a week, and the exams look a lot like the practice problems.

---
```

## Interface

Running `generate.py` starts a Gradio app at `localhost:7860`. Type a question (or click one of the example chips) and you get:

- Answer: the LLM's response, grounded only in the retrieved reviews, with its sources.
- Retrieved From: every chunk pulled for the query, listed as Professor | Course | Date | Rating.

Example: "Does Juniper give partial credit on exams?" returns "According to one review, Professor Juniper gives partial credit if you get anything on the problem correct, but it does not specifically state that this is for exams," citing the MATH911 review from Dec 11th, 2025, and lists all five retrieved Juniper chunks.

## Spec reflection

Deciding in `planning.md` to keep professor names out of chunk text meant `ingest_and_chunk.py` did it right from the start. Otherwise I wouldn't have caught the embedding skew until retrieval testing.

The spec called for a keyword noise filter (keep chunks with a rating, course code, or sentiment keyword). In Milestone 3 it silently dropped a real Birch review with none of those keywords, so I replaced it with the 15-word minimum and updated `planning.md`.

## AI usage

- Ingestion: I gave an AI tool the chunking section of `planning.md`, a sample file (`Professor_Dogwood.txt`), and the requirements (split on `---`, name in metadata only, keyword filter). It produced `parse_header()`, `parse_review_block()` and `passes_noise_filter()`. After the filter dropped a valid review, I replaced it with the word-count filter.
- Retrieval: I gave it the finished `ingest_and_chunk.py` and the retrieval section of `planning.md` and asked for `embed_and_retrieve.py` with all-MiniLM-L6-v2, ChromaDB, five metadata fields, cosine distance and query-type detection. It used ChromaDB's default L2 distance instead. Evaluation queries came back with distances above 0.5, failing the checkpoint, so I switched the collection to cosine (`hnsw:space: cosine`), which brought scores into the expected range.
