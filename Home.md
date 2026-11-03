# MolClass documentation

**Predict small-molecule bioactivity from structure, explore compounds, and build classifiers from labeled screening data.**

## Start with the online server

**[Open MolClass](https://molclass.chemgrid.org)** — browse compounds and use published models without installing software.

[Search](https://molclass.chemgrid.org/search) · [Published models](https://molclass.chemgrid.org/search?tab=models) · [Dataset review](https://molclass.chemgrid.org/dataset-review) · [Molecule directory](https://molclass.chemgrid.org/molecules)

![MolClass structure search](https://raw.githubusercontent.com/wiki/jwildenhain/molclass/images/molclass-search.jpg)

*Live compound-registry screenshot, captured 3 November 2026.*

## Read in this order

| Step | Guide | What it covers |
| --- | --- | --- |
| 1 | [Overview](https://github.com/jwildenhain/molclass/wiki/MolClass-Overview) | Purpose, useful applications, and interpretation limits |
| 2 | [Using MolClass](https://github.com/jwildenhain/molclass/wiki/1.-MolClass-Wiki) | Search, molecule cards, selection, prediction, and new structures |
| 3 | [Current datasets](https://github.com/jwildenhain/molclass/wiki/Current-Datasets) | All 21 hosted datasets, descriptions, labels, counts, and references |
| 4 | [Build and review models](https://github.com/jwildenhain/molclass/wiki/Model-Training-and-Review) | SDF import, features, classifiers, evaluation, and publication |
| 5 | [REST API and MCP](https://github.com/jwildenhain/molclass/wiki/2.-MolClass-REST-service) | Programmatic access and integration examples |
| 6 | [Installation and operations](https://github.com/jwildenhain/molclass/wiki/Server-settings-Apache,-PHP,-Java,-MySQL-MariaDB) | Docker setup, resources, approval setup, and maintenance |
| 7 | [Architecture](https://github.com/jwildenhain/molclass/wiki/Architecture) | Services, data flow, and versioned contracts |
| 8 | [FAQ](https://github.com/jwildenhain/molclass/wiki/FAQ) | Scores, dataset eligibility, progress, and common problems |

## Versions and evidence

The interface is branded **MolClass V2**. The maintained registry, model lifecycle, and prediction API use **v3** contracts. Management endpoints use `/api/v1`; this prefix does not mean they are the retired v1 application.

These pages were revised on **3 November 2026** against the current working codebase and read-only live API responses. Live dataset/model counts are dated snapshots. Source capabilities and deployed settings can differ; the [documentation update notes](https://github.com/jwildenhain/molclass/wiki/Documentation-Update-Notes) identify the important differences.

The [repository documentation index](https://github.com/jwildenhain/molclass/tree/master/docs) provides detailed engineering guides. Historical wiki revisions remain available in Git history.
