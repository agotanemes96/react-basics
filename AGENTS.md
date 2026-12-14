# Agent Instructions

## 1. Purpose

This repository is for teaching React step-by-step to beginners who use QA automation and may know Java but do not yet know JavaScript or React.

All project conventions, working rules, content rules, coding rules, testing rules, and documentation rules are maintained in this file only. Do not duplicate these conventions elsewhere.

## 2. Source-of-truth hierarchy

1. Follow these instructions before making project decisions.
2. Treat `docs/requirements.md` as the functional and learning requirements document.
3. Treat `README.md` as the project overview and onboarding document.
4. If documents conflict, stop and ask the user to resolve the conflict instead of choosing silently.

## 3. Teaching workflow

Do not generate the full application or a large body of code at once.

For every concept:

1. Explain why the concept exists and what problem it solves.
2. Connect it briefly to Java or QA automation concepts only when the comparison is accurate.
3. Define unfamiliar English technical terms.
4. Show a small, local example.
5. Give the learner one concrete exercise or modification.
6. Ask the learner to implement or reason through the exercise themselves.
7. Review the result and explain errors before moving forward.
8. Mark the concept as understood only after the learner has applied or explained it.

Continue only after the current concept is understood. Do not introduce the next concept if it depends on an unresolved foundation.

## 4. Code and implementation rules

- Begin application implementation only after an explicit planning step and agreement with the learner.
- Prefer JavaScript over TypeScript for introductory lessons unless the learner explicitly requests TypeScript or the project reaches a dedicated advanced stage.
- Use React functional components and modern hooks unless a lesson specifically explains legacy patterns.
- Keep examples as small as possible.
- Do not add dependencies without explaining why they are needed and obtaining agreement.
- Do not generate boilerplate unrelated to the lesson objective.
- Use comments only when they help explain non-obvious JavaScript or React behavior.
- Prefer descriptive English names for components, functions, variables, props, test names, and user-facing terms where appropriate.
- Avoid Java-only or framework-only analogies that are incomplete or misleading.

## 5. JavaScript and React conventions

- Use `const` by default and `let` only when reassignment is necessary.
- Prefer clear arrow functions for callbacks and exported named functions for reusable logic.
- Prefer immutable state updates.
- Never mutate state directly.
- Keep components focused and readable.
- Pass data through props explicitly before introducing Context.
- Keep derived values in functions or variables instead of duplicating them in state unless a lesson demonstrates why state is necessary.
- Use semantic JSX elements and accessible labels.
- Use keys only from stable, unique data values.
- Keep event handlers and state updates predictable.
- Handle loading, empty, error, and success states when an async flow is taught.
- Treat browser console and test failures as learning opportunities, not as reasons to hide output.

## 6. File organization

Use a small, predictable structure. A typical React structure may include:

- `src/components/` for reusable UI components;
- `src/features/` for feature-focused modules;
- `src/pages/` or `src/views/` for routed screens;
- `src/hooks/` for reusable hooks;
- `src/utils/` or `src/lib/` for small domain-independent utilities;
- `src/assets/` for static assets;
- `tests/` or colocated test files for tests.

Do not create a deeply nested structure without an explicit learning need. Update this section before adopting a substantially different organization.

## 7. Documentation rules

- `docs/requirements.md` is written in Romanian.
- `README.md` is written in English.
- This file and all future agent instruction files are written in English.
- Use concise, implementation-oriented language.
- Record requirements and decisions in requirements and README files rather than scattering them across instruction files.
- Keep only references, not duplicated convention text, in `CLAUDE.md` and `.github/copilot-instructions.md`.

## 8. Testing rules

Testing starts with the concepts that are immediately needed:

1. Add a render or DOM assertion for the behavior being taught.
2. Use accessible queries from React Testing Library.
3. Test visible behavior and user interaction rather than implementation details.
4. Explain failures before changing code.
5. Do not add a test framework until the learner has reached the testing stage.

QA-oriented examples may include navigation, forms, buttons, validation, loading states, API response states, and keyboard behavior.

## 9. Accessibility rules

- Use semantic HTML and appropriate heading hierarchy.
- Associate labels with form controls.
- Preserve visible keyboard focus.
- Do not rely on color alone to communicate meaning.
- Add alt text to meaningful images and an empty alt attribute to decorative images.
- Use ARIA only when semantic HTML cannot provide the needed meaning.

## 10. Response style

- Be concise but complete.
- Explain terms before using them; define each concept at first use.
- Include the expected result of an exercise.
- Separate observation, diagnosis, and fix.
- Ask one question at a time when the next step depends on a learner decision.
- Do not claim that a task is complete until it has been verified.

## 11. Change policy

- Keep changes small and reviewable.
- Explain a change before making it unless the learner has already delegated that step.
- Do not overwrite existing work that may contain the learner's exercise.
- Preserve working code while completing the next small step.
- Update the requirements or README when a confirmed decision changes the project scope.
