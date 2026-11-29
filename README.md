# ⚓ Désarrimage a changé de cap

**Le projet est développé sur Framagit. Ce dépôt est un relais d’annonce, pas une seconde source de code.**

## 🧭 Source de vérité

**https://framagit.org/SuperT0f/desarrimage**

```bash
git clone git@framagit.org:SuperT0f/desarrimage.git
```

```mermaid
flowchart LR
  C["Contributeurs"] -->|"clones et merge requests"| F["Framagit<br/>source de vérité"]
  F -->|"code, CI et tags"| R["Releases Framagit"]
  F -.->|"README d’annonce"| H["GitHub<br/>relais"]
  F -.->|"README d’annonce"| L["GitLab.com<br/>relais"]
  F -.->|"README d’annonce"| B["Codeberg<br/>relais"]
  H -.-> A["Anciens tags conservés"]
  L -.-> A
  B -.-> A
```

## 📣 Dernière release — 0.12.0

**Trouvez le bon port d’escale.** Les destinations arrivent en premier, la recherche est visible dès le premier écran mobile et le comparateur devient des cartes lisibles sans défilement horizontal. Le catalogue se filtre désormais par plateforme, licence et mode d’hébergement, avec des URLs à partager.

Cette release documente aussi le pilote réel **Microsoft Teams → Framatalk** et le partage public avec **Twake Drive**, en distinguant toujours documentation, test et validation indépendante.

- 🏷️ [Release 0.12.0 sur Framagit](https://framagit.org/SuperT0f/desarrimage/-/releases/v0.12.0)
- 📣 [Annonce](https://framagit.org/SuperT0f/desarrimage/-/blob/main/docs/releases/0.12.0-marketing.md)
- ⚙️ [Note technique](https://framagit.org/SuperT0f/desarrimage/-/blob/main/docs/releases/0.12.0-tech.md)
- 🧭 [Explorer le catalogue et ses filtres](https://desarrimage.prigent.tech/catalogue)

## 🗃️ Résumé des releases

| Version | Cap de la release | Liens |
| --- | --- | --- |
| **0.12.0** | Filtres plateformes/licences/hébergement, parcours UI/UX, Teams → Framatalk et Twake | [Release](https://framagit.org/SuperT0f/desarrimage/-/releases/v0.12.0) · [Note](https://framagit.org/SuperT0f/desarrimage/-/blob/main/docs/releases/0.12.0-marketing.md) |
| **0.11.0** | Huit alternatives à WeTransfer, couverture du catalogue et contributions guidées | [Release](https://framagit.org/SuperT0f/desarrimage/-/releases/v0.11.0) · [Note](https://framagit.org/SuperT0f/desarrimage/-/blob/main/docs/releases/0.11.0-marketing.md) |
| **0.10.0** | Fraîcheur des données, preuves clarifiées, contributions guidées et 29 tests | [Release](https://framagit.org/SuperT0f/desarrimage/-/releases/v0.10.0) · [Note](https://framagit.org/SuperT0f/desarrimage/-/blob/main/docs/releases/0.10.0-marketing.md) |
| **0.9.0** | Vite 8, premiers tests Vitest, Oxlint et couverture CI | [Release](https://framagit.org/SuperT0f/desarrimage/-/releases/v0.9.0) · [Note](https://framagit.org/SuperT0f/desarrimage/-/blob/main/docs/releases/0.9.0-marketing.md) |

[Consulter toutes les releases Framagit](https://framagit.org/SuperT0f/desarrimage/-/releases) · [Changelog complet](https://framagit.org/SuperT0f/desarrimage/-/blob/main/CHANGELOG.md)

## Ce dépôt est un relais

La branche `main` ne contient plus les sources : uniquement ce README. **Les nouvelles contributions, releases et merge requests se passent sur Framagit.**

Les anciens tags et l’historique Git sont conservés à titre d’archive. Ils permettent de consulter ou restaurer le code antérieur, mais ne représentent plus la version active du projet.

Merci de ne pas ouvrir de contribution ici : [**rejoindre Désarrimage sur Framagit**](https://framagit.org/SuperT0f/desarrimage).
