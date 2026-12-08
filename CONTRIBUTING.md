# Contributing to RomM's marketing site

Thank you for considering contributing to RomM's marketing site! This document outlines some guidelines to help you get started with your contributions.

**If you're looking to implement a large feature or make significant changes to the project, it's best to open an issue first AND join the Discord to discuss your ideas with the maintainers.**

## Code of Conduct

Please note that this project adheres to the Contributor Covenant [code of conduct](https://github.com/rommapp/.github/blob/main/CODE_OF_CONDUCT.md). By participating in this project, you are expected to uphold this code.

## Setup

Make sure to install the dependencies:

```bash
# npm
npm install
```

## Development

This site is built with [Nuxt.js](https://nuxtjs.org/) + [Tailwind CSS](https://tailwindcss.com/) + [PrimeVue](https://www.primefaces.org/primevue/) + [TypeScript](https://www.typescriptlang.org/).

Start the development server on `http://localhost:3000`:

```bash
# npm
npm run dev
```

## Production

The site automatically deploys to GitHub pages using GitHub Actions, when pushing to the `main` branch.

Preview the production build locally:

```bash
# npm
npm run build
```

## Claude Code skills

Shared skills for code review, writing and UI design come from the `rommapp-skills` marketplace ([rommapp/agent-skills](https://github.com/rommapp/agent-skills)). `.claude/settings.json` registers it once you trust the folder, but trusting it installs nothing, so install the plugins once per checkout:

```sh
for p in review writing design; do claude plugin install "$p@rommapp-skills" --scope project; done
```

They're namespaced, such as `/review:security-audit` and `/writing:plain-prose`.

## Pull Request Guidelines

- Make sure your code follows the project's coding standards.
- Test your changes locally before opening a pull request.
- Update the documentation if necessary.
- Ensure all existing tests pass, and add new tests for new functionality.
- Use clear and descriptive titles and descriptions for your pull requests.

## Issue Reporting

If you encounter any bugs or have suggestions for improvements, please [create an issue](https://github.com/rommapp/marketing-site/issues) on GitHub. Provide as much detail as possible, including steps to reproduce the issue if applicable.

## Licensing

By contributing to RomM's marketing, you agree that your contributions will be licensed under the project's [LICENSE](LICENSE).

---

Thank you for contributing to RomM's marketing! Your help is greatly appreciated.
