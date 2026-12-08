---
title: '3PhaseInsight stakeholder workshop on DSO data workflows'
date: 2026-05-18
permalink: /posts/2026/05/3phaseinsight-dso-workshop/
og_image: posts/3pi-workshop-group.jpg
tags:
  - news
  - 3phaseinsight
  - smart-meters
  - workshop
---

On 18 May 2026, the 3PhaseInsight team held a stakeholder workshop at Fjernvarmens Hus in Kolding, bringing together distribution system operators (DSOs) and other stakeholders to work through how three-phase smart-meter data can fit into day-to-day grid operation.

<figure class="post-photo">
  <img src="{{ '/images/posts/3pi-workshop-group.jpg' | relative_url }}" alt="Group photo of workshop participants in front of a screen reading Stakeholder Workshop, 18th May 2026, 3PhaseInsight" loading="lazy">
  <figcaption>Participants at the 3PhaseInsight stakeholder workshop in Kolding.</figcaption>
</figure>

3PhaseInsight, a project I have been part of at DTU Wind and Energy Systems with INILAB and Radius, uses the per-phase measurements that existing smart meters already record to detect and reduce phase imbalance in low-voltage grids, a growing problem as heat pumps, EV chargers and other single-phase loads spread.

The workshop had two sessions:

1. **DSO data workflows for detecting and optimising phase imbalances.** Groups picked a concrete challenge and mapped the workflow on a poster: who is involved (for example data analysts, operations technicians and grid planners), which actions they take, which data and services they need, and what outcome they want. Services from the project, such as phase imbalance screening, smart-meter connection issue reports, customer issue diagnosis and phase imbalance mitigation, were placed where they would help. One group traced a loop from identifying phase imbalance and zero-phase current, through choosing actions and measuring the result, back to refining the calculation, with the goal of minimising zero-phase current.
2. **Opportunities to share data for stakeholder engagement**, discussing what data DSOs could share, and with whom.

Each group closed by reflecting on four questions: which actions are low-effort but high-impact, what the technical, organisational and regulatory barriers are, how workflows differ between large and small DSOs, and which services they would consider outsourcing.

<div class="post-gallery">
  <figure class="post-photo">
    <img src="{{ '/images/posts/3pi-workshop-intro.jpg' | relative_url }}" alt="Workshop facilitator introducing the session to seated participants" loading="lazy">
  </figure>
  <figure class="post-photo">
    <img src="{{ '/images/posts/3pi-workshop-groupwork.jpg' | relative_url }}" alt="Participants working in groups at tables, with a slide titled Step 1: Challenge and Workflow Outcome on the screen" loading="lazy">
  </figure>
</div>

<div class="post-gallery post-gallery--nocrop">
  <figure class="post-photo">
    <img src="{{ '/images/posts/3pi-workshop-poster-zero-phase.jpg' | relative_url }}" alt="Workflow poster with sticky notes: identify phase imbalance, identify zero-phase current, identify actions, measure result, refine calculation, with the outcome minimise zero-phase current" loading="lazy">
    <figcaption>A workflow for reducing zero-phase current.</figcaption>
  </figure>
  <figure class="post-photo">
    <img src="{{ '/images/posts/3pi-workshop-poster-workflow.jpg' | relative_url }}" alt="Densely filled workflow poster with many sticky notes mapping actors, data requests, services and outcomes for handling phase imbalance in operations" loading="lazy">
    <figcaption>A DSO operations workflow, from alarms and data requests to corrective action.</figcaption>
  </figure>
</div>

The findings fed into the project's last phase and into the [final conference at DTU Risø in June]({{ '/posts/2026/06/3phaseinsight-final-conference/' | relative_url }}). More about the project, its deliverables and the open-source code is on the [3PhaseInsight project page](https://wind.dtu.dk/3PhaseInsight).

Thanks to all the DSOs and stakeholders who took part.
