# The Unofficial Guide — Project 1

> **How to use this template:**
> Complete each section *after* you've built and tested the corresponding part of your system.
> Do not write placeholder text — if a section isn't done yet, leave it blank and come back.
> Every section below is required for submission. One-liners will not receive full credit.

---

## Domain

<!-- What topic or category of knowledge does your system cover?
     Why is this knowledge valuable, and why is it hard to find through official channels?
     Example: "Student reviews of CS professors at [university] — useful because official
     course descriptions don't reflect teaching style, exam difficulty, or workload." -->
     Domain : Mcneese State University Professor Reviews

Each student has a different method of learning that works for them.  while going through college every student is faced with a situation where they end up taking a class under a professor whose method of teaching is different from what works for that specific student. There is a need for students to have access to information about the way every professor teaches, their grading style, their exam patterns and other useful info. 
This system allows students to make queries in their natural language. Official course listings and syllabi don't reflect how a professor actually teaches, their grading patterns, or exam difficulty — that information only exists in student reviews.
---

## Document Sources

<!-- List every source you collected documents from.
     Be specific: include URLs, subreddit names, forum thread titles, or file names.
     Aim for variety — sources that together cover different subtopics or perspectives. -->

| #  | Source | Description | URL or location |
|----|--------|-------------|-----------------|
| 1  | Rate My Professors | Student reviews for Professor Alder (Computer Science)           | documents/Professor_Alder.txt           |
| 2  | Rate My Professors | Student reviews for Professor Birch (Computer Science) | documents/Professor_Birch.txt |
| 3  | Rate My Professors | Student reviews for Professor Cypress (Computer Science)       | documents/Professor_Cypress.txt       |
| 4  | Rate My Professors | Student reviews for Professor Dogwood (Biology)                | documents/Professor_Dogwood.txt       |
| 5  | Rate My Professors | Student reviews for Professor Evergreen (Biology)          | documents/Professor_Evergreen.txt |
| 6  | Rate My Professors | Student reviews for Professor Foxglove (Biology)              | documents/Professor_Foxglove.txt     |
| 7  | Rate My Professors | Student reviews for Professor Ginkgo (Mathematics)        | documents/Professor_Ginkgo.txt   |
| 8  | Rate My Professors | Student reviews for Professor Hawthorn (Mathematics)           | documents/Professor_Hawthorn.txt      |
| 9  | Rate My Professors | Student reviews for Professor Ironwood (Mathematics)           | documents/Professor_Ironwood.txt      |
| 10 | Rate My Professors | Student reviews for Professor Juniper (Mathematics)            | documents/Professor_Juniper.txt       |

---

## Chunking Strategy

<!-- Describe your chunking approach with enough specificity that someone else could reproduce it.
     Include:
     - Chunk size (characters or tokens) and why that size fits your documents
     - Overlap size and why (or why not) you used overlap
     - Any preprocessing you did before chunking (e.g., stripping HTML, removing headers)
     - What your final chunk count was across all documents -->
     
 Input Document Format

 Our input documents are structured review documents for professors at Mcneese State University. One Text file for each professor.
 Each file is split into two sections:

 First section: [A header Block] contains aggregate information including 
 -professor name
 -department
 -Overall Rating
 -Difficulty Score
 -A would take again percentage 
 -A brief summary
 Second section: [Individual review section]
 contains individual reviews by students each review being separated by a delimiter {----}.


**Chunk size:**
One review per chunk (Average 100-300 Tokens)
**Overlap:**
0 tokens
No Overlap
**Why these choices fit your documents:**
we are dealing with reviews by students, each review is a self contained opinion hence we chunk at the delimiter rather than a fixed size. Reviews are under the token limit of our embedding model which means there is no reason to split the data.Overlap is 0 because mixing reviews from different students will affect the data quality.

Noise filter: A chunk is kept only if it contains at least 15 words. This ensures genuinely empty or meaningless reviews are dropped while preserving all substantive content regardless of the specific words used. The keyword-based approach was abandoned because plural forms, synonyms, and unexpected phrasing caused important chunks to be silently dropped.

Professor name handling: Professor name is stored in metadata only — it is NOT injected into the chunk text. Injecting the name into chunk text skews semantic embeddings toward the name string rather than review content. All professor-level filtering is handled exclusively at the ChromaDB metadata layer.

Each chunk is stored in ChromaDB with the following metadata fields: professor, department, course, date, rating.

**Final chunk count:**
141 chunks across 10 professors
---

## Embedding Model

<!-- Name the embedding model you used and explain your choice.
     Then answer: if you were deploying this system for real users and cost wasn't a constraint,
     what tradeoffs would you weigh in choosing a different model?
     Consider: context length limits, multilingual support, accuracy on domain-specific text,
     latency, and local vs. API-hosted. -->

**Model used:**
all-MiniLM-L6-v2 via sentence-transformers

**Production tradeoff reflection:**

- context: The embedding model that we are currently using is a general purpose model. A model fine tuned in educational or review content would work better as it would be more efficient in handling academic jargon and course content and codes.
- Length: The embedding model has a token limit of 512 tokens. It should be able to handle review based input chunks in most cases but will fail to handle longer content.
- Latency: It is possible to run locally for one user but would require an API Hosted model for concurrent users.

---

## Grounded Generation

<!-- Explain how your system enforces grounding — how does it prevent the LLM from answering
     beyond the retrieved documents?
     Describe both your system prompt (what instruction you gave the model) and any structural
     choices (e.g., how you formatted the context, whether you filtered low-relevance chunks).
     Do not just say "I told it to use the documents" — show the actual instruction or explain
     the mechanism. -->

**System prompt grounding instruction:**
The file metadata embedded into each chunk is passed as context to the LLM. which gives it structured facts to cite.
Before doing anything else each query is classified into a professor or class query. This helps taper the semantic search process to more relevant chunks. 
Strict instructions are provided in the genrate.py Script as a prompt which is passed to the LLm.
STRICT GROUNDING RULES:
- Answer ONLY using the information provided in the retrieved reviews below.
- Do NOT use your general training knowledge about professors, universities, or teaching.
- If the retrieved reviews do not contain enough information to answer the question, say exactly:
  "I don't have enough information in the current reviews to answer that question."
- Do NOT make up or infer anything not explicitly stated in the reviews.
- Do NOT give advice beyond what the reviews actually say.
**How source attribution is surfaced in the response:**

Strict instructions are provided in the genrate.py Script as a prompt which is passed to the LLm.
SOURCE ATTRIBUTION RULES:

- After your answer, always include a "Sources:" section.
- List each review you drew from, formatted as:
  - [Professor Name] | [Course] | [Date] | Rating: [X/5]
- Only list sources you actually used in your answer.

Keep your answer clear, helpful, and concise.
---

## Evaluation Report

<!-- Run your 5 test questions from planning.md through your system and record the results.
     Be honest — a partially accurate or inaccurate result that you explain well is more
     valuable than a suspiciously perfect result. -->

| # | Question | Expected answer | System response (summarized) | Retrieval quality | Response accuracy |
|---|----------|-----------------|------------------------------|-------------------|-------------------|
| 1 | Does Juniper give partial credit on exams? |Yes, multiple reviews confirm he gives partial credit if you get any part of a problem correct | System confrimed that partial credit does exist but noted that it is stated in a general context not specifically about exam |Relevant |Partially accurate - it states that partial credit is given , buthedged on whether it applies specifically on exams. This depicts that the response are grounded but are strictly tied to the input data in the chunks.|
| 2 |What Strategies should i follow to do good in Professor Alder's classes? | Copy everything she writes on the slides, read the textbook chapters, and print everything since tests are open note|Copy everything she writes, read chapters to understand material, print everything since tests are open notes/open everything, and keep group projects simple | Relevant| Accurate - output matches the expected output and adds additional helpful information.|
| 3 |Who should i prefer taking CSCI901 with? | Students strongly prefer Cypress — praised for clear lectures and caring attitude, over Birch|Reterived only the reviews from Birch CSCI901.The output summarizes those reviews but provides no suggestion for taking the class with Cypress. | off-target - Only retrieved chuncks related to Birchs CSCI901 and left out the chucks corresponding to Cypress's CSCI901. This could be because fo the fact Birch has more relevant chunks (Chucks have a lower distance for seemantic search) or the differnece in the volume of relevant chunks for Cypress|Partially correct - The information provided for Birch's CSCI901 is relevant but Cypress is Completely missed due to chunk retrieval failure. |
| 4 |is Cypress strict about in-class work and will he grade you badly if you skip? | Attendance is effectively mandatory — missing easy in-class assignments hurts your grade significantly, but his overall grading is generous and he has allowed midterm retakes| The system returns info from the chunks explaining how there is a lot of high credit things that need the students to actively particcipate in the class|Relevant |accurate |
| 5 | Should I go through past quizzes and exams to prepare for Birch's final?| Yes — students report her final contains the exact same questions as previous quizzes, so studying past quizzes is the most effective preparation strategy| Yes, go through past quizzes and exams — the final contains the exact same questions| relevant|accurate |

**Retrieval quality:** Relevant / Partially relevant / Off-target  
**Response accuracy:** Accurate / Partially accurate / Inaccurate

---

## Failure Case Analysis

<!-- Identify at least one question where retrieval or generation did not work as expected.
     Write a specific explanation of *why* it failed, tied to a part of the pipeline.

     "The answer was wrong" is not an explanation.

     "The relevant information was split across a chunk boundary, so retrieval returned
     only half the context — the model didn't have enough to answer correctly" is an explanation.

     "The embedding model treated the professor's nickname as out-of-vocabulary and returned
     results from an unrelated review" is an explanation. -->

**Question that failed:**
Who should I prefer taking CSCI901 with?
**What the system returned:**
The system returned only reviews from Birch completely missing Cypress.It provided a detailed conclusion of the negative reviews for Birch but failed to provide the suggestion for Cypress.
**Root cause (tied to a specific pipeline stage):**
The failure is in the retrieval stage. detect_query_type() in embed_and_retrieve.py picked up CSCI901 as a course code and filtered ChromaDB strictly by that course metadata field. Cypress's reviews were ingested under CSCI902 and CSCI903 — he has no chunk tagged CSCI901. So his chunks never entered the candidate pool and semantic search had nothing to rank against Birch.
**What you would change to fix it:**
Add a professor-to-course mapping at ingestion time so that comparative queries can retrieve by professor name in addition to course code. Alternatively, inject cross-reference context into the summary chunks (e.g. "students compared this professor to Cypress for CSCI901") so semantic similarity can surface the connection even without a matching metadata field.

---

## Spec Reflection

<!-- Reflect on how planning.md shaped your implementation.
     Answer both questions with at least 2–3 sentences each. -->

**One way the spec helped you during implementation:**
Writing down the professor name handling decision before coding saved me from a bug I wouldn't have noticed until retrieval. If the name was injected into chunk text, embeddings would pull toward the name string instead of the review content. Having it in planning.md meant it was applied consistently in ingest_and_chunk.py from the start rather than fixed later.
**One way your implementation diverged from the spec, and why:**
The spec described a keyword-based noise filter that kept chunks only if they contained a numeric rating, a course code, or a domain/sentiment keyword. During Milestone 3 implementation this was abandoned after it silently dropped a substantive Birch review that contained no trigger keywords. The filter was replaced with a simple 15-word minimum count, which preserved all meaningful reviews without risk of false negatives. The planning.md was updated to document this change.
---

## AI Usage

<!-- Describe at least 2 specific instances where you used an AI tool during this project.
     For each: what did you give the AI as input, what did it produce, and what did you
     change, override, or direct differently?

     "I used Claude to help me code" is not sufficient.
     "I gave Claude my Chunking Strategy section from planning.md and asked it to implement
     chunk_text(). It returned a function using a fixed character split. I overrode the
     chunk size from 500 to 200 because my documents are short reviews, not long guides." -->

**Instance 1**

- *What I gave the AI:*
The Chunking Strategy section from planning.md, a sample professor .txt file (Professor_Dogwood.txt), and a request to implement ingest_and_chunk.py with a --- delimiter split, metadata-only professor name handling, and the keyword-based noise filter.
- *What it produced:*
A working ingestion script with parse_header(), parse_review_block(), and a keyword-based passes_noise_filter() function.
- *What I changed or overrode:*
After running the script and finding that the keyword filter silently dropped a valid Birch review, I replaced the keyword filter with a 15-word minimum count filter and updated planning.md to reflect the change.

**Instance 2**

- *What I gave the AI:*
The completed ingest_and_chunk.py, the Retrieval Approach section from planning.md, and a request to implement embed_and_retrieve.py using all-MiniLM-L6-v2 and ChromaDB with 5 metadata fields, cosine distance, and query type detection.
- *What it produced:*
A retrieval pipeline with embed_and_store(), detect_query_type(), is_out_of_scope(), and retrieve() using L2 distance (ChromaDB default).
- *What I changed or overrode:*
After running evaluation queries and finding distance scores above 0.5 (failing the checkpoint requirement), I directed the switch from L2 to cosine distance by adding hnsw:space: cosine to the ChromaDB collection metadata, which brought scores into the expected range.

**Sample Chunks**

The following are 5 representative chunks from the ingestion pipeline, drawn from different professors and departments.
Chunk 1 — Source: documents/Professor_Dogwood.txt

Professor: Professor Dogwood | Department: Biology | Course: BIOL225 | Date: Apr 28th, 2026 | Rating: 5.0
Text: "Dr. Dogwood is genuinely one of my favorite professors I have ever had. I took him for A&P 225 lab and lecture; I made a 90 in lecture and about a 94 in lab. I enjoyed having him as a professor to the point where I chose an early (8 am) class to have him as my lab instructor for 226 A&P (85.45)— these are not easy courses, but he makes it possible."

Chunk 2 — Source: documents/Professor_Evergreen.txt

Professor: Professor Evergreen | Department: Biology | Course: BIOL101 | Date: Jan 13th, 2025 | Rating: 1.0
Text: "Was a hassle to deal with. I've never seen more unreasonable and uncooperative online policies. And when you ask a genuine question she assumes that you are being problematic. Overall, a teacher I wouldn't take but that's just me."

Chunk 3 — Source: documents/Professor_Hawthorn.txt

Professor: Professor Hawthorn | Department: Mathematics | Course: STAT231 | Date: May 3rd, 2024 | Rating: 2.0
Text: "Ms. Hawthorn's online stats lectures were impressively organized, yet the grading system is heavily flawed and the worst I've seen since beginning college. Your grade solely relies on 3 tests, neglecting the MANY hours spent on homework assignments and quizzes. Despite this flaw, she's still a solid choice for stats instruction, worth considering."

Chunk 4 — Source: documents/Professor_Hawthorn.txt

Professor: Professor Hawthorn | Department: Mathematics | Course: STAT231 | Date: May 16th, 2012 | Rating: 5.0
Text: "Great professor! I dropped this class with a different professor last semester because I was in danger of failing it. Retook it the next semester with Mrs. Hawthorn and passed with an A. She was able to explain things so that they made sense. I would highly recommend her to anyone needing to take Statistics."

Chunk 5 — Source: documents/Professor_Foxglove.txt

Professor: Professor Foxglove | Department: Biology | Course: RADS921 | Date: Dec 10th, 2022 | Rating: 5.0
Text: "Didn't know what to expect with this class, but passed with an A easily. 4 tests and 5-6 HW assignments that are easy to complete. Tests come straight from the PowerPoints and she gives study guides that let you know exactly what to study for!"

---

## Retrieval Test Results

**Query 1: "Does Juniper give partial credit on exams?"**

| Rank | Professor | Course | Date | Distance | Relevant? |
|------|-----------|--------|------|----------|-----------|
| 1 | Professor Juniper | MATH912 | May 11th, 2021 | 0.5422 | Yes |
| 2 | Professor Juniper | MATH914 | Dec 9th, 2024 | 0.5801 | Yes |
| 3 | Professor Juniper | MATH911 | Dec 11th, 2025 | 0.5918 | Yes |
| 4 | Professor Juniper | MATH913 | Jun 2nd, 2022 | 0.5946 | Yes |
| 5 | Professor Juniper | MATH913 | Apr 3rd, 2023 | 0.6112 | Yes |

All 5 chunks are relevant — the professor filter correctly narrowed retrieval to only Juniper reviews. Result 3 is the most directly relevant, containing the explicit partial credit statement. Results 1, 2, 4, and 5 provide supporting context about his teaching style and exam patterns.

---

**Query 2: "Who should I prefer taking CSCI901 with?"**

| Rank | Professor | Course | Date | Distance | Relevant? |
|------|-----------|--------|------|----------|-----------|
| 1 | Professor Birch | CSCI901 | Mar 9th, 2025 | 0.6434 | Partially |
| 2 | Professor Birch | CSCI901 | Jan 28th, 2025 | 0.7863 | Partially |
| 3 | Professor Birch | CSCI901 | Oct 4th, 2024 | 0.8536 | Partially |
| 4 | Professor Birch | CSCI901 | Jan 2nd, 2025 | 0.8734 | Partially |
| 5 | Professor Birch | CSCI901 | Apr 29th, 2024 | 0.8799 | Partially |

Retrieval filtered by course code CSCI901 correctly, but all 5 results are Birch only. Cypress has no chunks tagged CSCI901 in the dataset so he never entered the candidate pool. This is the known failure case documented in the Failure Case Analysis section.

---

**Query 3: "Should I go through past quizzes and exams to prepare for Birch's final?"**

| Rank | Professor | Course | Date | Distance | Relevant? |
|------|-----------|--------|------|----------|-----------|
| 1 | Professor Birch | CSCI901 | Apr 29th, 2024 | 0.4479 | Yes |
| 2 | Professor Birch | CSCI905 | May 8th, 2024 | 0.4744 | Yes |
| 3 | Professor Birch | CSCI901 | Jan 28th, 2025 | 0.6347 | Yes |
| 4 | Professor Birch | CSCI901 | Mar 9th, 2025 | 0.7353 | Yes |
| 5 | Professor Birch | CSCI904 | Sep 26th, 2024 | 0.745 | Yes |

All 5 chunks are Birch reviews. Result 3 is the key chunk — it explicitly states the final contains the exact same questions as past quizzes. The professor filter correctly scoped retrieval to Birch only, and the lowest distance score (0.4479) confirms strong semantic match.

---

**Example Responses**
- Example 1 — Working response with source attribution
Query: "Should I go through past quizzes and exams to prepare for Birch's final?"
Response:

Yes, you should go through past quizzes and exams to prepare for Birch's final, as the final exam contains the exact same questions.
Sources:

Professor Birch | CSCI901 | Jan 28th, 2025 | Rating: 5.0/5


- Example 2 — Working response with source attribution
Query: "What strategies should I follow to do good in Professor Alder's classes?"
Response:

To do well in Professor Alder's classes, it is suggested to copy everything she writes, pay slight attention, and read the chapters to understand the material. Additionally, for tests, they are open notes and open everything, so printing everything might be helpful. For group projects, keeping it simple is recommended, as she likes simple projects.
Sources:

Professor Alder | CSCI410 | Dec 4th, 2022 | Rating: 3.0/5
Professor Alder | CSCI410 | Sep 12th, 2019 | Rating: 1.0/5


- Example 3 — Out-of-scope query showing refusal
Query: "What do students think of Professor Johnson?"
Response:

I don't have reviews for that professor in the current dataset.

The out-of-scope handler in embed_and_retrieve.py catches unrecognized professor names before retrieval runs, so no hallucinated response is generated.

**Query Interface**
The UI runs on Gradio at localhost:7860 when you launch generate.py.
Input:

A text box where you type your question in plain english. There are also example chips below the box if you don't know where to start.

Output:

Answer — the response from the LLM, grounded only in the retrieved reviews.
Retrieved From — shows every chunk that was pulled for that query, listed as Professor | Course | Date | Rating so you can see exactly where the answer came from.

Sample interaction:

Input: Does Juniper give partial credit on exams?
Answer: According to one review, Professor Juniper gives partial credit if you get anything on the problem correct, but it does not specifically state that this is for exams. It is mentioned in the context of the course in general.
Sources:

Professor Juniper | MATH911 | Dec 11th, 2025 | Rating: 4.0/5

Retrieved From:

Professor Juniper | MATH912 | May 11th, 2021 | Rating: 5.0/5
Professor Juniper | MATH914 | Dec 9th, 2024 | Rating: 5.0/5
Professor Juniper | MATH911 | Dec 11th, 2025 | Rating: 4.0/5
Professor Juniper | MATH913 | Jun 2nd, 2022 | Rating: 5.0/5
Professor Juniper | MATH913 | Apr 3rd, 2023 | Rating: 5.0/5