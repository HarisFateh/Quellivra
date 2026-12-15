# QUELLIVRA

**Global Innovation Intelligence**  
*Evidence-led discovery across the world's technical knowledge.*

QUELLIVRA is an open research initiative building an evidence-led intelligence platform across patents, scientific literature, technical drawings and related innovation data.

The project brings together source-preserving data engineering, multilingual semantic retrieval, visual discovery, knowledge graphs and evidence-linked research workflows. It is designed to grow beyond patent search while keeping every result traceable to its underlying source.

> **Development status:** active research and early pilots. QUELLIVRA is not yet a comprehensive worldwide patent database or a production legal-information service. Features and interfaces may change.

**Website:** [QUELLIVRA research website](https://harisfateh.github.io/quellivra/) — GitHub Pages deployment is being enabled.  
**Research roadmap:** [ROADMAP](research/ROADMAP.md) · [Global coverage plan](research/GLOBAL_COVERAGE_PLAN.md) · [Product strategy](research/PRODUCT_STRATEGY.md)

## Research snapshot

The following measurements were recorded in the December 2026 research inventory. They refer to different pipeline stages and must not be added together or interpreted as globally unique active patents.

| Measure | Recorded result | Meaning |
| --- | ---: | --- |
| DOCDB source occurrences | 14,414,568 | Source records across 11 of 170 frozen backfile archives |
| Distinct publication IDs | 14,411,329 | Distinct identifiers in that inventory; not unique families or active rights |
| English abstract entries | 6,131,958 | English abstract entries across the normalized snapshot |
| Semantic abstract vectors | 770,249 | Indexed subset across four source partitions |
| XML-linked EP drawings | 58 | Small extraction pilot across nine publications |

The DOCDB inventory is not complete worldwide coverage. It does not establish legal status, unique inventions, or the number of active patent rights. The project tracks source occurrences, publication IDs, families, searchable text and legal events as separate measures.

## Research progress

### Retrieval and evaluation

Our first exploratory DAPFAM benchmark covers 45,336 patent families and 1,247 queries. Three-view PaECTER fusion achieved nDCG@100 of **0.3461** and Recall@100 of **42.09%**, compared with **0.3218** and **38.79%** for the original abstract baseline. Deep three-model candidate generation covered 75.17% of judged positives at up to 3,000 candidates; this is not top-100 recall.

These are results under a custom exploratory protocol, not a directly comparable commercial or official benchmark. See the [research dashboard](research/dapfam/PROGRESS.md).

### European full-text pilot

One EPO weekly full-text delivery was processed with 6,697 publication records, 131,977 claim rows and 21,519 citation rows. A searchable subset and a persistent local search service passed bounded smoke tests. See [EPO ingestion and search results](research/epo/README.md).

### DOCDB and visual research

DOCDB schema-v2 partitions preserve source occurrences and link child tables through record identity. The first drawing-retrieval pilot extracted 58 XML-linked drawings from nine EP publications and ran a cross-publication visual query. Independent relevance judgments, broader coverage and family-level evaluation remain outstanding.

## Product pillars

- **Search** — prior-art discovery, invalidity and FTO research support, multilingual hybrid retrieval, claims and passage evidence.
- **Intelligence** — technology landscapes, portfolio analysis, entity relationships, event monitoring and visualizations.
- **Protection** — research support for drafting and prosecution workflows, with source-linked evidence and expert review.
- **Vision** — image-to-text retrieval, direct drawing retrieval, diagram understanding and multimodal query fusion.

These are product directions at different maturity levels, not a statement that every feature is production-ready. The [product strategy](research/PRODUCT_STRATEGY.md) defines acceptance evidence and research gates.

## Research principles

- Preserve original source identifiers, archive hashes and transformation provenance.
- Distinguish source occurrences, unique publication IDs, families, searchable records and active rights.
- Keep lexical, semantic, visual and graph evidence separable and auditable.
- Evaluate with frozen baselines, family/time-separated data and independent relevance judgments.
- Do not claim global completeness or superiority over another platform without matched independent evaluation.
- Treat patent-status and freedom-to-operate questions as jurisdiction-specific legal research requiring authoritative sources and professional review.

## Repository and installation

This repository was previously named **OpenPriorArt**. The public research identity is transitioning to QUELLIVRA. To preserve reproducibility, the existing Python distribution, import package and command-line entry point remain named **openpriorart** during this first branding phase.

    git clone https://github.com/HarisFateh/openpriorart.git
    cd openpriorart
    python -m venv venv
    # Windows: venv\\Scripts\\activate
    # Linux/macOS: source venv/bin/activate
    pip install -e ".[dev]"

The package currently reads EPO weekly full-text XML deliveries and writes normalized JSON Lines records and data-quality reports. The command-line entry point remains:

    openpriorart parse-week data/raw/EPRTBJV2025000050001001.zip \
        --out data/interim/2025-W50.jsonl.gz

See the EPO [Bulk Data Distribution Service](https://publication-bdds.apps.epo.org/raw-data/products/public/product/32) for the relevant public data product. The example archive name is illustrative; use an available delivery and verify its terms and integrity.

## Publication types in a weekly EPO delivery

| Folder | Kind | Content | Role |
| --- | --- | --- | --- |
| EPNWA1 | A1 | Application + search report (Euro-PCT A1s carry bibliography only) | Queries and labels |
| EPNWA2 | A2 | Application without search report | Queries (labels come with the later A3) |
| EPNWA3 | A3 | Search report published separately | Labels for earlier A2s |
| EPNWB1 | B1 | Granted patent; cited references without categories | Corpus |

## Data and licences

Source availability does not imply unrestricted reuse. Each data source, model and derived dataset must be checked against its own terms, licences, redistribution rules and project eligibility. The EPO states that the XML version of a search report is provided for convenience and may differ from the official published PDF. See the EPO terms for the relevant bulk-data product.

The software is released under the [Apache License 2.0](LICENSE). Third-party model and data licences apply separately.

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Citation

If you use QUELLIVRA research software, cite the metadata in [CITATION.cff](CITATION.cff). Historical experiment records may retain the OpenPriorArt name to preserve their provenance.
