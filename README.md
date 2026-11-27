# KROMATIME

**Entraînement chronométré à la théorie des couleurs.**

Un jeu de réflexes chromatiques dans un seul fichier HTML : sept modes, six chapitres de théorie, un classement local et des tickets de score partageables. Sans build, sans serveur, sans compte.

[![Démo](https://img.shields.io/badge/d%C3%A9mo-GitHub%20Pages-1d5c3a?style=flat-square)](https://xian005.github.io/KROMATIME/)
[![Licence](https://img.shields.io/badge/licence-GPL--3.0-1d5c3a?style=flat-square)](LICENSE)
[![Sans dépendance](https://img.shields.io/badge/build-aucun-1d5c3a?style=flat-square)](#technique)
[![Langues](https://img.shields.io/badge/langues-FR%20%C2%B7%20EN%20%C2%B7%20HT-1d5c3a?style=flat-square)](#langues)

**[▶ Jouer en ligne](https://xian005.github.io/KROMATIME/)**

---

## Sommaire

- [Principe](#principe)
- [Modes de jeu](#modes-de-jeu)
- [Théorie des couleurs](#théorie-des-couleurs)
- [Progression et classement](#progression-et-classement)
- [Ticket de score vérifiable](#ticket-de-score-vérifiable)
- [Accessibilité](#accessibilité)
- [Langues](#langues)
- [Lancer le projet](#lancer-le-projet)
- [Technique](#technique)
- [Structure](#structure)
- [Licence](#licence)

---

## Principe

KROMATIME transforme la théorie des couleurs en exercice chronométré. À chaque manche, une question visuelle s'affiche — trouver une complémentaire, reconnaître une harmonie, estimer un code HEX — et il faut répondre avant la fin du temps.

Le jeu est pensé pour les designers, les étudiants et toute personne qui veut entraîner son œil autrement qu'en lisant un nuancier.

## Modes de jeu

| Mode | Objectif | Manches | Temps / question |
|---|---|---|---|
| **Complémentaires** | Trouver la couleur opposée sur la roue | 10 | 15 s |
| **Triadiques** | Trouver la troisième couleur du trio équilatéral | 10 | 16 s |
| **Reconnaître le schéma** | Identifier le type d'harmonie affiché | 10 | 16 s |
| **Œil à HEX** | Estimer le code hexadécimal d'une couleur | 10 | 22 s |
| **Familles & usage** | Associer une couleur à son usage en branding | 10 | 16 s |
| **Expert** | Questions mixtes, cadence rapide | 14 | 12 s |
| **Sans fin** | Difficulté croissante, 3 vies, aucune limite | ∞ | 14 s |

Chaque bonne réponse rapporte des points et augmente la série. Une erreur casse la série ; en mode sans fin, elle coûte une vie.

## Théorie des couleurs

Un module pédagogique complet est intégré au jeu, avec six chapitres :

1. **Les bases** — roue chromatique, HEX, RGB, HSL.
2. **Les six harmonies** — complémentaire, analogue, triadique, tétradique, monochrome, complémentaire divisée.
3. **Perception** — comment l'œil et le cerveau construisent la couleur.
4. **Accessibilité** — contraste WCAG, daltonisme, concevoir pour tous.
5. **Psychologie et usages** — ce que chaque teinte évoque, et dans quel contexte.
6. **Identité de marque** — appliquer la théorie à une direction artistique.

Le chapitre accessibilité inclut un **vérificateur de contraste** interactif, et le chapitre bases une **roue chromatique** manipulable.

## Progression et classement

- **XP** cumulée sur toutes les parties.
- **6 succès** à débloquer, de 50 à 5 000 points.
- **Meilleur score** conservé pour chaque joueur et chaque mode.
- **Classement local** stocké dans le navigateur — aucune donnée envoyée à un serveur.
- Pseudo modifiable, progression conservée d'une session à l'autre via `localStorage`.

## Ticket de score vérifiable

À la fin d'une partie, le jeu génère un **ticket PNG** contenant le joueur, le mode, le score, la précision, la série et une référence temporelle.

- Les données sont **embarquées dans l'image**.
- Un code d'authenticité est calculé par hachage, puis recalculé localement lors de la vérification.
- L'écran **« Vérifier un ticket »** permet de déposer un PNG et de contrôler qu'il n'a pas été retouché.

> **Limite assumée :** le mécanisme tourne entièrement dans le navigateur, sans serveur ni clé secrète. Il protège contre une modification accidentelle ou une retouche rapide, pas contre quelqu'un qui lirait le code source. C'est un sceau d'intégrité, pas une preuve cryptographique.

## Accessibilité

- **Simulation du daltonisme** : protanopie, deutéranopie, tritanopie.
- **Vérificateur de contraste** WCAG intégré à la théorie.
- Navigation clavier et états de focus visibles.
- Respect de `prefers-reduced-motion`.
- Son et retour haptique désactivables.

## Langues

Interface disponible en **français**, **anglais** et **créole haïtien**. La langue se change à tout moment depuis le menu.

## Lancer le projet

Aucune installation, aucun build :

```bash
git clone https://github.com/XIAN005/KROMATIME.git
cd KROMATIME
# ouvrir index.html dans un navigateur
```

Ou directement : **[xian005.github.io/KROMATIME](https://xian005.github.io/KROMATIME/)**.

## Technique

| | |
|---|---|
| **Front** | HTML, CSS et JavaScript vanilla |
| **Rendu** | Canvas 2D pour les tickets PNG |
| **Persistance** | `localStorage` (progression, classement, réglages) |
| **Dépendances** | Aucune bibliothèque ; polices Google Fonts |
| **Build** | Aucun |
| **Backend** | Aucun |

Le jeu tient dans un seul fichier `index.html` d'environ 3 500 lignes. Les questions sont générées à la volée à partir de modèles colorimétriques (HSL, roue chromatique, harmonies), ce qui évite d'embarquer une base de données de questions.

## Structure

```
KROMATIME/
├── index.html   # jeu complet : UI, styles, logique, théorie, i18n
├── LICENSE      # GPL-3.0
└── README.md
```

## Licence

Distribué sous **GNU General Public License v3.0**. Voir [LICENSE](LICENSE).

Le code source et le contenu pédagogique incluent une réserve explicite contre l'utilisation pour l'entraînement de modèles d'IA ou la fouille de textes et de données, conformément à l'article 4 de la directive (UE) 2019/790.

---

Conçu et développé par [Xian (NCT)](https://github.com/XIAN005).
