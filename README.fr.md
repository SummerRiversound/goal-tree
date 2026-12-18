# goal-tree

[English](README.md) | [한국어](README.ko.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [Português](README.pt-BR.md) | [Deutsch](README.de.md) | **Français**

**Face à un gros chantier, votre agent de code fonce sur la première tâche qu'il voit.** Demandez-lui de « lancer l'appli » ou de « sortir le wiki de Notion » et il écrit du code avant que quiconque ait décidé à quoi ressemble « terminé », quelles pièces sont vraiment nécessaires ou par quoi commencer. Ce skill le fait s'arrêter et construire le plan *avec vous* : un objectif principal, les objectifs en dessous, et une liste ordonnée de jalons que vous pouvez vérifier.

---

## À quoi ça ressemble

Vous dites : *« Je veux créer une appli de suivi d'habitudes et la publier sur le Play Store. »*

L'agent ne se met pas à coder. Il lit le dépôt, voit que l'objectif est clair et propose un brouillon :

```
Objectif principal : appli d'habitudes publiée sur le Play Store — signal de fin : tout le monde peut l'obtenir depuis un lien du store

- pour cela : 1. Un utilisateur peut suivre une habitude de bout en bout
    - pour cela : 1.1 Créer une habitude et la cocher      (hypothèse : stockage local uniquement)
    - pour cela : 1.2 Voir la série des 7 derniers jours
- pour cela : 2. Le build passe la revue du Play Store
    - pour cela : 2.1 Page de politique de confidentialité à une URL publique
    - pour cela : 2.2 Build de release signé envoyé en test interne

Jalons, dans l'ordre :
- [ ] M1. Créer et cocher une habitude — terminé quand : le parcours tourne sur un émulateur
- [ ] M2. ...
```

Puis il ne pose de questions que sur ce qu'il a supposé : *« Le stockage local suffit-il pour la première version, ou faut-il une synchronisation ? »* Vous répondez, l'arbre change, et rien n'est construit tant que vous n'avez pas donné le feu vert.

Quand l'objectif est flou (*« il faudrait faire quelque chose pour l'onboarding »*), il pose d'abord des questions au lieu de rédiger un brouillon. Quand deux ou trois directions sont raisonnables, il les propose comme choix, avec une recommandation.

## Comment il décide de ce qui entre dans l'arbre

L'agent vérifie chaque objectif dans deux sens et vous dit quelle vérification il utilise :

1. **De haut en bas, « pour cela » :** pour atteindre l'objectif parent, a-t-on *forcément* besoin de ceci ? Sinon, il passe dans « plus tard ». Ce test vient de la carte des objectifs intermédiaires (Intermediate Objectives map) de la théorie des contraintes de Goldratt, telle que décrite par H. William Dettmer.
2. **De bas en haut, « donc » :** si tous les enfants sont terminés, le parent l'est-il vraiment ? Un trou signifie qu'il manque un objectif.
3. **Qui :** quand un objectif dépend de personnes qui doivent changer leur façon de faire (utilisateurs, une équipe, un approbateur), il pose des questions sur elles avant de citer des fonctionnalités. Cela vient de l'Impact Mapping de Gojko Adzic.

Il garde chaque objectif à 3–5 enfants et au plus trois niveaux. Chaque objectif du niveau le plus bas devient un jalon avec une vérification que vous pouvez lancer (une commande, un test, une capture d'écran, une URL en ligne), jamais un simple « implémenté ». Les jalons commencent non cochés et ne sont cochés qu'avec une preuve. L'article d'Anthropic sur les agents de longue durée a constaté que ce même schéma empêche les agents de crier victoire trop tôt.

Le résultat est enregistré dans `goal-tree.md` à côté de vos autres documents de planification, pour que la session suivante reprenne au premier jalon ouvert.

## Quand il se déclenche

L'agent y recourt de lui-même quand une demande nomme un **résultat** qui prendra plusieurs sessions ou au moins trois livrables ordonnés, par exemple lancer, migrer, remplacer un système ou créer un nouveau produit. Il se déclenche aussi quand vous demandez des objectifs, des jalons, une feuille de route ou « par où commencer ». Les formulations coréennes (목표, 마일스톤, 로드맵, 어디서부터) le déclenchent aussi.

Il reste en retrait pour une modification d'une ligne, une correction de bug ou un travail qu'une spécification décide déjà.

## Références

- H. William Dettmer, *The Logical Thinking Process* : la carte des objectifs intermédiaires (IO), un arbre d'objectifs bâti sur « pour avoir A, il nous faut B ». Voir aussi [Thinking processes (theory of constraints)](https://en.wikipedia.org/wiki/Thinking_processes_(theory_of_constraints)).
- Gojko Adzic, [*Impact Mapping*](https://www.impactmapping.org/) : des objectifs reliés aux personnes dont le comportement doit changer.
- Anthropic, [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) : une liste de tâches complète qui démarre en échec, traitée un élément à la fois et cochée seulement après une vraie vérification.
- Le skill [`grilling`](https://github.com/mattpocock/skills) de Matt Pocock : des séries de questions numérotées, avec une réponse recommandée sous chacune.

## Contribuer

Issues et PR bienvenues, en particulier des exemples de demandes où l'agent aurait dû utiliser le skill et ne l'a pas fait (ou l'a utilisé alors qu'il n'aurait pas dû).

## Soutien

Si ce skill vous fait gagner du temps, vous pouvez [m'offrir un café](https://ko-fi.com/riversound). Merci !

## Licence

MIT, voir [`LICENSE`](./LICENSE).
