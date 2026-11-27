<p align="center">
  <img src="images/00_banniere.png" alt="Audit de conformité APDP : SèdoPay SA" width="100%">
</p>

# Audit de conformité APDP : SèdoPay SA

Audit complet de la conformité d'une **fintech fictive de mobile money et de micro-crédit** au droit béninois de la protection des données personnelles. Nous avons joué le rôle d'un cabinet de conformité : examiner comment l'entreprise traite les données de ses clients, mesurer l'écart avec le **Livre V du code du numérique**, puis produire tout ce que l'**APDP** (Autorité de protection des données à caractère personnel) exige avant d'autoriser le service.

> Projet fil rouge du cours de protection des données personnelles à SCITI (Seme City Institute of Technology and Innovation), année 2026-2027.
> **Groupe :** KOBA David (chef de projet, cadre juridique) · **ALARA Imdad** (analyste données et risques) · DAG Bienvenu (sécurité et conformité opérationnelle)

▶️ **[Voir la présentation de soutenance en ligne](https://htmlpreview.github.io/?https://github.com/imdadalara-bot/sedopay-audit-conformite-apdp/blob/main/presentation/Presentation_SedoPay_SCITI.html)** (15 diapos, flèches du clavier pour naviguer)
📄 **[Lire le dossier de conformité final (L3, 16 pages)](livrables/L3_Dossier_de_conformite.pdf)**

---

## Le cas étudié

**SèdoPay SA** est un émetteur de monnaie électronique agréé par la BCEAO : 350 000 clients, 1 200 agents, présent dans les 12 départements du Bénin. Son service **Sèdo Express** prête de 5 000 à 200 000 FCFA sur le téléphone, en partenariat avec un système financier décentralisé (SFD).

> L'organisation est fictive. Elle s'appelait KoriPay SA dans les premiers livrables. Les références juridiques viennent du texte du code du numérique et des outils officiels de l'APDP.

**Ce que l'audit a révélé :** Sèdo Express fonctionnait depuis près de trois ans **sans aucune autorisation de l'APDP**, alors qu'il cumule **cinq motifs d'autorisation préalable** (art. 407) : numéro national d'identification, biométrie, interconnexion de fichiers, transfert hors du Bénin et décision automatisée. Le service s'exposait à une sanction pouvant atteindre **50 millions de FCFA**.

| Risque majeur | Recommandation |
|---|---|
| Traitement illicite : aucune formalité, aucun DPO | Désigner un DPO et déposer la demande d'autorisation |
| Profilage excessif : contacts, SMS et position utilisés pour noter les clients | Arrêter ces collectes et purger l'historique |
| Recouvrement intrusif : des proches appelés, la dette révélée | Charte de recouvrement et audit du recouvreur |
| Exclusion sans recours : refus automatiques sans explication | Motif de refus et réexamen humain sous 5 jours |
| Données hors du Bénin sans encadrement, accès faibles | Clauses types APDP, double authentification, chiffrement |

## Ma contribution : registre, cartographie et AIPD

En tant qu'**analyste données et risques**, j'ai rédigé :

### 1. Le registre des traitements
Il contient **9 traitements** (KYC, scoring, gestion du crédit, recouvrement, BIC, réclamations, LBC/FT, prospection, journalisation). Chaque fiche suit les **12 rubriques du modèle APDP** : base légale, données, destinataires, durées de conservation, transferts, sécurité. → [Registre Excel](annexes/01_Registre_des_traitements_SedoPay.xlsx)

### 2. La cartographie des flux de données
Elle trace **13 flux** et leur qualification juridique (collecte, communication, interconnexion, sous-traitance, transfert hors du Bénin), ainsi que leur situation après les mesures.

<img src="images/01_cartographie_des_flux.png" alt="Cartographie des flux de données de Sèdo Express" width="100%">

### 3. L'analyse d'impact (AIPD) du scoring
Le scoring est le traitement le plus à risque : il évalue des personnes de façon automatisée et décide de leur accès au crédit. Nous avons coté **six risques** en gravité et en vraisemblance, avant puis après le plan de mesures. **Quatre risques étaient inacceptables, aucun ne l'est plus après les mesures.** → [AIPD complète](annexes/03_AIPD_Scoring_SedoPay.pdf)

<img src="images/02_carte_des_risques_AIPD.png" alt="Carte des risques de l'AIPD avant et après mesures" width="100%">

## Le plan de mise en conformité

**22 mesures** classées en trois priorités, de décembre 2026 à juin 2027. Les 8 mesures bloquantes (P1) sont réalisées avant le dépôt de la demande d'autorisation, prévu en janvier 2027. → [Plan de mesures Excel](annexes/04_Plan_de_mesures_SedoPay.xlsx), avec un tableau de bord qui se met à jour seul

<img src="images/03_feuille_de_route.png" alt="Feuille de route du plan de mesures" width="85%">

### Information des personnes et consentement
La nouvelle politique de confidentialité suit les dix rubriques du modèle APDP. Le bandeau de consentement respecte cinq règles : refuser est aussi simple qu'accepter, rien n'est pré-coché, un choix par finalité, retrait possible à tout moment, preuve horodatée. Une version **USSD** est prévue pour les clients sans smartphone. → [Maquette interactive](annexes/06_bandeau_consentement/maquette_bandeau.html)

<img src="images/05_bandeau_consentement.png" alt="Maquette du bandeau de consentement" width="100%">

### Gestion des violations de données
Au Bénin, toute violation se notifie à l'APDP et aux personnes concernées **sans délai et sans seuil de gravité** (art. 427), ce qui est plus strict que le RGPD. Notre procédure fixe des délais internes pour tenir cette obligation, et un exercice de crise a été simulé (fuite de 2 350 dossiers chez le recouvreur).

<img src="images/04_circuit_violations.png" alt="Circuit de gestion d'une violation" width="100%">

## Présentation de soutenance

<img src="images/06_apercu_presentation.png" alt="Aperçu de la présentation de soutenance" width="100%">

## Démarche en trois livrables

| Livrable | Contenu | Fichier |
|---|---|---|
| **L1 · Note de cadrage** | Organisation étudiée, périmètre du service, répartition des rôles, planning | [PDF](livrables/L1_Note_de_cadrage.pdf) |
| **L2 · Revue intermédiaire** | Registre de travail de 7 traitements, cartographie de 11 flux, 9 premiers constats, 6 questions à l'intervenant | [PDF](livrables/L2_Revue_intermediaire.pdf) |
| **L3 · Dossier de conformité** | Dossier de 16 pages, 9 traitements, AIPD, 22 mesures, politique, bandeau, procédure | [PDF](livrables/L3_Dossier_de_conformite.pdf) |

Chaque livrable a été relu par un autre membre que son rédacteur. Les retours de la revue intermédiaire ont été intégrés au dossier final.

## Contenu du dépôt

```
sedopay-audit-conformite-apdp/
├── livrables/       # L1, L2 et L3 (dossier de conformité final)
├── annexes/
│   ├── 01_Registre_des_traitements_SedoPay.xlsx
│   ├── 02_Formalites_APDP_SedoPay.pdf
│   ├── 03_AIPD_Scoring_SedoPay.pdf
│   ├── 04_Plan_de_mesures_SedoPay.xlsx
│   ├── 05_Politique_de_confidentialite_SedoPay.pdf
│   ├── 06_bandeau_consentement/      # maquette HTML et écrans
│   └── 07_Procedure_gestion_violations_SedoPay.pdf
├── presentation/    # présentation de soutenance (HTML)
└── images/
```

> Le formulaire officiel de l'APDP rempli par le groupe n'est pas publié ici, car il contient des coordonnées personnelles.

## Compétences mobilisées

`Protection des données personnelles` · `Code du numérique béninois (Livre V)` · `APDP` · `Registre des traitements` · `Cartographie des flux` · `AIPD / analyse de risques` · `Conformité réglementaire` · `Gestion de projet en équipe`

---

**Contact :** Imdad ALARA · [LinkedIn](https://www.linkedin.com/in/imdad-alara-530a97380) · imdadalara@gmail.com
