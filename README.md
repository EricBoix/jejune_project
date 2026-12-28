# jejune project<!-- omit in toc -->

jejune: [`empty; devoid of substance`](./About/Readme.md#jejune-definition)

Purpose of the project: never let the [monkey](https://en.wikipedia.org/wiki/Monkey_mind) hinder you from sitting back on the [cushion](https://en.wikipedia.org/wiki/Zafu).


## Table of content<!-- omit in toc -->

- [Related repositories](#related-repositories)
- [Needs](#needs)
- [Roles](#roles)
  - [Tool providers related roles](#tool-providers-related-roles)
  - [Usage related roles](#usage-related-roles)
- [Working with VScode](#working-with-vscode)

## Related repositories

- Tools/Components
  - [jejune_cli](https://github.com/EricBoix/jejune_cli): shell based workflow orchestrator
  - [jejune_extract_knowledge_graph](https://github.com/EricBoix/jejune_extract_knowledge_graph)
  - [jejune_neo4j_docker](https://github.com/EricBoix/jejune_neo4j_docker)
  - [jejune_markdown_browser](https://github.com/EricBoix/jejune_markdown_browser)
  - [jejune_kg-graph_viewer](https://github.com/EricBoix/jejune_kg-graph_viewer)
  - [jejune_neo4j_to_rdf_ttl](https://github.com/EricBoix/jejune_neo4j_to_rdf_ttl)
  - [jejune_docs_server](https://github.com/EricBoix/jejune_docs_server):
    HTTP service (REST + Swagger) that bakes designated `jejune_doc_*` repositories and exposes
    their original PDF (when it exists), converted markdown, various available chunks and 
    associated knowledge graphs extractions.

- Documents/Books:
  - [Four Noble Truths](https://github.com/EricBoix/jejune_doc_Four_Noble_Truths): a tiny document for testing things
  - [Four Hundred Stanzas](https://github.com/EricBoix/jejune_doc_Four_Hundred_Stanzas)
  - [Zen flesh, zen bones](https://github.com/EricBoix/jejune_doc_Zen_Flesh_Zen_Bones)
  - [Collecting Gold Dust](https://github.com/EricBoix/jejune_doc_Collecting_Gold_Dust)
  - [Rob Burbea](https://github.com/EricBoix/jejune_doc_Rob_Burbea)

## Needs

- Refer to [the list of Needs](./Doc/Needs/Readme.md)
- Knowledge graph visualisation: just google on that (Knowledge graph visualisation) and also PCA (Principal Component Analysis), MDS (Principal Coordinates Analysis, PCO or PCoA), Spectral Embedding of Graphs.

## Roles

### Tool providers related roles

Those roles are all documented through the [jejune CLI](https://github.com/EricBoix/jejune_cli) `roles` commands (e.g. `jejune roles list`, `jejune roles describe`...). Refer to it for concrete descriptions of the following identified project roles:

- **Document Steward**: responsible for the lifecycle of an individual `jejune_doc_<name>`
- **Catalog Curator**: responsible for the document collection as a whole
- **Deployer**: configures a specific deployment of the jejune system.

### Usage related roles

TODO: for the following roles refer to [this issue](#3)

- **Practitioner**
- **Teacher/Researcher**
- **AI Researcher**

## Working with VScode

Useful extensions:

- [Matt Bierner's "Markdown Footnotes"](https://marketplace.visualstudio.com/items?itemName=bierner.markdown-footnotes) for `[^1] footnote syntax support to VS Code's built-in Markdown preview`.
