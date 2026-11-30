---
layout: cv-layout
title: "CV Français"
author_profile: false
lang: fr
ref: cv
permalink: /fr/cv
redirect_from:
    - /cv_fr
    - /fr/cv_fr
---

{% include base_path %}

<p class="no-print">
  <a href="https://github.com/thiswillbeyourgithub/website/blob/master/_pages/fr/cv.md">Code Source de cette Page</a>
  |
  <a href="#" onclick="window.print(); return false;" data-umami-events="cv_fr_download_link">Télécharger le PDF</a>
  |
  <a href="../../en/cv" data-umami-events="cv_fr_to_en_link">English version here / Version en anglais ici</a>
</p>

<div class="cv-header">
  <h1>Olivier Cornelis</h1>
  <div class="cv-info">
    <div class="cv-info-item">
      <strong>Email :</strong> <a href="mailto:cv@oliviercornelis.fr">cv@oliviercornelis.fr</a>
    </div>
    <div class="cv-info-item">
      <strong>Site web :</strong> <a href="https://olicorne.org">olicorne.org</a>
    </div>
    <div class="cv-info-item">
      <strong>Lieu :</strong> Paris, France
    </div>
    <div class="cv-info-item">
      <strong>ORCID :</strong> <a href="https://orcid.org/0000-0002-5445-4679">0000-0002-5445-4679</a>
    </div>
    <div class="cv-info-item">
      <strong>GitHub :</strong> <a href="https://github.com/thiswillbeyourgithub/">@thiswillbeyourgithub</a> (<a href="https://gstats.olicorne.org">top ~2.3%</a>, 2024-26, pré- & post-IA)
    </div>
    <div class="cv-info-item">
      <strong>Généré le :</strong> {{ site.time | date: "%d %b %Y" }}
    </div>
  </div>
</div>



# Formation
* Diplôme d'Études Spécialisées (DES) de Psychiatrie - depuis 2025
    * Université Paris Cité, Psychiatrie Paris, Coordination : Pre Caroline DUBERTRET
    * Validation du séminaire optionnel de neuropsychiatrie « Approche neuro-psychiatrique des troubles du comportement », Pr Philippe FOSSATI, Groupe Hospitalier Pitié-Salpêtrière (Paris) - 2026
* Master 1 (M1) - 2019-2025
    * Parcours Recherche en Santé, Neurosciences, Génétique, programmation en R, Université Paris Cité
    * Rapporteurs : Dr Anton IFTIMOVICI (MD-PhD), Dr Estelle PRUVOST-ROBIEUX (MD-PhD), Dr Adeline-Alice BONNARD (MD)
* Diplômes de Formation Générale (DFGSM) et Approfondie (DFASM) en Sciences Médicales - 2016-2025
    * Université Paris Cité, site Bichat
* Classe Préparatoire aux Grandes Écoles - 2015-2016
    * Lycée Général Carnot, section Physique Chimie (PCSI-PC)



# Stages & Expériences
* *Datathon de la [Société Française d'Anesthésie et de Réanimation](https://sfar.org/)*, avec [InterHop](https://interhop.org/), Paris, France - 2026
    * Responsable du volet IA de l'équipe d'organisation : conception et gestion d'un backend d'IA (>50 participants, LLM et RAG sur multi-GPU)
* *NeuroSpin*, équipe UNICOG du Pr Stanislas DEHAENE, sous-équipe dirigée par le Pr Béchir JARRAYA, Gif-sur-Yvette, France - 2022
    * Stage de M1 : Modélisation computationnelle des états de conscience via IRMf, développement de bibliothèques Python, apprentissage automatique, clustering de données de haute dimension
* *Dartmouth College (Ivy League)*, Pr Chris AMOS, Hanover, NH, USA - 2015
    * Stage d’un mois à la *Geisel School of Medicine*, programmation en R, cf publication


# Compétences
## Informatiques
* **IA** LLM (pytorch, scikit-learn, huggingface, ...), agents (LangChain, DIY), interprétabilité (*representation engineering*), recherche par *embeddings* (RAG, wdoc), génération d'images, *finetuning* ASR/STT et création de jeux de données d'entraînement, optimisations pour l'inférence médicale hors ligne
* **Outils cliniques** contribution à une reconnaissance vocale libre et hors ligne pour la dictée médicale en français ([UltiMed](https://github.com/UltiMed-Org), [Plumed](https://plumed.fr/)), dans le but de réduire le temps de rédaction sans envoyer l'audio des patients à des tiers
* **Machine Learning et big data** PCA, T-SNE, UMAP, TFIDF, numpy, pandas, regexp, complexité, optimisation
* **Environnement Unix** (GNU/Linux, OSX), administration système (gestion de serveurs distants et auto-hébergement, déploiement), complexité algorithmique, notions avancées du shell (zsh/bash) et regexp, interfaces utilisateur (WebUI/GUI/CLI), vi/vim/neovim, développement Web
* **Logiciels de collaboration** git, Jupyter Notebook, markdown
* **Logiciels Libres** engagement fort ([top ~2.3% sur GitHub](https://gstats.olicorne.org), 2024-26 pré- & post-IA, 7k+ téléchargements PyPI/mois, [InterHop](https://interhop.org/), [DataForGood](https://dataforgood.fr/))
* **Sites web liés à la santé** plusieurs sites réalisés pour des collègues et des patients, toujours gratuits et open source (informations sur les médicaments, transfert de documents, transcription audio, ...)
* **Notions de hardware** soudure, dimensionnement software/hardware et optimisations de ressources, assemblage de serveurs, embarqué (micropython, montre connectée)

## Linguistiques
- Français natif
* Anglais niveau C1/C2 (3 mois cumulés en Amérique du Nord)
* Espagnol niveau A2
* Allemand niveau A1-A2

## Autres
* Permis B

# Publication
  <ul class="publications">{% for post in site.publications reversed %}
    {% if post.lang == page.lang %}
    {% include archive-single-cv.html %}
    {% endif %}
  {% endfor %}</ul>

# Formations en ligne
* **Inria** - 2021
    * *Recherche reproductible : principes méthodologiques pour une science transparente*
    * *Bioinformatique : algorithmes et génomes*
    * *Python 3 : des fondamentaux aux concepts avancés du langage*
* **HuggingFace** : *Natural Language Processing Machine Learning Course* - 2021

# Centres d'intérêt
- Organisateur de rencontres physiques d'une communauté en ligne sur les risques inhérents à l'IA et la rationalité
- Cinéphile, serrurerie, photographie argentique, sport
