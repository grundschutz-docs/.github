<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/grundschutz-docs/.github/main/profile/images/banner-dark.png">
  <img alt="grundschutz-docs: read it, search it, prove it, build on it. Unofficial, independent work on the BSI's Grundschutz++ catalog. Repositories: docs, rag and catalog." src="https://raw.githubusercontent.com/grundschutz-docs/.github/main/profile/images/banner-light.png">
</picture>

<sub>The banner is an illustration, not a screenshot.</sub>

# Grundschutz-Docs

The BSI publishes its Grundschutz++ security catalog as OSCAL JSON and updates it often. The format is built for
tooling, not for reading, and its shape still changes from one state to the next. The repositories here make it
readable, searchable and provable, so that you can build on it:

| | |
|---|---|
| **[docs](https://github.com/grundschutz-docs/docs)** | The site [grundschutz-docs.de](https://grundschutz-docs.de): every requirement on a page of its own, a search with filters, a mapping to the old IT-Grundschutz-Kompendium, a change log between catalog states, and a public register of inconsistencies found along the way. |
| **[rag](https://github.com/grundschutz-docs/rag)** | The catalog as data for language models: one requirement per line, with a script for Qdrant. It runs fully local if you want it to. |
| **[catalog](https://github.com/grundschutz-docs/catalog)** | Checked, versioned facts from the catalog: a form guard that stops when the BSI changes the shape of its data, two independent readers that must agree byte for byte, and releases anyone can verify. |

Unofficial and independent: not affiliated with, endorsed by, or produced by the Bundesamt für Sicherheit in der
Informationstechnik (BSI).

Open source. The code is under MIT (docs, rag) or Apache-2.0 (catalog); the catalog content stays under CC BY-SA 4.0,
like the BSI's original. Each repository states the details.

<a href="https://grundschutz-docs.de">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/grundschutz-docs/.github/main/profile/images/home-dark.png">
    <img alt="Start page of grundschutz-docs.de: the headline 'Grundschutz++, lesbar aufbereitet', on the right an excerpt of the BSI's catalog entry for a requirement and below it the readable requirement it becomes" src="https://raw.githubusercontent.com/grundschutz-docs/.github/main/profile/images/home-light.png" width="720">
  </picture>
</a>
<br>
<sub>The start page: an excerpt of the BSI's catalog entry and the readable requirement it becomes. German UI, English landing page at <a href="https://grundschutz-docs.de/en/">/en/</a>.</sub>

**[→ grundschutz-docs.de](https://grundschutz-docs.de)** · [Source code and README](https://github.com/grundschutz-docs/docs#readme)
