# MORP — Embodied AI Survey Writing Project

A research writing project for producing comprehensive survey papers on **Embodied Artificial Intelligence**. The repository includes structured LaTeX paper drafts, LLM-assisted chapter-level evaluation scores, an annotated reference collection, and reusable writing prompts for AI-assisted academic authoring.

---

## Project Structure

```
MORP-main/
├── articles/                        # LaTeX survey paper drafts
│   ├── MORP Review/
│   │   ├── embodied_ai_survey.tex   # "Toward General-Purpose Physical Intelligence"
│   │   └── references.bib          # Bibliography
│   └── DeepResearch Review/
│       └── claude_think.tex         # "Embodied Intelligence: Foundations, Advances, and Open Challenges"
│
├── LLM_scores/                      # LLM-based chapter-level quality evaluations
│   ├── Analysis_MORP.md             # Analytical depth scores for MORP Review
│   ├── Analysis_DeepResearch.md     # Analytical depth scores for DeepResearch Review
│   ├── coverage_MORP.md             # Coverage scores for MORP Review
│   ├── coverage_DeepResearch.md     # Coverage scores for DeepResearch Review
│   ├── Logic_MORP.md                # Logic & argumentation scores for MORP Review
│   ├── Logic_DeepResearch.md        # Logic & argumentation scores for DeepResearch Review
│   ├── struct_MORP.md               # Structure scores for MORP Review
│   └── struct_DeepResearch.md       # Structure scores for DeepResearch Review
│
├── mds/                             # Reference materials and writing guides
│   ├── all_papers.md                # Annotated bibliography (Books, Surveys, Embodied Agent, etc.)
│   ├── more_articles.md             # 2025–2026 advances: VLA models, manipulation, datasets
│   ├── CLAUDE.md                    # Survey paper writing style guide
│   └── IMPLEMENT.md                 # Six-layer writing framework and section outlines
│
├── prompts/                         # Reusable prompts for AI writing tools
│   ├── prompt_bib.md                # Bibliography generation prompt
│   ├── prompt_CLAUDE.md             # Claude-specific writing prompt
│   ├── prompt_human_like.md         # Human-like academic writing prompt
│   ├── prompt_KUANGJIA.md           # Framework/outline generation prompt
│   ├── prompt_perplexity.md         # Perplexity research prompt
│   ├── prompt_writing.md            # General academic writing prompt
│   ├── prompt_zotero.md             # Zotero reference import prompt
│   └── score/                       # LLM scoring prompts
│       ├── deep.md                  # Analytical depth scoring rubric
│       ├── logic.md                 # Logic scoring rubric
│       ├── more.md                  # Coverage scoring rubric
│       └── structure.md             # Structure scoring rubric
├── claude.jpg                       # Example picture
├── Embodied_AI_Final.pdf            # MORP paper, where MORP Review in it
└── readme.md
```

---

## Survey Papers

### 1. MORP Review — `articles/MORP Review/`

**Title:** *Toward General-Purpose Physical Intelligence: A Comprehensive Survey on Embodied Artificial Intelligence*

Organizes embodied AI through a **six-layer architectural framework**:

| Layer | Topic |
|---|---|
| 1 | Embodied Robots — physical substrates (manipulators, wheeled, legged, humanoid) |
| 2 | Embodied Simulators — virtual training environments |
| 3 | Embodied Perception — active exploration, VLN, multi-modal sensing |
| 4 | Embodied Interaction — manipulation, grasping, human-robot collaboration |
| 5 | Embodied Agents — foundation models, VLA models, hierarchical planning |
| 6 | Sim-to-Real Adaptation — world models, domain randomization, transfer learning |

### 2. DeepResearch Review — `articles/DeepResearch Review/`

**Title:** *Embodied Intelligence: Foundations, Advances, and Open Challenges*

Covers conceptual and biological foundations through modern VLA architectures, organized around learning paradigms, perception, planning, simulation, foundation models, and application domains. Emphasizes open challenges such as sample efficiency, long-horizon reasoning, and safety.

---

## LLM Evaluation Scores

Each paper has been evaluated per chapter across four dimensions by an LLM judge:

| Dimension | Description |
|---|---|
| **Analysis** | Depth of critical analysis and theoretical insight |
| **Coverage** | Breadth and completeness of topic coverage |
| **Logic** | Quality of argumentation and causal reasoning |
| **Structure** | Organization, flow, and section coherence |

Scores are stored as Markdown files in `LLM_scores/` for both the MORP Review and DeepResearch Review.

---

## Reference & Writing Resources

- **`mds/all_papers.md`** — Annotated bibliography organized by category (Books & Surveys, Embodied Agent, Manipulation & Control, Navigation, Perception, Sim-to-Real, etc.)
- **`mds/more_articles.md`** — Detailed review of 2025–2026 advances covering VLA models (OpenVLA, RT-X, π0, GR00T N1, Gemini Robotics), manipulation datasets (Open X-Embodiment, DROID, RH20T, EgoDex), and sim-to-real transfer
- **`mds/CLAUDE.md`** — Writing style guide: recommended paper structure, sentence patterns, citation formatting, table/figure conventions
- **`mds/IMPLEMENT.md`** — Section-by-section writing framework with content outlines

---

## Prompts

The `prompts/` directory contains reusable prompt templates for AI-assisted academic writing tasks:

- Literature search and bibliography formatting
- Outline and framework generation
- Human-like academic writing style
- LLM-based paper scoring across four dimensions

---

## Key Topics Covered

- Vision-Language-Action (VLA) models
- Multi-modal large models for robotics
- Embodied perception (active exploration, VLN, tactile/audio sensing)
- Dexterous manipulation and grasping
- Hierarchical task planning with LLMs
- Physics simulation and sim-to-real transfer
- World models and latent dynamics
- Humanoid and legged robot platforms
- Benchmark datasets and evaluation metrics

## Quick Start

The following instructions use Windows as the reference environment.

### 1. Install Claude Code (MCP Client)

Install [Node.js](https://nodejs.org/en/download) first, then run:

```bash
npm install -g @anthropic-ai/claude-code
```

Launch Claude Code from the terminal:

```bash
claude
```

On first launch, authenticate your account inside the Claude Code interface:

```
/login
```

### 2. Install MCP Servers

This project integrates three MCP servers to support literature management and research:

| Server | Repository | Purpose |
|--------|------------|---------|
| **Zotero MCP** | [cookjohn/zotero-mcp](https://github.com/cookjohn/zotero-mcp) | Access and query your Zotero library |
| **arXiv MCP** | [blazickjp/arxiv-mcp-server](https://github.com/blazickjp/arxiv-mcp-server) | Search and retrieve arXiv papers |
| **Perplexity MCP** | [perplexityai/modelcontextprotocol](https://github.com/perplexityai/modelcontextprotocol) | Web-grounded research queries |

Follow the installation instructions in each repository, then verify all servers are registered:

```bash
claude mcp list
```

### 3. Configure Zotero and Start Writing

Once your Zotero library is connected, use the prompt templates in `prompts/` to guide Claude through literature review, outline generation, bibliography formatting, and academic writing. See the example interaction below:

![claude](claude.png)

