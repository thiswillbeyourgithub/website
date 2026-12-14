---
title: "Tools"
lang: en
ref: tools
permalink: /en/tools
redirect_from:
    - /tools
---

{% include base_path %}

On this page, I try to keep track of resources I think can be useful to psychiatry residents and doctors alike.

{% include toc_wide %}

# Helper tools
*Some of these are tools I made; fuller descriptions are on [PROJECTS](./projects). (To be clear: no patient data is ever involved, not even anonymized, and not even on servers I run myself.)*

- I made [Plumed](https://plumed.fr/) to dictate medical French into any application without the audio leaving the computer. It is a fork of [Murmure](https://github.com/Kieirra/murmure) that adds the [UltiMed](https://github.com/UltiMed-Org) model and the correction rules from Parakeet Web's medical mode (Windows, macOS, Linux). [Website and download](https://plumed.fr/).

  <a href="https://plumed.fr/"><img alt="Plumed" src="{{ base_path }}/images/plumed.png" onerror="this.onerror=null;this.src='https://raw.githubusercontent.com/plumedorg/plumed/main/docs/screenshots/accueil.png';"></a>

  - I made [Parakeet Web](https://parakeetweb.olicorne.org/?mode=medical) to turn speech into text on locked-down machines: the model runs in the browser itself, so nothing is sent anywhere. It can load a French medical finetune I trained ([model](https://huggingface.co/Olicorne/parakeet-tdt-0.6b-v3-ultra-UltiMed-v2-onnx), from an open [dataset](https://huggingface.co/datasets/Olicorne/UltiMed-ASR-FR-v2) I built for it, see [UltiMed](https://github.com/UltiMed-Org)), which makes far fewer errors than the base model on technical medical vocabulary. Both are freely licensed, so any team or vendor can reuse them rather than rebuild them. [Public instance](https://parakeetweb.olicorne.org), [source code](https://github.com/thiswillbeyourgithub/parakeet_web).

- I made [psychiatheque](https://psychiatheque.olicorne.org), a search over psychiatry guidelines and recommendations that shows the matching passage on its original page, so you read the source itself rather than a summary. [Public instance](https://psychiatheque.olicorne.org), [source of the software](https://github.com/thiswillbeyourgithub/justelesdocs).

- I made [justelesRCP](https://justelesrcp.olicorne.org) to look up drug data faster: the official French RCP sheets (ANSM/BDPM/EMA open data, around 15,600 medications) as a fast, ad-free site with AI-based plain-language search. [Public instance](https://justelesrcp.olicorne.org), [source code](https://github.com/thiswillbeyourgithub/justelesRCP).

- I made [justelaCIM](https://cim.olicorne.org) to find a diagnosis code faster: ICD-10 (French PMSI version) and ICD-11, searchable by describing the condition in your own words. [Public instance](https://cim.olicorne.org), [source code](https://github.com/thiswillbeyourgithub/justelaCIM).

- I made [neurarium](https://neurarium.olicorne.org/?lang=en), an effort to turn neuroscience knowledge into structured data with an intuitive viewer: regions, projections, receptors, psychiatric drugs and their metabolism, each entry carrying its source and how well it was checked. [Public instance](https://neurarium.olicorne.org/?lang=en), [source code](https://github.com/thiswillbeyourgithub/neurarium).

  <a href="https://neurarium.olicorne.org/?lang=en"><img alt="neurarium" src="{{ base_path }}/images/neurarium.webp" onerror="this.onerror=null;this.src='https://raw.githubusercontent.com/thiswillbeyourgithub/neurarium/refs/heads/main/docs/images/preview.webp';"></a>

  - I made [DrugsMap](https://drugsmap.olicorne.org/), built on [neurarium](https://neurarium.olicorne.org/?lang=en)'s data, to see at a glance which psychiatric drugs have similar receptor profiles, for example antipsychotics on D2 vs 5-HT2A or antidepressants on SERT vs NET. [Public instance](https://drugsmap.olicorne.org/), [source code](https://github.com/thiswillbeyourgithub/neurarium/blob/main/public/drugs-map/README.md).

    <a href="https://drugsmap.olicorne.org/#dmcat=antipsychotic_atypical,antipsychotic_conventional&dmmkt=0&dmtgt=aadc,comt,d1,d2,d3,d4,d5,dat,mao_b,vmat2,ache,bche,m1,m2,m3,m4,m5,nachr_a4b2,nachr_a7,h1,h2,h3,h4"><img alt="DrugsMap" src="{{ base_path }}/images/drugsmap.en.png" onerror="this.onerror=null;this.src='https://raw.githubusercontent.com/thiswillbeyourgithub/neurarium/refs/heads/main/public/drugs-map/screenshot.en.png';"></a>

  - I made the [taper planner](https://neurarium.olicorne.org/taper), built on [neurarium](https://neurarium.olicorne.org/?lang=en)'s data, to propose stepwise withdrawal plans for a psychiatric drug, each step lowering the modeled receptor occupancy by the same amount, using the tablets and drops sold in France. [Public instance](https://neurarium.olicorne.org/taper), [source code](https://github.com/thiswillbeyourgithub/neurarium/blob/main/public/taper/README.md).

    <a href="https://neurarium.olicorne.org/taper#tpd=citalopram&tpdose=40"><img alt="Taper planner" src="{{ base_path }}/images/taper.en.png" onerror="this.onerror=null;this.src='https://raw.githubusercontent.com/thiswillbeyourgithub/neurarium/refs/heads/main/public/taper/screenshot.en.png';"></a>

- I made [psymap](https://psymap.olicorne.org) to find the adult and child psychiatric sector of an address in Île-de-France, with the contact details of the CMP, from the [Psycom mental health guides](https://www.psycom.org/sorienter/les-guides-sante-mentale/), and print a sheet for the patient (always check the guide). [Public instance](https://psymap.olicorne.org), [source code](https://github.com/thiswillbeyourgithub/psymap).

  <a href="https://psymap.olicorne.org"><img alt="psymap" src="{{ base_path }}/images/psymap.webp" onerror="this.onerror=null;this.src='https://raw.githubusercontent.com/thiswillbeyourgithub/psymap/refs/heads/main/docs/screenshot.webp';"></a>

- I made [CatatoGIF](https://catatogif.olicorne.org){: #catatogif} from the [University of Rochester BFCRS videos](https://www.urmc.rochester.edu/psychiatry/divisions/collaborative-care-and-wellness/bush-francis-catatonia-rating-scale/bfcrs): short loops of each item of the Bush-Francis Catatonia Rating Scale with the dialogue as subtitles, to check a sign at a glance. [Public instance](https://catatogif.olicorne.org), [source code](https://github.com/thiswillbeyourgithub/catatogif).

  <a href="https://catatogif.olicorne.org"><img alt="CatatoGIF" src="{{ base_path }}/images/catatogif.en.webp" onerror="this.onerror=null;this.src='https://raw.githubusercontent.com/thiswillbeyourgithub/catatogif/refs/heads/main/docs/screenshot.en.webp';"></a>

- I made [WebSend](https://websend.olicorne.org) to scan documents without a flatbed scanner: open the page on your phone and on the computer, and the photo transfers directly between the two, end-to-end encrypted. [Public instance](https://websend.olicorne.org), [source code](https://github.com/thiswillbeyourgithub/WebSend).

- At [pdf.olicorne.org](https://pdf.olicorne.org) I host PDF tools (rotate, remove pages, split, merge, text recognition, etc.) that run entirely in your browser: your PDF never reaches a server. It is a [BentoPDF](https://github.com/alam00000/bentopdf) instance.

# Prescribing

- [Search by French indication](https://www.psychopharma.fr/recherche) by [PsychoPharma.fr](https://www.psychopharma.fr).
- [Benzodiazepine equivalence](https://www.psychopharma.fr/equivalence) by [PsychoPharma.fr](https://www.psychopharma.fr).
- [mg/ml/drops conversion](https://www.psychopharma.fr/conversion) by [PsychoPharma.fr](https://www.psychopharma.fr).
- [Antidepressant switch](https://www.psychopharma.fr/switch) by [PsychoPharma.fr](https://www.psychopharma.fr), and an English version on [Psychiatrienet](https://wiki.psychiatrienet.nl/wiki/SwitchAntidepressants). The two sometimes differ, so it is worth checking both.
- For prescribing to children and adolescents: [Pharmacologie SFPEADA](https://pharmacologie.sfpeada.fr), by the [Société Française de Psychiatrie de l'Enfant et de l'Adolescent](https://sfpeada.fr).

## General drug information
- [ClinPGx (formerly PharmGKB)](https://www.clinpgx.org/) ([described below](#enzymatic-interactions)).
- The `Résumé des Caractéristiques du Produit` accessed through the [Base de données publique du médicament](https://base-donnees-publique.medicaments.gouv.fr/).
- [Vidal](https://www.vidal.fr/) as well as [Hoptimal Vidal](https://hoptimal.vidal.fr/) ("hospital" version).
- To know which drugs are unavailable to patients: [Disponibilité des produits de santé](https://ansm.sante.fr/disponibilites-des-produits-de-sante/medicaments)
- For the pharmacology of neurology and psychiatry drugs: the [Collège National de Pharmacologie Médicale](https://pharmacomedicale.org/medicaments/par-specialites/category/neurologie-psychiatrie-3) website.
- The summary sheets by [Dr Igor Thiriez](https://igorthiriez.com/presentation/) (in French):
  - Antidepressants: [overview](https://igorthiriez.com/wp-content/uploads/2025/07/2025_atd.pdf), [switching antidepressants](https://igorthiriez.com/wp-content/uploads/2018/02/switch-atd1.pdf).
  - Antipsychotics: [overview](https://igorthiriez.com/wp-content/uploads/2024/07/2024_atp.pdf), [side effect comparison](https://igorthiriez.com/wp-content/uploads/2016/12/nles.pdf), [switching antipsychotics](https://igorthiriez.com/wp-content/uploads/2016/12/switch-atp.pdf), [extrapyramidal side effects](https://igorthiriez.com/wp-content/uploads/2021/01/effets-secondaires-extrapyramidaux.pdf).
  - Antipsychotics, by molecule: [aripiprazole](https://igorthiriez.com/wp-content/uploads/2020/02/aripiprazole.pdf), [clozapine](https://igorthiriez.com/wp-content/uploads/2020/04/clozapine.pdf), [loxapine or cyamemazine](https://igorthiriez.com/wp-content/uploads/2017/12/loxapacoutercian.pdf), [olanzapine](https://igorthiriez.com/wp-content/uploads/2020/02/olanzapine.pdf), [quetiapine](https://igorthiriez.com/wp-content/uploads/2020/04/quetiapine2.pdf), [risperidone](https://igorthiriez.com/wp-content/uploads/2019/12/risperidone.pdf).
  - Mood stabilizers: [overview](https://igorthiriez.com/wp-content/uploads/2017/08/2017-stabhum.pdf).
  - Benzodiazepines and hypnotics: [benzodiazepines](https://igorthiriez.com/wp-content/uploads/2025/06/bzd202531.pdf), [hypnotics](https://igorthiriez.com/wp-content/uploads/2017/08/2017-hypno.pdf).

## Enzymatic interactions
- [PharmFreq](https://pharmfreq.com/): nice widgets mapping the worldwide frequency of pharmacogenetic variants. Handy to weigh how likely a given metabolizer phenotype is for a patient depending on where their family comes from.
- Was recommended to me: [DDI-Predictor](https://www.ddi-predictor.org/), by the Hospices Civils de Lyon and / or University Claude Bernard Lyon I, Lyon, France.
- Seems rather complete and was recommended to me: [ClinPGx (formerly PharmGKB)](https://www.clinpgx.org/).
    - I noticed at least once a pretty wild oversimplification: the text on ClinPGx mentioned one cytochrome as being the main one, while the source actually explained that this one was actually the one that bound to the molecule the most but because it was less present it was actually not the main metabolizer of the given drug.
    - My conclusion is that the most reliable way to check enzymatic drug pathways is to use ClinPGx to reason but then read all the underlying sources' abstracts to reduce the chances of this happening again.
- [Drug Interaction Flockhart Table](https://medicine.iu.edu/internal-medicine/specialties/clinical-pharmacology/drug-interaction-flockhart-table) ([main table](https://drug-interactions.medicine.iu.edu/main-table), [search](https://drug-interactions.medicine.iu.edu/search)): seemed promising, seems to cite sources extensively but not yet sure about exhaustivity, 2021 initially but updated twice a year apparently.
    - But: does not mention lamotrigine, and only a subset of the known venlafaxine interactions.
- In French, from Switzerland:
    - Good table, was often recommended to me, 2017: [Interactions médicamenteuses, cytochromes P450 et P-glycoprotéine (Pgp)](https://www.hug.ch/sites/interhug/files/structures/pharmacologie_et_toxicologie_cliniques/a5_cytochromes_6_2.pdf)
    - Only about antidepressants, 2013: [Dosage plasmatique des médicaments antidépresseurs](https://www.revmed.ch/revue-medicale-suisse/2013/revue-medicale-suisse-377/dosage-plasmatique-des-medicaments-antidepresseurs)
- [SuperCYPsPred](https://insilico-cyp.charite.de/SuperCYPsPred/), 2020: this research website seemed to contain promising tools but they seemed to handle pretty badly their HTTPS certificates.

## Adverse effects

- [VigiAccess](https://www.vigiaccess.org/), by the WHO ([VigiBase data access](https://who-umc.org/vigibase-data-access/)): side effects of medications as reported worldwide, for example to check whether a medication has already been involved in cases of catatonia. These are spontaneous reports, so they do not tell how frequent an effect is.

# Formulas, clinical scales and scores

- [QTc calculation](https://www.psychopharma.fr/qtc) by [PsychoPharma.fr](https://www.psychopharma.fr).
- [Anticholinergic burden calculation (ACBcalc)](https://www.acbcalc.com/).
- For catatonia, I found the [videos of the BFCRS (Bush-Francis Catatonia Rating Scale)](https://www.urmc.rochester.edu/psychiatry/divisions/collaborative-care-and-wellness/bush-francis-catatonia-rating-scale/bfcrs) by the University of Rochester very helpful: each item of the scale is illustrated by a video, which makes the signs much easier to recognize.
  - See [CatatoGIF](#catatogif), which I made from these videos.

# Clinical
- Refresher sheets by [Tutorat TECT](https://tutorat-tect.org/fiches-de-stage/), handy to brush up on the basics: [ECG](https://tutorat-tect.org/wp-content/uploads/fiches-stage/Fiche%20ECG.pdf) ([mirror]({{ base_path }}/tutorat_TECT/Fiche%20ECG.pdf)), [chest X-ray](https://tutorat-tect.org/wp-content/uploads/fiches-stage/Fiche%20Radiologie%20Thoracique.pdf) ([mirror]({{ base_path }}/tutorat_TECT/Fiche%20Radiologie%20Thoracique.pdf)), [lab tests](https://tutorat-tect.org/wp-content/uploads/fiches-stage/Fiche%20Biologie.pdf) ([mirror]({{ base_path }}/tutorat_TECT/Fiche%20Biologie.pdf)).

# Psychotherapy
- [TCC Montréal](https://tccmontreal.com/): a great French-language resource on cognitive behavioral therapy (CBT).

# Misc

- [Code de la santé publique: psychiatric care](https://www.legifrance.gouv.fr/codes/section_lc/LEGITEXT000006072665/LEGISCTA000006155032/#LEGISCTA000024316521), the French laws governing psychiatric care, on Légifrance. Always good to have the official legal framework at hand.
    - Involuntary care at the request of a third party or in case of imminent danger: [articles L3212-1 and following](https://www.legifrance.gouv.fr/codes/section_lc/LEGITEXT000006072665/LEGISCTA000006171189/#LEGISCTA000024316653).
    - Involuntary care on decision of the State representative: [articles L3213-1 and following](https://www.legifrance.gouv.fr/codes/section_lc/LEGITEXT000006072665/LEGISCTA000006171188/#LEGISCTA000024316589).
    - Trusted person (personne de confiance): [article L1111-6](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000054137811).
    - Medical confidentiality: [article L1110-4](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000043895798), and the definition of the care team: [article L1110-12](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000031919050).
- [Information préoccupante template](https://www.conseil-national.medecin.fr/sites/default/files/cnom_modele_information_preoccupante.pdf) ([mirror]({{ base_path }}/cnom/cnom_modele_information_preoccupante.pdf), [source](https://www.conseil-national.medecin.fr/documents-demarches/documents-types-medecins/pratique/modele-dinformation-preoccupante)), the CNOM standard form to report a concern about a child who is, or may be, at risk.
- [History of Psychiatry](https://jillykid.github.io/psychiatric_timeline/), interactive timeline by [jillykid](https://bsky.app/profile/jillykid.bsky.social): psychopharmacology, neuroscience and psychotherapy side by side, decade by decade.
- [Euros For Docs](https://www.eurosfordocs.fr/): an easier way to search [Transparence-Santé](https://www.transparence.sante.gouv.fr/), the French database of industry payments to healthcare professionals.
