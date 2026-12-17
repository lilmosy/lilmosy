<img src="assets/banner.svg" width="100%" alt="Soyoung Cho — Ambiguous judgment into clear criteria. AI handles the routine, people decide.">

<p align="center">
  <a href="mailto:syjunecho@gmail.com"><img src="assets/btn-email.svg" height="30" alt="Email"></a>&nbsp;
  <a href="https://haicolab.sogang.ac.kr"><img src="assets/btn-haicolab.svg" height="30" alt="HAICoLab"></a>
</p>

## About

I turn ambiguous judgment into clear criteria. I start by asking how practitioners actually decide, structure what they need into data and workflow, and test the criteria against real data before building anything. Then the work is split by role: code handles lookups and calculations, AI reads unstructured documents, and people make the final call.

Currently an undergraduate research intern at **HAICoLab, Sogang University**, researching how to structure regulations so that AI can retrieve the right evidence.

`Knowledge Curation` `Retrieval-Augmented Generation` `Agentic Retrieval`

## What I've built

<table>
<tr>
<td width="50%" valign="top">
<a href="https://lilmosy.github.io/lib-cowork-demo/library_system.html"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-libcowork-dark.svg"><img src="assets/card-libcowork-light.svg" width="100%" alt="Two shelves score 93 and 83, too close to call, so both candidates go to the librarian with evidence"></picture></a>

### Library Call-Number Assignment

**~20 min → 3 min per book**

Suggests call numbers with evidence. Clear cases get a single answer; close calls go to the librarian with both candidates.

`Python` `SQL` `LLM`

<sub>Excellence Award, Sogang GenAI Idea Contest (3rd of 250+ teams) · PoC lead</sub>

[Demo](https://lilmosy.github.io/lib-cowork-demo/library_system.html) · [Repo](https://github.com/lilmosy/lib-cowork-demo)

</td>
<td width="50%" valign="top">
<a href="https://haicolab.sogang.ac.kr/projects.html"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-etri-dark.svg"><img src="assets/card-etri-light.svg" width="100%" alt="Regulations in different formats become one structure, and each review decision links to the exact article it cites"></picture></a>

### Broadcast Regulation AI-Ready Data

**98% of sampled citations auto-linked**

Standardized about 700 regulation articles and linked each review decision to the exact article it cites. Delivered to the client.

`Python` `PDF parsing` `Streamlit`

<sub>Funded by ETRI · Owned the regulation data end to end</sub>

[Project](https://haicolab.sogang.ac.kr/projects.html) · Code private (contract)

</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/lilmosy/hclt2026-broadcast-regulatory-retrieval"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-hclt-dark.svg"><img src="assets/card-hclt-light.svg" width="100%" alt="A scene described in production terms finds no rule; rewritten in regulatory terms, it finds the cited article"></picture></a>

### Regulatory Retrieval Agent

**66.75% top-10 hit rate · best of 4 methods**

Finds which regulations a pre-broadcast script should be checked against, evaluated on 400 cases rebuilt from real review decisions.

`Python` `LLM Agent` `RAG`

<sub>HCLT 2026 Excellent Paper Award · First author</sub>

[Repo](https://github.com/lilmosy/hclt2026-broadcast-regulatory-retrieval)

</td>
<td width="50%" valign="top">
<a href="https://lilmosy.github.io/internal-audit-timeline/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-audit-dark.svg"><img src="assets/card-audit-light.svg" width="100%" alt="21 past payments re-judged by what the company could have known at the time: 15 go to internal audit"></picture></a>

### Rebate Payment Internal Control

**100% of over-limit payments flagged**

Links related dealers to catch payments over the approval limit before they go out. Code calculates, AI reads dealer replies, executives approve.

`Python` `FastAPI` `Claude API`

<sub>Top 10% of 2,916, AX Hackathon · Solo project · Synthetic data</sub>

[Demo](https://lilmosy.github.io/internal-audit-timeline/) · [Repo](https://github.com/lilmosy/internal-audit-timeline)

</td>
</tr>
</table>

**Stack** · Python · SQL · SQLite · FastAPI · Streamlit · OpenAI / Claude API · RAG · Agentic Retrieval
