---
date: "2026-12-07T00:00:00-07:00"
slug: geo-embeddings-sprint-zurich-recap
title: "Geo-Embeddings Sprint II: Advancing Adoption, Trust, and Evaluation"
tags: []
summary: "CNG, Clark University, and Planet convened the second Geo-Embeddings Sprint at IBM Research in Zürich, shifting focus from shared conventions to helping users understand, evaluate, and trust EO embedding products."
author: "[Eli Simonson](https://www.linkedin.com/in/eli-simonson/) and [Michelle Roby](https://www.linkedin.com/in/the-michelle-roby/)"
---

On October 27–28, 2026, the Cloud-Native Geospatial Forum (CNG), Clark University, and Planet convened the second Geo-Embeddings Sprint in Zürich, Switzerland, at IBM Research. Building on the community recommendations established during the [first sprint in March](https://cloudnativegeo.org/blog/2026/04/geo-embeddings-sprint-march-2026/), the event brought together researchers, model developers, data providers, and downstream users to explore the challenges surrounding the adoption and use of Earth observation embeddings.

While the first sprint focused on establishing shared conventions for storing, cataloging, and accessing embedding products, the Zürich sprint shifted attention toward helping users understand, evaluate, and work with these products. Discussions centered on metadata and provenance, uncertainty, fitness-for-use, benchmarking, and resources to support broader adoption.

{{< img src="images/20261027-geo-embeddings-sprint-zurich-group-photo.jpg" alt="Group photo of Geo-Embeddings Sprint II participants outdoors under autumn trees at IBM Research, Zürich" >}}

## From shared conventions to understanding embedding products

Opening discussions highlighted two important areas for continued community work. The first was refining the Geo-Embeddings STAC Extension, including identifying the metadata most useful to users and expanding support for embedding information at the STAC Asset level, alongside Collections and Items.

The second was understanding the quality and suitability of embedding products. Participants explored how input imagery, processing choices, data gaps, and uncertainty can affect embeddings, as well as how practitioners can determine which products are appropriate for particular applications. Establishing shared evaluation approaches and defining fair comparisons between products emerged as important challenges.

These discussions helped frame the four working groups that met throughout the sprint.

{{< img src="images/20261027-geo-embeddings-sprint-zurich-discussion-circle.jpg" alt="Sprint participants seated in a circle for a working group discussion in front of a blue IBM wall reading think" >}}

## Working group discussions and outcomes

### Supporting users: Discovery, education, and practical applications

The Users Working Group focused on helping practitioners understand when embeddings are useful, discover available datasets, and apply them in their work.

One subgroup began developing a Quick Start Guide, planned as a short academic paper addressing a fundamental question: *Should I use embeddings, or would a conventional geospatial workflow be more appropriate?* The guide will examine the benefits, costs, interpretability, and limitations of embeddings, supported by examples from different disciplines. The group is working toward an EGU 2027 submission.

Another subgroup developed [Geo-R-Ges](https://github.com/geo-embeddings/Geo-R-Ges), an agent-agnostic skill and dataset for discovering geospatial foundation models and embedding datasets, designed to work across tools such as Claude Code, Codex, Cursor, and Gemini.

The group also developed two practical tutorials covering [cloud-native access patterns](https://github.com/geo-embeddings/geo-embeddings-site/blob/main/tutorials/geo_embeddings_01_datasets_and_access.ipynb) and [analytical workflows](https://github.com/geo-embeddings/geo-embeddings-site/blob/main/tutorials/geo_embeddings_02_analysis_and_fine_tuning.ipynb), including similarity search, change detection, classification, and regression. Designed to run on a standard laptop CPU, the notebooks demonstrate how users can begin exploring embeddings without specialized computing infrastructure.

{{< gallery >}}
{{< img src="images/20261027-geo-embeddings-sprint-zurich-pointing.jpg" alt="A participant points across the room while making a point during discussion" sizes="(min-width: 35em) 360px, 50vw" >}}
{{< img src="images/20261027-geo-embeddings-sprint-zurich-conversation.jpg" alt="A participant speaks during a small-group conversation" sizes="(min-width: 35em) 360px, 50vw" >}}
{{< /gallery >}}

### Building trust in Geo-Embeddings

The Embedding Trustworthiness Working Group explored how providers can better communicate the quality, provenance, and limitations of their embedding products.

The group developed proposed practices in three areas: documenting training and input data provenance, quantifying and reporting uncertainty, and assessing model limitations through stratified performance evaluations and quality indicators. Its central message is that embeddings should be treated like other remote sensing data products: transparency about data quality and potential limitations is essential to helping users understand when and where they can be trusted.

The group's recommendations are available in [Building Trust in Geo-Embeddings](https://geoembeddings.org/bestpractices/building-trust.html).

{{< gallery >}}
{{< img src="images/20261027-geo-embeddings-sprint-zurich-facilitating.jpg" alt="A participant gestures while leading a working group discussion from behind a sticker-covered laptop" sizes="(min-width: 35em) 360px, 50vw" >}}
{{< img src="images/20261027-geo-embeddings-sprint-zurich-laughter.jpg" alt="A participant laughs during a working group session, surrounded by laptops" sizes="(min-width: 35em) 360px, 50vw" >}}
{{< /gallery >}}

### Refining the Geo-Embeddings STAC Extension

The Geo-Embeddings STAC Extension Working Group continued refining the specification developed during the first sprint, incorporating feedback and improving how embedding products are described and cataloged.

A major outcome was the release of version 1.0.0 during the Zürich sprint. The updated specification expanded support for embedding metadata across STAC Collections, Items, Assets, and Item Assets. The group also revised fields and relationships, clarified required metadata, and streamlined the specification to focus on information specific to embeddings.

These changes mark an important step toward more consistent discovery and description of embedding products across platforms and datasets. The extension is now maintained within the official STAC organization. [[Geo-Embeddings STAC Extension repository](https://github.com/stac-extensions/embeddings/tree/main)] [[Version 1.0.0 changelog](https://github.com/stac-extensions/embeddings/blob/main/CHANGELOG.md)]

{{< gallery >}}
{{< img src="images/20261027-geo-embeddings-sprint-zurich-whiteboard-inputs.jpg" alt="A participant writes cloud cover, sensor uncertainty, and processing under Image/input on a whiteboard, next to an Emb generation column" sizes="(min-width: 35em) 360px, 50vw" >}}
{{< img src="images/20261027-geo-embeddings-sprint-zurich-whiteboard-provenance.jpg" alt="Working group members talk in front of a whiteboard listing embedding provenance, uncertainty propagation, and use cases to tutorials" sizes="(min-width: 35em) 360px, 50vw" >}}
{{< /gallery >}}

### Benchmarking geospatial embeddings

The Benchmarking Working Group developed [Best Practices for Embedding Benchmarks](https://geoembeddings.org/bestpractices/benchmarks.html), outlining guidelines for evaluating and comparing geospatial embedding products. The guidelines emphasize repeatability, focused evaluation tasks, geographic generalization and robustness, and transparency around factors that influence performance comparisons, such as spatial and temporal resolution, grid alignment, and downstream models.

The group also discussed several areas for future work, including potential evaluation tasks and datasets spanning segmentation, regression, search and retrieval, and change detection; how preprocessing, model inputs, decoder choices, and test-split design can change how models rank; and a broader community effort to develop shared benchmarking challenges and an open platform for submitting results and tracking performance across embedding products. Anyone interested in contributing to this work is encouraged to reach out to the group through the [Geo-Embeddings community Google Group](https://groups.google.com/a/cloudnativegeo.org/g/geo-embeddings-community).

{{< gallery >}}
{{< img src="images/20261027-geo-embeddings-sprint-zurich-smiling.jpg" alt="A participant smiles across the table during a working session" sizes="(min-width: 35em) 360px, 50vw" >}}
{{< img src="images/20261027-geo-embeddings-sprint-zurich-taking-notes.jpg" alt="A participant laughs while taking notes at a curved conference table" sizes="(min-width: 35em) 360px, 50vw" >}}
{{< /gallery >}}

## Continuing the community's work

The Zürich sprint was another milestone in the development of the Geo-Embeddings community. Participants agreed to continue meeting monthly on the first Wednesday of each month at 11 a.m. Eastern, providing an opportunity to share implementations, discuss emerging challenges, and advance collaborative efforts. The next community meeting is scheduled for January 6, 2027. You can get an invite to this meeting by requesting to join the [Google Group](https://groups.google.com/a/cloudnativegeo.org/g/geo-embeddings-community).

At the community meeting following the sprint, participants reviewed the outcomes from Zürich and shared further implementation progress. Earth Genome, for example, presented its newly published [SSL4EO Yearly Embeddings v7](https://browser.stac.earthgenome.org/collections/ssl4eo_yearly_embeddings_v7?.language=en), which uses the Geo-Embeddings STAC Extension.

Future meetings will provide a flexible space for focused discussions, applied work, and paper reviews, allowing the community to continue responding to emerging needs and building on the work initiated through the sprints.

The Geo-Embeddings community remains an open, collaborative effort. We encourage anyone working with or interested in embeddings to explore the resources developed through the sprints, share feedback, and contribute to the ongoing work.
