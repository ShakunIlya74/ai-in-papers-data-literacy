# Project Topic
How far has AI-assisted writing spread across scientific domains and how is it perceived?

# Data Sources
- **arXiv, bioRxiv, medRxiv and ChemRxiv:** Existing coverage of approximately 4+ million papers, with titles, abstracts, authors, PDF links, publication venues and citations where available.

- **Conference proceedings and OpenReview:** Accepted-paper proceedings from around 20
leading CS/ML conferences. Target comparisons include ICLR, NeurIPS, ICML, CVPR and
ACL. OpenReview provides some public rejected submissions, reviews and decisions. Official
conference records provide tracks and awards, including CVPR Best Paper, NeurIPS Best
Paper and ICLR Outstanding Paper awards.

- **Scholar Inbox Dataset:** Paper metadata accompanied by extracted key abstract sentences,
transformer embeddings for similarity search and clustering, and LLM-generated topics, key-
words and summaries. The dataset also includes anonymised reads, likes, dislikes and collec-
tions from approximately 20,000 active users, together with recommender models predicting
user-paper relevance.
Since Ilia is part of the Scholar Inbox team, we have access to the latest data from the platform.

- **Semantic Scholar:** approximately 300 million paper records plus author metadata. A noisy
supplementary source requiring coverage and quality checks before use.

- **Paper Copilot:** supplementary conference paper lists, acceptance statistics, tracks and
awards where available.

# Analysis pipeline
### 1. AI Detection
Use or finetune an LLM text-detector (e.g. *Binoculars, Hans et al., 2024*) to estimate the extend of LLM usage for a single paper (LLM-text score).

### 2. Sanity Check and Data Cleaning (if necessary)
Check wether the LLM-text Detection works as intended by comparing the post GPT release scores with pre-GPT scores.
Further there is to check wether the detector doesn't confuse papers on the topic of LLM text generation with LLM generated papers - since these papers will most likely include a lot of the vocabulary that is related to LLM generated text (lexical leakage).
If papers on the topic of LLM generated text are generally scored much higher than the rest we might have to drop them from the further analysis.

### 3. Correlation analysis with success markers
Correlate the LLM-text score inependently with markers of success like citations, likes & dislikes from ScholarInbox, Conference acceptance tier (Reject, Poster, Spotlight, Oral) and Awards.

# Alternative Analysis
If LLM-text detection on the individual paper level proves to be too inaccurate or too computationally complex, we intend to switch to a group-level analysis (like in *Liang et al., 2024*). 
Hereby we would first group papers according to different levels of a certain success metric, calculate an LLM-text score for each group and then compare these scores between groups. Similar to the other pipeline we would apply this approach for the different success metrics independently.

Github Repository: https://github.com/ShakunIlya74/ai-in-papers-data-literacy
