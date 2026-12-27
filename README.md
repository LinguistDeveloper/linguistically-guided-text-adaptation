# Spanish Plain-Language Adaptation: Linguistic Pattern Matching and LLM Guidance

A proof-of-concept experiment investigating whether **linguistically selected reformulation examples and targeted instructions** can improve the plain-language (PL) adaptation of Spanish clinical texts.

The project combines rule-based linguistic analysis using spaCy with a general-purpose large language model (LLM). Rather than fine-tuning the model, it investigates whether examples selected according to the syntactic and morphological characteristics of the incoming text can guide the model towards an appropriate reformulation.

The current implementation uses `openai/gpt-oss-20b` through the Groq API. No task-specific fine-tuning has been performed, no model adapter has been loaded, and no local GPU is required.

## Scope

The proof of concept focuses on two of several possible types of plain-language adaptation:

| Adaptation type | Linguistic category | Example transformation |
| --- | --- | --- |
| Syntactic / phraseological simplification | Expressions of uncertainty (`incertidumbre`) | *No se descarta una infección.* → *Es posible que haya una infección.* |
| Syntactic / phraseological simplification | Clinical observation (`observación clínica`) | *Se objetiva una mejoría sintomática.* → *Se observa que los síntomas han mejorado.* |
| Nominalisation reduction | Action-denoting nominalisations (`nominalización`) | *Tras la suspensión de la medicación.* → *Después de suspender la medicación.* |

The examples illustrate the intended transformations while preserving the original clinical meaning, temporal relationships, polarity and degree of certainty. The aim is to demonstrate the mechanism using a limited set of constructions before extending it to a wider range of PL adaptation types.

## Experimental Pipeline

| Phase | Description | Status |
| --- | --- | --- |
| **1. Linguistic analysis** | Identify relevant constructions in the incoming text using spaCy | Implemented |
| **2. Example retrieval** | Select reformulation examples using category-specific linguistic features | Implemented |
| **3. Baseline adaptation** | Generate an adaptation using a general PL prompt | Implemented |
| **4. Corrective intervention** | Reanalyse the baseline and provide targeted guidance where required | Implemented; further testing required |
| **5. Evaluation** | Compare the original, baseline and final adaptation | Diagnostic comparison implemented; systematic evaluation planned |

```text
Original Spanish clinical text
            │
            ├────────────────────────┐
            ▼                        ▼
   spaCy pattern matching     Baseline LLM adaptation
            │                        │
            ▼                        ▼
   Linguistic feature          spaCy reanalysis
   extraction                        │
            │                   Pattern detected?
            ▼                    │           │
   Matching examples            Yes          No
            │                    │           │
            └───────────────► Corrective     │
                              LLM prompt     │
                                 │           │
                                 ▼           ▼
                            Final adaptation
                                 │
                                 ▼
                         Diagnostic comparison
```

The original and baseline texts are retained so that any changes made during corrective intervention can be examined independently.

---

## Phase 1 — Linguistic Analysis

The linguistic resource defines three categories, each containing one or more spaCy token patterns, a reformulation instruction and paired source/target examples.

For example, the uncertainty pattern recognises variants of *no se descarta*, *no se puede descartar* and *no cabe excluir*. Lemma-based matching allows the pattern to recognise different inflected forms without listing every possible verb form.

The nominalisation pattern currently identifies a preposition, an optional determiner, a noun and a second preposition:

```python
[
    {"POS": "ADP"},
    {"POS": "DET", "OP": "?"},
    {"POS": "NOUN"},
    {"POS": "ADP"}
]
```

A pattern match identifies a **candidate for review**, not necessarily a construction that requires modification.

## Phase 2 — Linguistically Informed Example Retrieval

The current resource contains **16 reformulation example pairs**: five for uncertainty, three for clinical observation and eight for nominalisation, including an unchanged negative example.

Both the incoming text and the source side of the examples are analysed using the same spaCy pipeline. Features are extracted from matched spans and compared within the relevant category.

| Category | Features used for example selection |
| --- | --- |
| Uncertainty | Tense and mood of the first finite verb or auxiliary |
| Clinical observation | Tense and mood of the first finite verb or auxiliary |
| Nominalisation | Lemma of the first preposition in the matched span |

For instance, *tras la administración del tratamiento* can retrieve the example *Tras la suspensión de la medicación* → *Después de suspender la medicación*, despite the different nouns, because the two constructions share the initial preposition *tras*.

The objective is to retrieve examples that demonstrate a transferable linguistic transformation rather than merely contain similar vocabulary. Retrieval is rule-based and does not currently use embeddings or a vector database.

## Phases 3 and 4 — Baseline Adaptation and Corrective Intervention

The baseline is generated using a general PL prompt, without category-specific instructions or retrieved examples. The resulting text is then analysed using the same spaCy matcher.

If a registered pattern is detected, the notebook builds a second prompt containing:

- The original clinical text.
- The baseline adaptation.
- The expressions flagged for review.
- The relevant category-specific instructions.
- The examples selected from the original text for those categories, where available.

The LLM receives this prompt as a new API request and is asked to return the complete revised text, preserving the parts of the baseline that are already appropriate. If no pattern is detected in the baseline, the initial adaptation is retained without making a second API call.

The current workflow performs at most one corrective intervention. spaCy identifies candidates, Python selects the examples and assembles the prompt, and the LLM performs the actual reformulation.

### Default test input

```text
Tras la administración del tratamiento, no se evidenció ninguna infección.
```

This sentence was selected because it combines a nominalisation and a clinical observation construction. It makes it possible to investigate whether the model handles the two independently and whether guidance is needed for either.

---

## Phase 5 — Evaluation

**Status: Proof of concept; systematic evaluation not yet completed.**

In an earlier exploratory run using *Tras la administración del tratamiento.*, the retrieval mechanism selected the example beginning *Tras la suspensión de la medicación.* The baseline already avoided the detected nominalisation pattern, so no additional correction was requested.

This illustrates the decision mechanism: no second API call is made when the detector finds no matching construction. It does not demonstrate that example-guided correction improves adaptation quality.

The final notebook displays the original text, baseline adaptation and final adaptation, and uses spaCy to report any remaining candidate constructions. Pattern counts are diagnostic only. For example, *En la habitación del paciente* matches the broad nominalisation pattern despite being an appropriate unchanged expression, and a simple observation verb such as *observar* is also included in the observation pattern.

A more rigorous evaluation will compare three configurations on the same held-out texts:

1. General PL prompting (baseline).
2. Corrective prompting with category-specific instructions only.
3. Corrective prompting with category-specific instructions and linguistically matched examples.

Qualitative evaluation should consider comprehensibility, preservation of clinical information, uncertainty, temporal relationships and polarity, as well as errors introduced during correction. This experiment is not a validated clinical adaptation system.

## Potential Applications in Second Language Acquisition

Although the current proof of concept focuses on the plain-language adaptation of Spanish clinical texts, the underlying methodology is not domain-specific.

A potential further application is the adaptation of texts for second language learners according to the Common European Framework of Reference for Languages (CEFR).

Linguistic patterns could be defined to identify grammatical, syntactic and lexical constructions that may be inappropriate for a given proficiency level. Level-appropriate reformulation examples could then be retrieved and used to guide the LLM towards an adaptation suitable for the intended learner.

This approach could have applications in intelligent computer-assisted language learning (ICALL), educational NLP, graded reading materials and the automatic adaptation of authentic texts to different proficiency levels.

CEFR-aligned adaptation remains a proposed extension of the methodology and has not yet been implemented or evaluated.

## Current Implementation and Next Steps

The annotated notebook implements the complete baseline-first workflow, including the conditional corrective prompt, and documents how to add new linguistic categories and feature strategies.

Further development will focus on:

- Extending the linguistic resource to additional PL adaptation types and variants.
- Refining nominalisation detection using finite lists of relevant preposition and action-denoting noun lemmas, while testing coverage and false positives.
- Investigating additional features for example selection, such as polarity and multiword connectors.
- Expanding the worked example resource and testing on previously unseen source sentences.
- Evaluating whether example-guided intervention provides a consistent benefit beyond general or instruction-only prompting.

## Running the Notebook

**Implementation:** [`PL_Adaptation_Proof_of_Concept_Annotated.ipynb`](PL_Adaptation_Proof_of_Concept_Annotated.ipynb)

In a Python/Jupyter environment, install the dependencies and the Spanish spaCy pipeline:

```bash
python -m pip install spacy groq notebook
python -m spacy download es_core_news_md
```

Open the notebook and execute the cells in order. Change `source_text` in Step 2 to test a different input. A valid Groq API key and network access are required. The notebook reads the key from `GROQ_API_KEY` or requests it via a hidden input prompt; do not commit credentials to the repository.

The linguistic analysis runs locally, while model inference runs remotely. Use synthetic or authorised, appropriately de-identified clinical text, as the text is sent to the hosted API.

The notebook is provided with cleared outputs; the annotated version and revised default input have not yet been independently rerun end to end against the live API.
