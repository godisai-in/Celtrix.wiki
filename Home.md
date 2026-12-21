# Celtrix fixes and improvements

[Problem statement](https://github.com/tossconf/TossHack26-ProblemStatements/issues/23) | [Issues](https://github.com/godisai-in/Celtrix/issues) | [Project board](https://github.com/orgs/godisai-in/projects/15)

This is the intended approach. It is a starting point: change it through discussion on an issue.

## What we are doing

Fixing reported bugs and adding small improvements to [Celtrix](https://github.com/celtrix-os/Celtrix), a command line tool that scaffolds full-stack projects. This repository is a fork.

## Intended approach

1. Run `npm install` and `npm test` before changing anything.
2. Take one upstream issue at a time, and check that it has no claim or open pull request.
3. Write a test that fails, then fix it.
4. Send a small pull request to the upstream repository.

## Design of the code

```mermaid
flowchart LR
    A[bin/celtrix.js] --> B[index.js]
    B --> C[utils/cliFlags.js]
    B --> D[prompts]
    B --> E[commands/scaffold.js]
    E --> F[templates]
    E --> G[utils/customScaffolder.js and customGenerators]
    E --> H[utils/installer.js]
    T[tests] -.-> C
    T -.-> G
```

| Area | Look in |
|---|---|
| Command line flags | `utils/cliFlags.js` |
| Questions asked | `prompts/` |
| Preset stacks | `templates/` |
| Custom stacks | `utils/customScaffolder.js`, `utils/customGenerators/` |
| Welcome page | `utils/welcomePage.js`, `templates/welcome/` |

## Sample workflow

```mermaid
flowchart TD
    A[Pick an issue here] --> B[Check upstream for claims]
    B --> C[Sync the fork with upstream]
    C --> D[Branch]
    D --> E[Failing test]
    E --> F[Fix]
    F --> G[npm test and a real scaffold run]
    G --> H[Pull request upstream]
    H --> I[Address review and close the issue here]
```

## Plan

| Stage | Issues | Done when |
|---|---|---|
| Get started | [2](https://github.com/godisai-in/Celtrix/issues/2) | Tests run and the code map is written |
| Bugs | [3](https://github.com/godisai-in/Celtrix/issues/3), [4](https://github.com/godisai-in/Celtrix/issues/4) | Pull requests opened upstream |
| Developer checks | [5](https://github.com/godisai-in/Celtrix/issues/5), [6](https://github.com/godisai-in/Celtrix/issues/6) | Clear messages for missing tools and settings |
| Generated project quality | [7](https://github.com/godisai-in/Celtrix/issues/7), [8](https://github.com/godisai-in/Celtrix/issues/8), [9](https://github.com/godisai-in/Celtrix/issues/9) | Generated projects include the additions |

## Open questions

- Does the upstream maintainer want each change discussed first?
- Who checks upstream before work is assigned?
