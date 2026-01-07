# Repository Guidelines

## Project Structure & Module Organization
All demo logic lives in `owasp_agentic_demos.py`, including the deterministic LLM, LangGraph pipelines, and speaker notes embedded beside each `run_example_*` function. Supporting docs (`README.md`, `requirements.txt`) sit at the root, so treat the top level as the working directory. There are no nested packages; add new demos adjacent to the current ones so selector keys stay predictable.

## Build, Test, and Development Commands
Set up tooling with `python3 -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt`. `python3 owasp_agentic_demos.py` still runs all six segments sequentially, while `python3 owasp_agentic_demos.py --interactive` launches the live menu and `--segments 1a 2b` targets a subset. Use `PYTHONPYCACHEPREFIX=.pycache python3 -m py_compile owasp_agentic_demos.py` to check syntax quickly when system caches are locked down.

## Coding Style & Naming Conventions
Keep 4-space indentation, snake_case function names, and type annotations on public helpers. When extending the demos, reuse the `run_example_X` naming so CLI choices remain 1a–3b and prefer short helpers guarded by docstrings describing the OWASP control being illustrated. Stick to ASCII output and concise `print_block` labels to keep terminal captures legible.

## Testing Guidelines
There are no automated tests; validation means running the affected segments. Execute both the “wild” and “mitigated” variants you touched (e.g., `--segments 2a 2b`) plus one full pass to ensure shared state still resets. If you touch LangSmith tracing, run once with `LANGSMITH_TRACING=true` and once without env vars to confirm graceful degradation.

## Commit & Pull Request Guidelines
This snapshot lacks Git metadata, so follow a short imperative style such as `demo: add interactive runner` and document motivation plus verification steps in the body. Pull requests should highlight which OWASP scenario changed, list the commands you ran, and attach screenshots or terminal captures when UX output shifts. Link any talk outline or tracking issue for quick reviewer context.

## Security & Configuration Tips
Never commit secrets; rely on `LANGSMITH_*` environment variables when tracing. Reset demo state between contrasting runs (use the `reset` command in interactive mode) so poisoned memory or egress traces do not leak. When adding new tools or mitigations, document trust boundaries and guardrails in speaker notes so the live story stays accurate.
