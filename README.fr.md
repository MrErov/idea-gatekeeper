# Idea Gatekeeper

**Décidez si une idée mérite d'être construite — avant de dépenser des tokens ou du code.**

<p>
  <a href="./README.md"><img src="https://img.shields.io/badge/README-English-287e84?style=for-the-badge" alt="English" height="28"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/README-Espa%C3%B1ol-287e84?style=for-the-badge" alt="Español" height="28"></a>
  <a href="./README.pt.md"><img src="https://img.shields.io/badge/README-Portugu%C3%AAs-287e84?style=for-the-badge" alt="Português" height="28"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/README-Fran%C3%A7ais-287e84?style=for-the-badge" alt="Français" height="28"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/README-%E6%97%A5%E6%9C%AC%E8%AA%9E-287e84?style=for-the-badge" alt="日本語" height="28"></a>
  <a href="./README.zh.md"><img src="https://img.shields.io/badge/README-%E4%B8%AD%E6%96%87-287e84?style=for-the-badge" alt="中文" height="28"></a>
</p>

<p>
  <a href="https://github.com/MrErov/idea-gatekeeper/releases"><img src="https://img.shields.io/github/v/release/MrErov/idea-gatekeeper?style=for-the-badge" alt="Dernière version" height="28"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-397b53?style=for-the-badge" alt="Licence : MIT" height="28"></a>
</p>

<p>
  <img src="readme/assets/hero.svg" width="100%" alt="Idea Gatekeeper : pré-évaluation d'idées en Markdown pur. CRITIC, ARCHITECT et SCORECARD produisent un verdict YAML ; sortie réelle de l'exemple : PIVOT. Alpha 0.1.0, MIT.">
</p>

Idea Gatekeeper est une skill de pré-évaluation agnostique vis-à-vis du harness, écrite en Markdown pur. Elle évalue une idée de produit, un projet de hackathon, un nouveau dépôt ou une proposition de fonctionnalité avec un critique adversarial, une coupe MVP accompagnée de non-objectifs explicites et un verdict YAML structuré.

**Statut : alpha `0.1.0`.** Une petite skill personnelle, pas un service hébergé ni une barrière automatique. Le contrat de sortie est documenté dans [`AGENTS.md`](AGENTS.md) ; rien ne l'applique aujourd'hui.

**Vous apportez :** une idée et ce que vous en savez réellement — des notes, des fichiers ou `unknown`. **Vous obtenez :** un artefact Markdown avec un verdict YAML, les questions et les preuves qui le sous-tendent, un MVP minimal, des non-objectifs explicites et l'étape suivante.

## Pourquoi cela plutôt que demander directement à un LLM ?

- **Trois portes, pas un seul prompt.** [CRITIC](CRITIC.md) nomme l'**hypothèse fatale** — l'hypothèse qui, si elle est fausse, retire à l'idée sa raison d'exister — et s'arrête tôt lorsqu'elle est confirmée. [ARCHITECT](ARCHITECT.md) réduit à un MVP réversible ; [SCORECARD](SCORECARD.md) rédige le verdict.
- **Le score n'est pas la confiance.** `viability_score` évalue le potentiel si les hypothèses se vérifient ; `evidence_level` consigne ce qui a réellement été observé. `evidence_level: assumptions` ne peut jamais produire `APPROVED`.
- **Deux modes et un passe rapide.** `business` pour les produits et services, `repo` pour les fonctionnalités et les dépôts (lit le dépôt cible en lecture seule avant de poser des questions), et un passe rapide en 3 questions pour les hackathons ou les échéances serrées.
- **Sans runtime.** Quatre fichiers Markdown et des exemples facultatifs ; pas de paquet, de base de données, de SDK ni de tableau de bord.
- **Verdict lisible par les agents.** Le frontmatter YAML permet à une étape suivante de consommer le verdict sans analyser la prose — si elle choisit de le faire.

Ce n'est **pas** une étude de marché (aucune navigation web ni calcul TAM/SAM/SOM), **pas** une revue de spécification ou de code, et **pas** une garantie qu'une idée fonctionnera.

## Démarrage rapide

Idea Gatekeeper est du Markdown pur : ni runtime, ni paquet, ni étape de build.

**Chemin le plus rapide (sans installation) :** dans tout agent capable de lire des URL, collez ce prompt et remplacez la dernière ligne :

```text
Lis ces quatre fichiers avant de répondre :
https://raw.githubusercontent.com/MrErov/idea-gatekeeper/main/SKILL.md
https://raw.githubusercontent.com/MrErov/idea-gatekeeper/main/CRITIC.md
https://raw.githubusercontent.com/MrErov/idea-gatekeeper/main/ARCHITECT.md
https://raw.githubusercontent.com/MrErov/idea-gatekeeper/main/SCORECARD.md

Applique ensuite Idea Gatekeeper à cette idée : <votre idée>
```

Si votre agent ne peut pas lire d'URL, clonez le dépôt ou collez les quatre fichiers dans le contexte. Des prompts prêts à l'emploi pour chaque mode se trouvent dans [`templates/prompts.md`](templates/prompts.md).

Pour l'installer comme skill OpenCode, clonez le dépôt (ou téléchargez-le), puis, depuis le dossier qui le contient :

```bash
git clone https://github.com/MrErov/idea-gatekeeper.git
mkdir -p ~/.config/opencode/skills
cp -r idea-gatekeeper ~/.config/opencode/skills/idea-gatekeeper
```

Ces commandes supposent un shell POSIX (macOS, Linux ou WSL) ; sous Windows, copiez le dossier vers `%USERPROFILE%\.config\opencode\skills\idea-gatekeeper`.

Pour tout autre harness ou modèle de chat, ajoutez [`SKILL.md`](SKILL.md), [`CRITIC.md`](CRITIC.md), [`ARCHITECT.md`](ARCHITECT.md) et [`SCORECARD.md`](SCORECARD.md) au contexte et demandez-lui d'évaluer votre idée. [`templates/idea.template.md`](templates/idea.template.md) est un modèle d'entrée facultatif.

Envoyez ensuite l'idée :

```text
Utilise Idea Gatekeeper sur cette idée de produit :
<décris l'idée, l'utilisateur, l'alternative actuelle, les preuves et les contraintes>
```

Pour une fonctionnalité de dépôt, utilisez le mode `repo` : `Évalue cette proposition de fonctionnalité pour ce dépôt avec Idea Gatekeeper (mode repo) : ...`. Pour un hackathon ou une échéance serrée, utilisez le passe rapide ci-dessous : 3 questions, un MVP de démonstration unique et des non-objectifs. Le mode est déduit de la demande ; s'il est ambigu, la skill pose une seule question.

La skill renvoie l'artefact dans le chat et propose de l'enregistrer. Pour l'écrire directement, ajoutez : *« Écris l'artefact dans `specs/idea-eval.md`. »*

## Passe rapide pour hackathons

Utilisez le passe rapide quand l'équipe dispose de minutes, pas de jours, pour choisir quoi construire. Il pose jusqu'à 3 questions critiques, réduit à un MVP de démonstration unique et exige une liste **Ce qui ne sera PAS construit**.

1. **Commencez par l'échéance.** Envoyez : `Passe rapide : nous avons 10 minutes dans un hackathon. Devons-nous construire <idée> ?` La skill indique le temps imparti et l'hypothèse fatale, puis pose une question à la fois (3 maximum) et s'arrête tôt si l'hypothèse fatale est confirmée.
2. **Répondez avec ce que vous savez.** Nommez les personnes concrètes concernées et ce qu'elles utilisent aujourd'hui. Les réponses vagues comptent comme des hypothèses, pas des preuves ; si c'est tout ce que vous avez, le verdict est plafonné à `PIVOT` ou `REJECTED`.
3. **Lisez le verdict.** `REJECTED` signifie changer d'idée maintenant ; `PIVOT` signifie lancer la plus petite expérience ou réduire la démo d'abord ; `APPROVED` exige un MVP concret et des preuves `partial` ou `validated`.
4. **Si vous poursuivez, ne construisez que le MVP.** Respectez le MVP de démonstration unique, les critères de sortie et la liste **Ce qui ne sera PAS construit**. Demandez à enregistrer l'artefact dans `specs/idea-eval.md` si l'équipe veut une trace.

Exemple complet : [`examples/003-hackathon/`](examples/003-hackathon/idea.md) exécute le passe rapide sur un menu QR offline-first pour food trucks (fictif) et s'arrête après la question 2 avec `PIVOT`.

Il s'agit d'une recommandation de cadrage et de go / pivot / no-go, pas d'une étude de marché ni d'une garantie que la démo fonctionnera ou gagnera.

## Voir en action

| Exemple | Mode | Verdict | Preuves | Ce que cela montre |
| --- | --- | --- | --- | --- |
| [`001-business`](examples/001-business/idea.md) | `business` | `PIVOT` | `assumptions` | Des preuves fondées uniquement sur des hypothèses plafonnent le verdict à `PIVOT` |
| [`002-repo`](examples/002-repo/idea.md) | `repo` | `APPROVED` | `partial` | Inspection du dépôt en lecture seule et réutilisation du code existant |
| [`003-hackathon`](examples/003-hackathon/idea.md) | `business`, passe rapide | `PIVOT` | `assumptions` | Arrêt anticipé à la question 2 lorsque l'hypothèse fatale est confirmée |

[`examples/001-business/`](examples/001-business/idea.md) est un exercice complet pour une idée de produit fictive, LatePay (les noms et chiffres sont illustratifs). Son évaluation commence ainsi :

```yaml
---
phase: -1-idea-eval
mode: business
status: PIVOT
viability_score: 6
overengineering_risk: MEDIUM
mvp_ready: true
evidence_level: assumptions
---
```

Les preuves ne sont que des hypothèses, donc les règles de verdict plafonnent le résultat à `PIVOT` ; l'étape suivante est la plus petite expérience avant d'écrire du code. La sortie complète se trouve dans [`examples/001-business/idea-eval.md`](examples/001-business/idea-eval.md). [`examples/002-repo/`](examples/002-repo/idea.md) montre le mode `repo` : une fonctionnalité ancrée dans des fichiers et une issue, évaluée `APPROVED` avec `evidence_level: partial`.

## Comment ça marche

<p>
  <img src="readme/assets/workflow.svg" width="100%" alt="Flux de travail : CRITIC (hypothèse fatale), ARCHITECT (MVP et non-objectifs), SCORECARD (verdict YAML) et l'artefact specs/idea-eval.md. Si CRITIC confirme l'hypothèse fatale, il s'arrête tôt avec REJECTED ou PIVOT.">
</p>

Le chemin principal est **CRITIC → ARCHITECT → SCORECARD → artefact**. CRITIC énonce l'hypothèse fatale et pose une question à la fois, 5 au maximum (3 en passe rapide) ; si l'hypothèse fatale est confirmée en question 1 ou 2, il s'arrête tôt et propose `REJECTED` ou `PIVOT`. Un arrêt anticipé produit tout de même l'artefact complet, les questions sans réponse étant consignées comme risques ouverts. ARCHITECT définit ensuite le MVP minimal, la plus petite expérience, la stack avec le moins de nouveaux composants et la liste obligatoire **Ce qui ne sera PAS construit**. SCORECARD écrit l'artefact avec un frontmatter YAML ; le verdict vient uniquement du frontmatter et la prose l'explique.

## Verdicts et preuves

| `status` | Signification | Étape suivante typique |
| --- | --- | --- |
| `APPROVED` | Problème crédible, MVP concret, pas d'alternative plus simple ; exige `mvp_ready: true` et des preuves `partial` ou `validated` | Poursuivre vers le contexte et la spec si le responsable humain le décide |
| `PIVOT` | Le problème est peut-être réel, mais l'approche, le périmètre ou les preuves sont insuffisants ; verdict maximal quand les preuves ne sont que des hypothèses | Lancer la plus petite expérience, puis réévaluer |
| `REJECTED` | Hypothèse fatale confirmée, aucun problème convaincant, ou une alternative plus simple couvre déjà le besoin | Ne pas construire ; rouvrir uniquement avec de nouvelles preuves |

`viability_score` (1–10) mesure le potentiel si les hypothèses se vérifient, pas la confiance ; `evidence_level` consigne les preuves du monde réel derrière l'évaluation. Les règles complètes sont dans [`SCORECARD.md`](SCORECARD.md).

- `assumptions` : uniquement le texte de l'idée ou une croyance ; aucune preuve externe.
- `partial` : un signal réel (expérience personnelle, fichiers ou issues du dépôt, quelques utilisateurs, dépense observée), avec des lacunes importantes.
- `validated` : des preuves du monde réel hors opinion (entretiens, usage mesuré, métriques du dépôt, paiement ou engagement).

## Contrat de l'artefact

Chaque artefact commence exactement par ces clés YAML : `phase` (`-1-idea-eval`), `mode` (`business` | `repo`), `status` (`APPROVED` | `PIVOT` | `REJECTED`), `viability_score` (entier 1–10), `overengineering_risk` (`LOW` | `MEDIUM` | `HIGH`), `mvp_ready` (`true` | `false`) et `evidence_level` (`assumptions` | `partial` | `validated`). Le chemin recommandé est `specs/idea-eval.md`.

Règles de cohérence : `evidence_level: assumptions` ne peut donner que `PIVOT` ou `REJECTED` ; `APPROVED` exige `mvp_ready: true` et des preuves `partial` ou `validated` ; un `viability_score` élevé ne compense jamais des preuves faibles.

[`AGENTS.md`](AGENTS.md) définit un contrat uniquement documentaire pour les agents en aval : lire uniquement le frontmatter pour le verdict, traiter un fichier absent comme « pas d'évaluation », traiter un frontmatter mal formé comme non approuvé et ne jamais modifier le verdict. Rien dans ce dépôt n'applique ce contrat.

## Limites

- **Pas une étude de marché.** Elle ne navigue pas sur le web, n'estime pas la taille du marché et ne vérifie pas les concurrents par défaut.
- **Les preuves sont auto-déclarées.** `evidence_level` consigne ce que la skill ou l'utilisateur a pu montrer ; ce n'est pas une preuve cryptographique.
- **Le verdict est une recommandation.** Le responsable humain (appelé Navigator dans les fichiers de la skill) prend la décision et peut la renverser avec de nouvelles preuves.
- **Aucune barrière automatique.** Les agents en aval doivent choisir de le consommer ; rien n'impose ici `APPROVED`, `PIVOT` ou `REJECTED`.
- **Les exemples sont illustratifs.** Les noms, dépôts, issues et chiffres des exemples sont fictifs.
- **Alpha.** La version `0.1.0` est la première release ; attendez-vous à de petits ajustements.

## Travaux existants

| Projet | Focus | En quoi Idea Gatekeeper diffère |
| --- | --- | --- |
| [`idea-validator-claude-skill`](https://github.com/ananyam11/idea-validator-claude-skill) | Skill Claude qui génère un artefact d'analyse d'idée en 7 onglets | Ajoute le mode `repo` et un court artefact Markdown avec verdict YAML au lieu d'un artefact multi-onglets |
| [`jtbd-idea-validator-agent`](https://github.com/jmanhype/jtbd-idea-validator-agent) / [`AI-Startup-Idea-Validator`](https://github.com/Nikki03-tech/Ai-startup-idea-validator) | Agents de validation avec runtime Python (par exemple pipeline Jobs-to-be-Done ou recherche multi-agents et recommandations MVP) | Markdown pur ; sans runtime, dépendances ni infrastructure |
| [`idea-scout`](https://github.com/Mathews-Tom/idea-scout) | Pipeline de validation avec recherche de marché parallèle, analyse concurrentielle et rapport GO/CAUTION/NO-GO noté | Une skill légère, 3–5 questions ciblées, sans recherche automatisée |
| Outillage de développement guidé par les spécifications, p. ex. [`mcp-server-spec-driven-development`](https://github.com/formulahendry/mcp-server-spec-driven-development) et [Keel Nav](https://github.com/MrErov/keel-nav) | Structurent le flux spec et implémentation avant de coder | S'exécute avant la Phase 0 ou toute spec : décide si l'idée mérite une spec ; complémentaire, pas un remplacement |

Si vous avez besoin d'une taille de marché ou d'une recherche multi-agents, utilisez un outil de recherche. Idea Gatekeeper sert à la décision rapide go / pivot / no-go.

## Relation avec Keel Nav et Poseidon Agent

Idea Gatekeeper est un compagnon facultatif de pré-évaluation, pas une phase du flux en 5 phases de [Keel Nav](https://github.com/MrErov/keel-nav), et ne modifie ni Keel Nav ni [Poseidon Agent](https://github.com/MrErov/poseidon-agent).

- L'audit Goldfish de Keel Nav (Phase 1) relit une **spécification** par rapport au dépôt ; Idea Gatekeeper évalue une **idée** avant qu'une spec n'existe.
- Poseidon Agent ne lit pas `specs/idea-eval.md` aujourd'hui. Le contrat de [`AGENTS.md`](AGENTS.md) est disponible pour tout agent ou flux qui choisira de le consommer plus tard.

## Statut et contribution

Alpha `0.1.0`. Les changements sont listés dans [`CHANGELOG.md`](CHANGELOG.md) ; les règles de contribution sont dans [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Licence

MIT. Voir [`LICENSE`](LICENSE).
