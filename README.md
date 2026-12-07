# 2025_Fall

Academic repository for Fall 2025 semester courses and learning materials.

## Courses

###  TAICA_DataMining
Data mining techniques, algorithms, and applications in modern data science.

###  TAICA_Natural_Language_Processing
Natural language processing fundamentals, techniques, and real-world applications.

###  TAICA_GenAI
Generative artificial intelligence models, techniques, and ethical considerations.

###  Seminar
Research presentations, discussions, and academic discourse sessions.

###  Academic_Research_Ethics
Principles of ethical research conduct, integrity, and responsible scholarship.

###  KMU_AI_Applications
KMU AI-applications master's course — weekly labs, Gradio/OpenAI apps, LangChain RAG builds.

## Usage

**`notebooks/`** holds the actual Colab notebooks for each course — 50 of them, merged
in from what used to be a separate `colab-archive` repository. A sibling `scratch/`
holds `Untitled*` notebooks that belong to that course but have no clear topic.
`.notebook-provenance.json` at the repo root records which Google account each notebook
came from (`ireneyu1130` personal, or `u114577002` KMU).

| Course | notebooks | scratch |
|---|---|---|
| `TAICA_Natural_Language_Processing/` | 28 | 5 |
| `TAICA_DataMining/` | 11 | 1 |
| `KMU_AI_Applications/` | 9 | — |

The folders below are the intended structure for non-notebook material and are still
empty:
- **Lecture/**: Course materials and slides
- **Assignments/**: Homework and projects
- **Notes/**: Personal study notes
- **Resources/**: Additional references

> Spring 2026 coursework is elsewhere: the R-statistics midterms in `2026_Spring`,
> and deep learning in `2026_DL_labs` / `DL_labs`.

## Note on credentials

Two notebooks here had secrets pasted into them. Both are redacted in this repository,
but **the originals are still live in Drive/Colab and should be revoked**:

- `TAICA_Natural_Language_Processing/notebooks/` — a Hugging Face token in the three
  `NLP_HW4`/`hw4_complete` notebooks ([revoke](https://huggingface.co/settings/tokens))
- `TAICA_DataMining/notebooks/lab2-emotion/DM2025-Lab2-Master-Phase_2_Bonus__1.ipynb` —
  a Gemini API key assigned straight to `os.environ["GOOGLE_API_KEY"]`, overriding the
  `load_dotenv()` the notebook already does ([revoke](https://aistudio.google.com/apikey))
