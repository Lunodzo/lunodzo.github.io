---
title: '3PhaseInsight wraps up: DSO workshop and final conference'
date: 2026-06-23
permalink: /posts/2026/06/3phaseinsight-final-conference/
og_image: posts/3phaseinsight-streamlit-topology.png
tags:
  - news
  - 3phaseinsight
  - smart-meters
  - dtu
---

The 3PhaseInsight project, which I have been part of at DTU Wind and Energy Systems, closed with a DSO workshop in May and a final conference at DTU Risø in June, where I presented a demo of the 3PhaseInsight data platform, focusing on its Streamlit-based user interface.

3PhaseInsight looks at how the three-phase measurements that existing smart meters already record can help distribution system operators (DSOs) manage low-voltage grids. Electrification brings many single-phase loads, such as heat pumps and EV chargers, which make phase imbalance and harmonic distortion worse. Using per-phase meter data to detect and reduce those problems lets operators make better use of grid capacity without heavy infrastructure investment. Our partner Radius reconfigured about 100,000 installed smart meters across Zealand to record three-phase data, giving the project an unusually large real-world dataset. The consortium was DTU Wind and Energy Systems, INILAB and Radius, with funding from ELFORSK.

**Workshop on DSO data workflows (18 May 2026, Kolding).** At Fjernvarmens Hus in Kolding, we ran two sessions with DSOs and other stakeholders: one on data workflows for detecting and optimising phase imbalances, and one on opportunities to share data for stakeholder engagement.

**Final conference: "Toward Low Voltage Grid Transparency" (23 June 2026, DTU Risø).** The final conference, held in the DemoLab at DTU Risø in Roskilde, brought together DSOs, service providers, electricians, industry and researchers under the theme *creating value from meter data beyond billing*. The programme included:

- demonstrations of the solutions developed in the project, including methods for detecting electrical appliances and analysing phase imbalance, as well as a demo of the 3PhaseInsight data platform, where I showed its Streamlit user interface;
- a panel discussion on low-voltage grid transparency;
- interactive workshops on data interoperability, services and data sharing, and on future directions for using three-phase meter data in LV grid management.

<figure class="post-photo">
  <img src="{{ '/images/posts/3phaseinsight-streamlit-topology.png' | relative_url }}" alt="Streamlit Data Explorer showing low-voltage grid topology: secondary substations connected to transformers, LV feeders and cabinets, each feeder and cabinet labelled with meter count, time series, data-quality flags and data availability" loading="lazy">
  <figcaption>The Data Explorer in the 3PhaseInsight data platform's Streamlit interface: grid topology from substation to cabinet, with meter counts and data availability per feeder and cabinet.</figcaption>
</figure>

<figure class="post-photo post-photo--natural">
  <img src="{{ '/images/posts/3phaseinsight-streamlit-overview.png' | relative_url }}" alt="Bar charts of the components in the exported topology and of the connection types between nodes" loading="lazy">
  <figcaption>Topology overview: the components in the exported network and the connection types between them.</figcaption>
</figure>

**Results and resources**

- Conference recordings: [DTU Panopto](https://panopto.dtu.dk/Panopto/Pages/EmbeddedList.aspx?folderID=b26d0852-a4fc-4646-9525-b47a00137760&embedded=1)
- Project page and deliverables: [wind.dtu.dk/3PhaseInsight](https://wind.dtu.dk/3PhaseInsight)
- Data pipeline source code: [github.com/3PhaseInsight](https://github.com/orgs/3PhaseInsight/repositories)
- Deliverables on Zenodo, including [use cases for data apps and pipelines](https://zenodo.org/records/20793151), [opportunities for three-phase smart-meter data](https://doi.org/10.5281/zenodo.21071234), the [data specification](https://zenodo.org/records/21071610) and [data infrastructure](https://zenodo.org/records/21071943), and [data pipeline showcase results](https://zenodo.org/records/21072541)
- Project updates: [3PhaseInsight on LinkedIn](https://www.linkedin.com/company/3phaseinsight/)

Thanks to everyone at INILAB, Radius and DTU, and to all the participants who joined the workshops and the conference.
