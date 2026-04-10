## What this sample is

This is a review-focused backend slice of DevFolio. It shows how project data is parsed, analyzed, classified, and turned into concrete outputs without requiring the full product stack.

## Exact reading order

1. `backend/src/api/analysis_routes.py`
2. `backend/src/services/services/code_analysis_service.py`
3. `backend/src/local_analysis/code_parser.py`
4. `backend/src/local_analysis/git_repo.py`
5. `backend/src/local_analysis/contribution_analyzer.py`
6. `backend/src/analyzer/project_detector.py`
7. `backend/src/analyzer/skills_extractor.py`
8. `backend/src/services/services/resume_generation_service.py`
9. `tests/test_skills_extractor.py`
10. `tests/test_contribution_analyzer.py`
11. `tests/local_analysis/test_git_repo.py`

## Key engineering decisions visible here

- **Layered boundaries:** API orchestration, service wrappers, analysis modules, and shared models are separated instead of collapsed into one flow.
- **Tree-sitter over regex parsing:** code structure is extracted from syntax trees so the analyzer can reason about functions, dead code, call graphs, nesting, and language-specific constructs.
- **Evidence-based skills:** the skill extractor records evidence, confidence, and tier so output is grounded in concrete findings rather than keyword matching alone.
- **Offline-first design:** git analysis, code parsing, contribution analysis, and resume generation work locally; optional AI paths are treated as enhancements rather than hard dependencies.
- **Fallback behavior:** several modules degrade gracefully when optional dependencies or upstream signals are missing.

## Tradeoffs and fallback behavior

- `analysis_routes.py` keeps the original orchestration logic, but this sample intentionally omits large auth and persistence subsystems that are not central to the engineering story.
- `code_analysis_service.py` and `code_parser.py` show the optional dependency pattern: richer analysis runs when Tree-sitter bindings are available, but the service surfaces a controlled unavailable state instead of failing opaquely.
- `resume_generation_service.py` shows synthesis fallback: README-derived project summary, then document summary, then PDF summary, before falling back to purely structural signals.
- `contribution_analyzer.py` supports both git and non-git projects, so the system still produces useful output when repository history is incomplete.

## Full project

https://github.com/COSC-499-W2025/capstone-project-team-7
