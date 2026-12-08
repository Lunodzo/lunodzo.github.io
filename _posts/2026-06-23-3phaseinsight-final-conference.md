---
title: '3PhaseInsight final conference: Toward Low Voltage Grid Transparency'
date: 2026-06-23
permalink: /posts/2026/06/3phaseinsight-final-conference/
og_image: posts/3pi-conf-demo.jpg
tags:
  - news
  - 3phaseinsight
  - smart-meters
  - dtu
---

The 3PhaseInsight project, which I have been part of at DTU Wind and Energy Systems, held its final conference on 23 June 2026 in the DemoLab at DTU Risø in Roskilde. I presented a demo of the 3PhaseInsight data platform, focusing on its Streamlit-based user interface.

<figure class="post-photo">
  <img src="{{ '/images/posts/3pi-conf-demo.jpg' | relative_url }}" alt="Lunodzo presenting the 3PhaseInsights Data Apps Showcase, a Streamlit app shown on a large screen, at the final conference" loading="lazy">
  <figcaption>Demonstrating the 3PhaseInsight Data Apps Showcase, the platform's Streamlit interface.</figcaption>
</figure>

3PhaseInsight looks at how the three-phase measurements that existing smart meters already record can help distribution system operators (DSOs) manage low-voltage grids. Electrification brings many single-phase loads, such as heat pumps and EV chargers, which make phase imbalance and harmonic distortion worse. Using per-phase meter data to detect and reduce those problems lets operators make better use of grid capacity without heavy infrastructure investment. Our partner Radius reconfigured about 100,000 installed smart meters across Zealand to record three-phase data, giving the project an unusually large real-world dataset. The consortium was DTU Wind and Energy Systems, INILAB and Radius, with funding from ELFORSK.

The conference brought together DSOs, service providers, electricians, industry and researchers under the theme *creating value from meter data beyond billing*. The programme included:

- **Results from the data apps.** One example: detecting heat pumps, EV chargers and PV from per-phase data showed that single-phase installations favour phase L1. For EV chargers, 43.8% sat on L1, compared with 29.0% on L2 and 27.2% on L3, which points to a systematic bias in how non-three-phase devices are installed.
- **A modular, interoperable framework.** INILAB presented the 3Phi framework, the platform's interoperability layer. It can create data models automatically, ingest raw files, and connect to any storage, cloud or local, through a common `BaseConnector`, so data apps can run directly in a host's existing environment.
- **Demos of the platform.** I showed the platform's Streamlit user interface, including its data apps such as the smart-meter classifier and the topology-aware Data Explorer (screenshots below).
- **A panel discussion** on low-voltage grid transparency, and **interactive workshops** on data interoperability, services and data sharing.

<div class="post-gallery">
  <figure class="post-photo">
    <img src="{{ '/images/posts/3pi-conf-appliance-insight.jpg' | relative_url }}" alt="Presenter in front of a slide titled Insight: Customer Installations with Imbalance bias, showing detected appliances by phase" loading="lazy">
  </figure>
  <figure class="post-photo">
    <img src="{{ '/images/posts/3pi-conf-framework.jpg' | relative_url }}" alt="INILAB presenter in front of a slide titled A modular interoperable framework, describing the 3Phi framework" loading="lazy">
  </figure>
  <figure class="post-photo">
    <img src="{{ '/images/posts/3pi-conf-panel.jpg' | relative_url }}" alt="Panel discussion with five panellists and a moderator in front of the audience" loading="lazy">
  </figure>
</div>

<figure class="post-photo">
  <img src="{{ '/images/posts/3phaseinsight-streamlit-topology.png' | relative_url }}" alt="Streamlit Data Explorer showing low-voltage grid topology: secondary substations connected to transformers, LV feeders and cabinets, each feeder and cabinet labelled with meter count, time series, data-quality flags and data availability" loading="lazy">
  <figcaption>The Data Explorer in the 3PhaseInsight data platform's Streamlit interface: grid topology from substation to cabinet, with meter counts and data availability per feeder and cabinet.</figcaption>
</figure>

<figure class="post-photo post-photo--natural">
  <img src="{{ '/images/posts/3phaseinsight-streamlit-overview.png' | relative_url }}" alt="Bar charts of the components in the exported topology and of the connection types between nodes" loading="lazy">
  <figcaption>Topology overview: the components in the exported network and the connection types between them.</figcaption>
</figure>

<figure class="post-photo">
  <img src="{{ '/images/posts/3pi-conf-group.jpg' | relative_url }}" alt="Group photo of conference participants outdoors at DTU Risø under a clear blue sky" loading="lazy">
  <figcaption>Participants at the 3PhaseInsight final conference, DTU Risø.</figcaption>
</figure>

This conference followed our [DSO workshop in Kolding in May]({{ '/posts/2026/05/3phaseinsight-dso-workshop/' | relative_url }}).

**Results and resources**

- Conference recordings: [DTU Panopto](https://panopto.dtu.dk/Panopto/Pages/EmbeddedList.aspx?folderID=b26d0852-a4fc-4646-9525-b47a00137760&embedded=1)
- Project page and deliverables: [wind.dtu.dk/3PhaseInsight](https://wind.dtu.dk/3PhaseInsight)
- Data pipeline source code: [github.com/3PhaseInsight](https://github.com/orgs/3PhaseInsight/repositories)
- Deliverables on Zenodo, including [use cases for data apps and pipelines](https://zenodo.org/records/20793151), [opportunities for three-phase smart-meter data](https://doi.org/10.5281/zenodo.21071234), the [data specification](https://zenodo.org/records/21071610) and [data infrastructure](https://zenodo.org/records/21071943), and [data pipeline showcase results](https://zenodo.org/records/21072541)
- Project updates: [3PhaseInsight on LinkedIn](https://www.linkedin.com/company/3phaseinsight/)

Thanks to everyone at INILAB, Radius and DTU, and to all the participants who joined the conference.
