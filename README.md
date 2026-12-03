# Product and growth marketing library

- [Product marketing](docs/product-marketing) covers positioning, messaging, launches, and enablement.
- [Growth marketing](docs/growth-marketing) covers activation, retention, acquisition, and experimentation.

## Add a note

Clone the repository and run the command from its root. Preview requires Python 3. Publishing also requires GitHub CLI authenticated with write access to this repository.

```bash
./scripts/publish-doc growth-marketing ~/notes/activation-metrics.md
./scripts/publish-doc growth-marketing ~/notes/activation-metrics.md --publish
```

Preview shows the destination without contacting GitHub. Publishing creates the Markdown file directly on the default branch and prints its GitHub URL. The command derives a slug from the filename. Pass `--slug` to choose another name. GitHub rejects creation if the path already exists. Use the normal GitHub edit or pull request workflow to update a note.

The repository is public. Review the Markdown and its links before publishing. Use public sources and your own synthesis.

## Write a note you'll reuse

- **Title** describes the decision or problem.
- **Takeaway** gives the idea in your own words.
- **When to use it** captures where the idea helps and where the evidence is limited.
- **How to apply it** gives a concrete action, example, or experiment to try.
- **Sources** links to the original article, talk, or research. Include the date when it matters.
