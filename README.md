# CodeSentry

### Intelligent code reviews. Your code stays yours.

CodeSentry is a local-first, AI-powered code evaluation service designed to work alongside AI coding agents. It independently evaluates repository changes, identifies actionable issues, and returns evidence-backed findings that the coding agent can use to decide what to fix.

CodeSentry is designed to be **agent-agnostic, repository-aware, and developer-controlled**. Your code remains local, and reviews run using a locally configured model by default.

> **Project status:** Under development.

---

## 1. Why CodeSentry?

AI coding agents can generate and modify code quickly, but generated changes still need reliable evaluation.

Traditional code analysis tools are effective at detecting known patterns and rule violations, but they may miss issues that require understanding interactions across files, application behaviour, and implementation context.

CodeSentry aims to bridge this gap by combining repository intelligence, deterministic evaluation workflows, and local LLM reasoning.

It provides coding agents with an independent evaluation capability without taking control of the development workflow.

## 2. Core Principles

- **Local-first:** Source code and model inference remain local by default.
- **Agent-agnostic:** Designed to integrate with different coding agents.
- **Independent evaluation:** CodeSentry evaluates changes separately from the coding agent that produced them.
- **Evidence-backed findings:** Reported issues must be supported by relevant code evidence.
- **Deterministic workflow:** Review scope, execution stages, validation, and reporting follow a controlled pipeline.
- **Developer-controlled:** CodeSentry reports issues but does not automatically modify code, commit changes, or create pull requests.

## 3. How It Works

CodeSentry integrates with coding agents through the Model Context Protocol (MCP).

The coding agent delegates a review request to CodeSentry. CodeSentry inspects the repository, retrieves relevant context, evaluates the changes, validates its findings, and returns a structured review.

The coding agent remains responsible for deciding how to respond to the findings.

### Review workflow

1. The coding agent requests a review.
2. CodeSentry identifies the project and review scope.
3. Repository and project context are prepared.
4. Relevant code is retrieved using the indexing system.
5. Changes are evaluated for potential issues.
6. Findings are validated against repository evidence.
7. A structured review is returned to the coding agent.

## 4. Review Types

### Pre-commit Review

Evaluates the current working changes before a commit.

The review includes:
- Staged changes.
- Unstaged changes.
- New untracked files.

The review considers the surrounding repository context rather than evaluating changed lines in isolation.

### Pre-PR Review

Evaluates the complete feature branch against its target branch.

The review includes:
- Added files and code.
- Modified files and code.
- Deleted files.
- Renamed files.

The comparison uses the merge base between the feature branch and target branch.

Both review types use the same evaluation engine, with different review scopes and execution settings.

## 5. What CodeSentry Evaluates

The initial release focuses on actionable issues across four categories:

| Category | Scope |
|---|---|
| Correctness | Logic errors, incorrect behaviour, and functional defects |
| Security | Vulnerabilities and unsafe implementation patterns |
| Performance | Inefficient operations and potential performance problems |
| Reliability | Failure conditions, error handling, and stability issues |

CodeSentry intentionally excludes general code-quality suggestions and informational observations from its initial reporting scope.

### Finding severity

| Severity | Meaning |
|---|---|
| Critical | Severe issue requiring immediate attention |
| High | Significant issue with substantial potential impact |
| Medium | Actionable issue with moderate impact |
| Low | Actionable issue with limited impact |

### Review status

- **PASS:** No actionable findings.
- **WARN:** Actionable findings exist, but none meet the failure threshold.
- **FAIL:** At least one Critical or High finding exists.

Each finding includes its title, severity, category, file location, code evidence, explanation, potential impact, and suggested fix direction.

## 6. Finding Lifecycle

CodeSentry tracks findings across successful review runs.

| State | Description |
|---|---|
| New | Finding detected for the first time |
| Existing | Finding remains present from an earlier review |
| Resolved | Previously detected finding is no longer present after a successful relevant review |

Finding identity is initially determined using a deterministic fingerprint based on the issue type and normalized code context.

Review history is retained locally. Failed or cancelled reviews do not change existing finding lifecycle states.

## 7. Repository Intelligence

CodeSentry maintains a local project intelligence workspace inside the repository.

On the first review request, CodeSentry automatically registers the project, creates its workspace, gathers repository context, and starts indexing.

The initial review uses the fast indexing path while the background indexer runs independently. The background index becomes available for review decisions only after indexing completes and validation succeeds.

The workspace is designed to contain:

- Project metadata and configuration.
- Repository indexes and symbol information.
- Project overview and architecture context.
- Coding conventions and relevant project knowledge.
- Review history and execution metadata.
- Local logs and temporary cache data.

### Workspace structure

```text
project/
├── .codesentry/
│   ├── .gitignore
│   ├── config.json
│   ├── project.json
│   ├── index/
│   │   ├── codesentry.db
│   │   ├── symbols/
│   │   └── metadata.json
│   ├── context/
│   │   ├── project-overview.md
│   │   ├── architecture.md
│   │   └── conventions.md
│   ├── cache/
│   └── logs/
├── src/
└── tests/
```

The `.codesentry/.gitignore` file contains:

```gitignore
*
```

This keeps generated CodeSentry workspace contents out of Git without modifying the repository's root `.gitignore`.

The workspace is automatically recreated when CodeSentry initializes a project.

## 8. Local LLM Architecture

CodeSentry uses a locally hosted language model for reasoning-intensive code evaluation.

The model runtime is separated from the evaluation engine through a runtime adapter. This keeps the review pipeline independent of the selected model-serving technology.

Potential model candidates include:

- gpt-oss-20b
- Qwen3-Coder-30B-A3B-Instruct
- Devstral Small 2
- Qwen3-Coder-Next

Potential serving technologies include:

- llama.cpp
- Ollama
- vLLM
- SGLang
- OpenVINO GenAI

These are candidates for evaluation, not final technology selections. The model and serving runtime will be selected during development based on review quality, latency, resource consumption, and hardware compatibility.

The initial version supports one active model at a time.

## 9. Installation and Setup

The initial installation approach uses Python and `uv`.

The setup process is intended to:

1. Install CodeSentry.
2. Detect the available hardware and system resources.
3. Identify compatible model and runtime options.
4. Present Fast, Balanced, and Best Quality profiles.
5. Allow the developer to approve a model download.
6. Configure the selected local runtime.
7. Run a health check and inference test.
8. Generate the MCP configuration for the selected coding agent.

Model downloads require developer approval. CodeSentry does not automatically download large models.

Hardware detection and model configuration happen during setup, before connecting the MCP server to a coding agent.

## 10. MCP Integration

MCP is the initial integration interface.

The first version exposes two review tools:

| Tool | Purpose |
|---|---|
| `pre_commit_review` | Evaluate current working changes |
| `pre_pr_review` | Evaluate a feature branch against its target branch |

Project registration and initialization happen automatically during the first review request.

Both tools return a structured, versioned response containing the overall review status, review identifier, findings, lifecycle information, and relevant diagnostics.

## 11. Reliability and Safety

CodeSentry follows a read-only approach to the developer's existing project files.

- Existing source files are not modified.
- Git information and repository files are read for evaluation.
- CodeSentry writes its generated data only inside `.codesentry/`.
- Potential credentials are detected and redacted before model evaluation.
- Secret values are not stored in review history or logs.
- Agent-provided context is validated against the actual repository.
- Reviews are isolated by project.
- Failed reviews preserve previous findings.
- Repository changes during a review are detected before results are reported.

Only successfully completed reviews can update finding lifecycle states.

## 12. Development Roadmap

The project will be developed progressively.

| Phase | Focus |
|---|---|
| Phase 1 | Project foundation, setup, hardware detection, and local runtime |
| Phase 2 | MCP server and automatic project initialization |
| Phase 3 | Git integration and fast repository indexing |
| Phase 4 | Background indexing and project intelligence |
| Phase 5 | Deterministic review pipeline and finding validation |
| Phase 6 | Pre-commit and pre-PR review capabilities |
| Phase 7 | Finding fingerprints, lifecycle tracking, and SQLite persistence |
| Phase 8 | Benchmarking, performance optimization, and reliability testing |

Model and runtime choices will be finalized through development benchmarks rather than assumptions made during initial design.

## 13. Initial Scope and Future Direction

The initial version focuses on dependable local code evaluation through MCP.

The following are intentionally outside the initial scope:

- Automatic code modifications.
- Automatic commits or pull requests.
- General informational code observations.
- Maintainability-only recommendations.
- Multiple simultaneously active models.
- A dedicated review-history MCP tool.
- Cloud-hosted model inference by default.

Future development can expand these capabilities based on practical evaluation results and developer feedback.

---

## 14. Project Vision

CodeSentry aims to become an independent evaluation layer for AI-assisted software development.

As coding agents become increasingly capable of implementing complex changes, CodeSentry provides a separate mechanism to examine those changes, identify actionable defects, and provide evidence that supports better engineering decisions.

**The coding agent builds. CodeSentry evaluates. The developer stays in control.**
