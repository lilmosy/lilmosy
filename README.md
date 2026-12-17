<img src="assets/banner-v2.svg" width="100%" alt="Soyoung Cho — Ambiguous judgment into clear criteria. AI handles the routine, people decide.">

<p align="center">
  <a href="mailto:syjunecho@gmail.com"><img src="assets/link-email-v2.svg" height="30" alt="Email"></a>&nbsp;
  <a href="https://haicolab.sogang.ac.kr"><img src="assets/link-haicolab-v2.svg" height="30" alt="HAICoLab"></a>
</p>

## About

I turn ambiguous judgment into clear criteria. I start by asking how practitioners actually decide, structure what they need into data and workflow, and test the criteria against real data before building anything. Then the work is split by role: code handles lookups and calculations, AI reads unstructured documents, and people make the final call.

Currently an undergraduate research intern at **HAICoLab, Sogang University**, building AI-ready data and workflow PoCs.

## What I've built

<table>
<tr>
<td width="50%" valign="top">
<a href="https://lilmosy.github.io/lib-cowork-demo/library_system.html"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-libcowork-v2-dark.svg"><img src="assets/card-libcowork-v2-light.svg" width="100%" alt="A new book arrives; two shelves score 93 and 83, too close to call, so the librarian decides and the book is shelved"></picture></a>

### Library Call-Number Assignment

A librarian–AI workflow for assigning call numbers to new books. It gathers candidate shelves from vendor codes, union catalogs and the library's own collection, compares each with the books already there, and leaves the final call to the librarian.

`Python` `SQL` `LLM`

<sub>2026.05–09 · Team of 5, PoC lead · Excellence Award, Sogang GenAI Idea Contest</sub>

<a href="https://lilmosy.github.io/lib-cowork-demo/library_system.html"><img src="assets/link-demo-v2.svg" height="26" alt="Live demo"></a> <a href="https://github.com/lilmosy/lib-cowork-demo"><img src="assets/link-libcowork-v2.svg" height="26" alt="lib-cowork-demo"></a>

</td>
<td width="50%" valign="top">
<a href="https://haicolab.sogang.ac.kr/projects.html"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-etri-v2-dark.svg"><img src="assets/card-etri-v2-light.svg" width="100%" alt="Regulations in different formats become one standard structure, and review decisions link back to the exact article they cite"></picture></a>

### Broadcast Regulation AI-Ready Data

A pipeline that turns broadcasting regulations and review decisions into data AI can search. Every article gets an ID within its clause hierarchy, each decision is linked to the article it cites, and a review screen checks the output against the source.

`Python` `PDF parsing` `Streamlit`

<sub>2026.09–11 · Funded by ETRI · Owned the regulation data · Code private by contract</sub>

<a href="https://haicolab.sogang.ac.kr/projects.html"><img src="assets/link-project-v2.svg" height="26" alt="Project page"></a>

</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/lilmosy/hclt2026-broadcast-regulatory-retrieval"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-hclt-v2-dark.svg"><img src="assets/card-hclt-v2-light.svg" width="100%" alt="A person enters a pre-broadcast script; the agent rewrites it in regulatory terms, searches, and returns the articles to review"></picture></a>

### Regulatory Retrieval Agent

An agent that finds which regulations a pre-broadcast script should be checked against, tested on 400 cases rebuilt from real review decisions.

`Python` `LLM Agent` `RAG`

<sub>2026.07–12 · First author · HCLT 2026 Excellent Paper Award</sub>

<a href="https://github.com/lilmosy/hclt2026-broadcast-regulatory-retrieval"><img src="assets/link-hclt-v2.svg" height="26" alt="hclt2026-broadcast-regulatory-retrieval"></a>

</td>
<td width="50%" valign="top">
<a href="https://lilmosy.github.io/internal-audit-timeline/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-audit-v2-dark.svg"><img src="assets/card-audit-v2-light.svg" width="100%" alt="Flagged payments routed by owner: 3 this month to executive approval, 15 past payments to internal audit, 6 to post-hoc approval"></picture></a>

### Rebate Payment Internal Control

An internal-control system for dealer rebates. It groups related dealers to check approval limits before payment, and re-judges past payments by what the company could have known at the time.

`Python` `FastAPI` `Claude API`

<sub>2026.11–12 · Solo project · Synthetic data · AX Hackathon, top 10%</sub>

<a href="https://lilmosy.github.io/internal-audit-timeline/"><img src="assets/link-demo-v2.svg" height="26" alt="Live demo"></a> <a href="https://github.com/lilmosy/internal-audit-timeline"><img src="assets/link-audit-v2.svg" height="26" alt="internal-audit-timeline"></a>

</td>
</tr>
</table>
