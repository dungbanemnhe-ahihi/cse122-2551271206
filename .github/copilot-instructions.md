# Repository instructions

## Project structure

- This repository contains coursework for CSE 122. Keep each exercise in a lowercase `exNN/` directory, such as `ex01/`.
- For exercise 01, the submission structure is `ex01/index.html` and `ex01/css/style.css`.
- For exercise 02, use `ex02/index.html` and `ex02/css/style.css`; place its required image in `ex02/images/`.
- For exercise 03, use `ex03/index.html` and `ex03/css/style.css`; place its required image in `ex03/images/`.
- For exercise 04, use `ex04/index.html` and `ex04/css/style.css`; place its required image in `ex04/images/`.
- For exercise 05, use `ex05/index.html` and `ex05/css/style.css`; place its required image in `ex05/images/`.
- For exercise 06, use `ex06/index.html` and `ex06/css/style.css`; place its required image in `ex06/images/`.
- Use lowercase English names for files and directories; do not use Vietnamese names or transliterations.
- Keep CSS in the exercise stylesheet and link it from the HTML with a relative path. Do not add images unless the exercise requires them.
- There is no established dependency manager, build system, or test suite. Do not add a framework or toolchain unless requested or supported by repository evidence.

## Working in the repository

- Inspect the current tree and relevant tracked files before changing code.
- Prefer a small, complete change over speculative additions.
- Follow existing naming, formatting, and organization once they exist. Do not introduce a new convention when repository patterns already cover the task.
- Preserve unrelated user and working-tree changes.
- Make precise edits and avoid unrelated cleanup or dependency changes.
- Keep [README.md](../README.md) accurate when project setup or usage changes.

## Validation

- Discover and use repository-provided build, lint, format, and test commands before choosing a validation method.
- For a change covered by an existing test, run the smallest relevant test or command.
- If no build or test tooling exists, say that explicitly and use the available safe checks, such as a syntax check or `git diff --check`, when applicable.
- Review the final diff and report exactly what was validated and any checks that could not be run.
