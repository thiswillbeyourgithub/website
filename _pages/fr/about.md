---
title: "À propos"
ref: about
author_profile: true
lang: fr
permalink: /fr/about
---

> *JE PRENDS L’ENGAGEMENT SOLENNEL de consacrer ma vie au service de l’humanité;*
>
> *JE PARTAGERAI mes connaissances médicales au bénéfice du patient et pour les progrès des soins de santé;*
>
> [Déclaration de Genève de l'AMM](https://www.wma.net/fr/policies-post/declaration-de-geneve/)

{% include french_translation_disclaimer.md %}

Cette page est une introduction informelle à qui je suis et ce que je fais.

Ma présentation plus formelle est à [CV](../fr/cv).

Je fais de mon mieux pour maintenir une page listant les outils que j'utilise pendant mon internat de psychiatrie : [OUTILS](./tools).

**Ouvert aux collaborations.** *Si quelque chose sur cette page vous parle, n'hésitez pas à [me contacter](./contact). En 2026, mon internat me laisse un peu de temps, et je serais heureux de rejoindre des projets où je peux être utile, de façon rémunérée ou non. À l'avenir, j'aimerais faire un master puis une thèse, donc je serais également ravi d'avoir des nouvelles d'un laboratoire ou d'une équipe que cela intéresserait.*
{: .notice--purple}


## Contexte

Depuis mes 10 ans environ, je voulais faire quelque chose en *psy*. Quelques années plus tard, cela s'est cristallisé : *psychiatre* était mon métier de rêve ultime.

Je voulais la médecine et l'informatique, non par stratégie mais parce que j'aime sincèrement les deux. Comme aucun cursus français ne le permet, j'ai construit le versant informatique sur mon temps libre.

## Formation

J'ai suivi les cours avancés de maths/physique/chimie en [classe prépa](https://fr.wikipedia.org/wiki/Classe_pr%C3%A9paratoire_aux_grandes_%C3%A9coles), puis je suis allé en [fac de médecine](https://fr.wikipedia.org/wiki/Universit%C3%A9_Paris_Cit%C3%A9) durant laquelle j'ai effectué un stage de recherche de M1 de 2 mois à [NeuroSpin](https://fr.wikipedia.org/wiki/NeuroSpin) créant de zéro une bibliothèque de visualisation et d'évaluation de clusters pour les neurosciences. En 2025 j'ai commencé mon [internat de médecine](https://fr.wikipedia.org/wiki/Interne_des_h%C3%B4pitaux_en_France) en psychiatrie à Paris, France. La même année, j'ai créé une entreprise unipersonnelle (auto-entreprise). Cela était nécessaire pour des raisons légales lors de la fourniture de services à une association française.

J'ai commencé à coder vers l'âge de 12 ans. J'ai toujours été profondément engagé envers l'open source - chaque fois que possible je rends mon code publiquement disponible sur [mon github](https://github.com/thiswillbeyourgithub/). Voici quelques statistiques :

[![(Cliquez ici si ca ne charge pas)](https://gstats.olicorne.org)](https://uncached.gstats.olicorne.org)

La plupart de ce que j'ai construit est parti d'un problème que j'ai rencontré moi-même, et a fini publié au cas où cela aiderait quelqu'un d'autre. Quelques exemples :
- Expérimenter avec les [embeddings haute dimension](https://fr.wikipedia.org/wiki/Plongement_lexical) m'a conduit à créer [QuestEA](https://github.com/thiswillbeyourgithub/QuestEA) et à en discuter avec des chercheurs travaillant sur des questions proches. L'objectif étant de découvrir des motifs cachés dans les questionnaires médicaux permettant d'unifier des jeux de données partiellement disjoints.
- Pour interroger ma large collection de documents médicaux en langage naturel, j'ai créé [wdoc](https://github.com/thiswillbeyourgithub/wdoc/), un outil basé sur le RAG capable d'ingérer des dizaines de formats de fichiers et de résumer récursivement des documents de longueur arbitraire. Il s'est révélé crucial pour trouver rapidement des sources officielles dans des situations médicales à enjeux relativement élevés, et a depuis suscité l'intérêt d'avocats et d'autres professionnels. (Pour être clair : aucune donnée de patient n'est jamais impliquée, pas même anonymisée, et pas même sur des serveurs que j'héberge moi-même.)
- Expérimenter avec l'[interprétabilité de l'IA](https://en.wikipedia.org/wiki/Explainable_artificial_intelligence) m'a conduit à forker la bibliothèque [repeng](https://github.com/thiswillbeyourgithub/repeng-research-fork) pour tester diverses techniques de modification de vecteurs haute dimension pour orienter son comportement.
- Frustré par mon sommeil, j'ai créé de zéro [SleepTk](https://github.com/thiswillbeyourgithub/SleepTk_pinetime_sleep_tracker), une application de suivi du sommeil pour une [montre intelligente open source](https://pine64.org/devices/pinetime/) avec une alarme par vibration basée sur des motifs pour me réveiller au moment optimal et sans réveiller ma moitié. Après des années d'utilisation quotidienne, j'ai organisé une bug bounty pour la réécrire en C sur un OS optimisé afin d'obtenir une bien meilleure autonomie de batterie. Je l'utilise toujours chaque nuit.
- Plus d'exemples à [PROJETS](./projects).


## Intérêts
Mon intérêt principal a toujours tourné autour des neurosciences avec un focus sur la psychiatrie.

Vers 2015, je me suis intéressé à l'IA/ML donc naturellement je suis fortement attiré par la psychiatrie computationnelle.

Je suis enthousiaste quant à la façon dont la recherche en IA fera progresser la recherche en psychiatrie, améliorant la vie des patients.

En même temps, les observations cliniques de la psychiatrie pourraient éclairer des systèmes d'IA plus robustes et interprétables qui servent mieux les besoins humains.

En ce moment, je suis particulièrement intéressé par les approches [big data](https://fr.wikipedia.org/wiki/Big_data) et [datascience](https://fr.wikipedia.org/wiki/Science_des_donn%C3%A9es) appliquées aux questions de [nosographie](https://fr.wikipedia.org/wiki/Nosographie) en [psychiatrie de précision](https://fr.wikipedia.org/wiki/M%C3%A9decine_de_pr%C3%A9cision) (approches [dimensionnelles ou catégorielles](https://fr.wikipedia.org/wiki/Classification_des_troubles_mentaux), [phénotypage computationnel](https://pmc.ncbi.nlm.nih.gov/articles/PMC7219680/), [HiTOP](https://en.wikipedia.org/wiki/Hierarchical_taxonomy_of_psychopathology), [RDoC](https://en.wikipedia.org/wiki/Research_Domain_Criteria), [B-SNIP](https://www.nimh.nih.gov/news/science-updates/2015/biomarkers-outperform-symptoms-in-parsing-psychosis-subgroups), [normative modelling](https://www.nature.com/articles/s41596-022-00696-5), ...).

## Choses que j'aime (en plus de prendre soin de mes patients)

*Sans ordre particulier :*

- La [Déclaration de Genève](https://fr.wikipedia.org/wiki/D%C3%A9claration_de_Gen%C3%A8ve), la version moderne du serment médical.
- L'[innovation frugale](https://fr.wikipedia.org/wiki/Innovation_frugale). L'idée que des personnes [agiles](https://fr.wikipedia.org/wiki/M%C3%A9thode_agile) et polyvalentes puissent parfois construire des choses utiles avec peu de moyens.
- La médecine. À la fois pour aider les autres et pour [mieux se connaitre](https://fr.wikipedia.org/wiki/Gnothi_seauton). Et parce qu'être auprès de mes patients est quelque chose que j'adore vraiment !
- Les logiciels/matériels [open source](https://en.wikipedia.org/wiki/Free_and_open-source_software) ([y compris ce site web](https://github.com/thiswillbeyourgithub/website)). Je fais partie d'[InterHop](https://interhop.org/nous/) (et suis aussi donateur !).
- Quand les briques auxquelles j'ai participé ont des [intérêts composés](https://fr.wikipedia.org/wiki/Int%C3%A9r%C3%AAts_compos%C3%A9s) positifs.
- Appliquer la [Règle d'Or](https://fr.wikipedia.org/wiki/R%C3%A8gle_d%27or).
- Les [raisonnements bayésiens](https://fr.wikipedia.org/wiki/Probabilit%C3%A9_bay%C3%A9sienne) (cf [vidéo de Julia Galef](https://www.youtube.com/watch?v=BrK7X_XlGB8)).
- Réparer des choses.
- Les systèmes [robustes](https://fr.wikipedia.org/wiki/Antifragilit%C3%A9), [distribués](https://fr.wikipedia.org/wiki/Calcul_distribu%C3%A9), [décentralisés](https://fr.wikipedia.org/wiki/Architecture_distribu%C3%A9e).
    - <details><summary>Plus</summary>
            <ul>
                <li>J'ai une fascination profonde pour l'<a href="https://fr.wikipedia.org/wiki/%C3%89mergence">émergence</a> et l'<a href="https://fr.wikipedia.org/wiki/Auto-organisation">auto-organisation</a></li>
                <li>La première essentielle, je pense, pour comprendre la conscience. Et la seconde est très connectée à mon intérêt pour les systèmes distribués et décentralisés (par ex. <a href="https://fr.wikipedia.org/wiki/Protocole_AT">AT Protocol</a>, <a href="https://github.com/markqvist/Reticulum/">Reticulum</a>, <a href="https://github.com/PrimeIntellect-ai/prime-iroh/">PRIME-IROH</a>, <a href="https://github.com/mudler/edgevpn">edgevpn</a>, <a href="https://nostr.com/">Nostr</a>, <a href="https://fr.wikipedia.org/wiki/Type_de_donn%C3%A9es_r%C3%A9pliqu%C3%A9_sans_conflit">Conflict-Free-Replicated-Data-Type</a>, ...).</li>
                <li>À mon avis, les deux sont profondément liés aux neurosciences et seront utiles pour aider les patients.</li>
            </ul>
        </details>

- Le chiffrement par défaut et les technologies respectant la vie privée.
- L'[auto-hébergement](https://fr.wikipedia.org/wiki/Auto-h%C3%A9bergement_(Internet)) de services pour moi et les gens autour de moi (y compris [ce site web](https://github.com/thiswillbeyourgithub/website)).
- [HackerNews](https://news.ycombinator.com/).
- Le mouvement [IndieWeb](https://indieweb.org/).
