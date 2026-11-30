---
layout: cv-layout
title: "International CV"
ref: cv
permalink: /en/cv
author_profile: false
lang: en
redirect_from:
    - /resume
    - /en/resume
    - /cv
    - /cv_en
    - /en/cv_en
---


{% include base_path %}

<p class="no-print">
  <a href="https://github.com/thiswillbeyourgithub/website/blob/master/_pages/en/cv.md">Page Source Code</a>
  |
  <a href="#" onclick="window.print(); return false;" data-umami-events="cv_en_download_link">Download PDF</a>
  |
  <a href="../../fr/cv" data-umami-events="cv_en_to_fr_link">French version here / Version en français ici</a>
</p>

<div class="cv-header">
  <h1>Olivier Cornelis</h1>
  <div class="cv-info">
    <div class="cv-info-item">
      <strong>Email:</strong> <a href="mailto:cv@oliviercornelis.fr">cv@oliviercornelis.fr</a>
    </div>
    <div class="cv-info-item">
      <strong>Website:</strong> <a href="https://olicorne.org">olicorne.org</a>
    </div>
    <div class="cv-info-item">
      <strong>Location:</strong> Paris, France
    </div>
    <div class="cv-info-item">
      <strong>ORCID:</strong> <a href="https://orcid.org/0000-0002-5445-4679">0000-0002-5445-4679</a>
    </div>
    <div class="cv-info-item">
      <strong>GitHub:</strong> <a href="https://github.com/thiswillbeyourgithub/">@thiswillbeyourgithub</a> (<a href="https://gstats.olicorne.org">top ~2.3%</a>, 2024-26, pre- & post-AI)
    </div>
    <div class="cv-info-item">
      <strong>Generated on:</strong> {{ site.time | date: "%d %b %Y" }}
    </div>
  </div>
</div>



# Education
* [Psychiatry residency](https://en.wikipedia.org/wiki/Medical_education_in_France#Third_cycle_of_the_medical_studies) (French DES) - since 2025
    * Paris Cité University, Paris Psychiatry program, Program director: Prof. Caroline DUBERTRET
    * Completed the optional neuropsychiatry seminar "Neuro-psychiatric approach to behavioral disorders", Prof. Philippe FOSSATI, Pitié-Salpêtrière University Hospital (Paris) - 2026
* First year of Master's degree (M1) - 2019-2025
    * Health Research Track, Neuroscience, Genetics, R programming, Paris Cité University
    * Reviewers: Dr Anton IFTIMOVICI (MD-PhD), Dr Estelle PRUVOST-ROBIEUX (MD-PhD), Dr Adeline-Alice BONNARD (MD)
* Medical school, undergraduate and graduate cycles (French DFGSM and DFASM) - 2016-2025
    * Paris Cité University, Bichat campus
* [Intensive undergraduate program in mathematics, physics and chemistry](https://en.wikipedia.org/wiki/Classe_pr%C3%A9paratoire_aux_grandes_%C3%A9coles) (French CPGE) - 2015-2016
    * Lycée Carnot, Paris, Physics Chemistry section (PCSI-PC)



# Internships & Experience
* *[French Society of Anaesthesia and Intensive Care](https://sfar.org/) datathon*, with [InterHop](https://interhop.org/), Paris, France - 2026
    * In charge of AI within the organizing team: design and management of an AI backend (>50 participants, multi-GPU LLM and RAG)
* *NeuroSpin*, UNICOG team of Prof. Stanislas DEHAENE, subteam led by Prof. Béchir JARRAYA, Gif-sur-Yvette, France - 2022
    * Master's internship: Computational modeling of consciousness states via fMRI, Python library development, Machine learning, High-dimensional data clustering
* *Dartmouth College (Ivy League)*, Prof. Chris AMOS, Hanover, NH, USA - 2015
    * One-month internship at *Geisel School of Medicine*, R programming, see publication


# Skills
## Computer Science
* **AI** LLM (pytorch, scikit-learn, huggingface, ...), agents (LangChain, DIY), interpretability (*representation engineering*), embedding-based search (RAG, wdoc), image generation, ASR/STT *finetuning* and training-dataset creation, optimizations for offline medical inference
* **Clinical tooling** contributed to open, offline speech recognition for French medical dictation ([UltiMed](https://github.com/UltiMed-Org), [Plumed](https://plumed.fr/)), with the aim of reducing documentation time without sending patient audio to third parties
* **Machine Learning and big data** PCA, T-SNE, UMAP, TFIDF, numpy, pandas, regexp, complexity, optimization
* **Unix proficiency** (GNU/Linux, OSX), system administration (remote server management and self hosting, deployment), algorithmic complexity, advanced shell concepts (zsh/bash) and regexp, user interfaces (WebUI/GUI/CLI), vi/vim/neovim, Web development
* **Collaboration software proficiency** git, Jupyter Notebook, markdown
* **Free/Open Source Software** strong commitment ([top ~2.3% on GitHub](https://gstats.olicorne.org), 2024-26 pre- & post-AI, 7k+ PyPI downloads/month, [InterHop](https://interhop.org/), [DataForGood](https://dataforgood.fr/))
* **Healthcare related websites** made multiple websites for colleagues and patients, always free and open source (drug information, document transfer, audio transcription, ...)
* **Hardware knowledge** soldering, software/hardware sizing and resource optimization, server assembly, embedded systems (micropython, smartwatch)

## Language
- French native
* English level C1/C2 (3 cumulative months in North America)
* Spanish level A2
* German level A1-A2

## Other
* Driver's license (category B)

# Publication
  <ul class="publications">{% for post in site.publications reversed %}
    {% if post.lang == page.lang %}
    {% include archive-single-cv.html %}
    {% endif %}
  {% endfor %}</ul>

# Online Training
* **Inria** - 2021
    * *Reproducible Research: Methodological Principles for Transparent Science*
    * *Bioinformatics: Algorithms and Genomes*
    * *Python 3: From Fundamentals to Advanced Language Concepts*
* **HuggingFace** : *Natural Language Processing Machine Learning Course* - 2021

# Personal Interests
- Organizer of in-person meetups for an online community focused on AI risks and rationality
- Cinema enthusiast, locks, film photography, sports
