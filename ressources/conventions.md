---
title: Conventions d'édition
---

## Sources

L'édition suit les six volumes manuscrits conservés à la Bibliothèque nationale de France, département des Manuscrits, sous les cotes Français 17774 à 17779. Elle a été établie sur les reproductions numériques diffusées par Gallica. Chaque changement de feuillet ou de page renvoie à la vue correspondante sur Gallica, qui demeure la référence pour toute lecture exigeant une certitude.

Le texte est découpé en unités de lecture : un mois du registre, ou une pièce insérée (lettre, relation, feuillet volant d'une autre main) donnée à part, à la suite du mois auquel elle se rattache. Le tome I contient en outre une liste nominative des religieuses et quatre pièces annexes.

## Deux états du texte

Chaque phrase est donnée dans deux états alignés.

Le **texte original** est conservateur. Il garde la graphie, les accents, les majuscules et la ponctuation du manuscrit. Seules la séparation des mots et l'apostrophe sont rétablies là où le copiste agglutine (« delapart », « quon »). Les abréviations sont conservées et développées en infobulle, les lettres suscrites en exposant. Les erreurs manifestes du copiste sont conservées, la correction figurant en infobulle.

Le **texte modernisé** adopte l'orthographe et la ponctuation actuelles. Le discours direct y est placé entre guillemets. Les noms propres sont normalisés selon l'usage des historiens. Les mots restitués par l'éditeur y figurent entre crochets, le texte biffé mais porteur de sens entre ⟦ ⟧, et les notes marginales de contenu sont introduites par « [Note marginale : …] ».

## Signes et repères

- **fol.** ou **p.** : changement de feuillet (tomes I, III à VI) ou de page (tome II, paginé), avec lien vers Gallica.
- Texte barré : rature du manuscrit ; un passage cancellé d'un trait vertical ou en croix est signalé à part.
- Ajouts interlinéaires et marginaux : signalés comme tels.
- Texte souligné : soulignement du manuscrit, en particulier pour les citations latines et les copies de lettres.
- Crochets dans le texte original : lettres perdues dans le pli de la reliure, restituées par l'éditeur. Les crochets propres au manuscrit (incises, noms laissés en blanc) sont conservés.
- **[?]** : lecture douteuse. L'absence de ce signe ne garantit pas l'exactitude de la lecture.
- Titres courants, foliotation ancienne à l'encre et réclames sont relevés.

## Encodage

Le texte est encodé en XML selon les recommandations de la TEI. Chaque unité contient deux divisions parallèles, `div type="edition"` de sous-type `original` et `modernise`, alignées phrase à phrase par les identifiants des éléments `s` (`@xml:id` et `@corresp`). Les principaux éléments employés sont `pb` (avec `@facs` vers Gallica), `fw`, `lb`, `choice` (`abbr`/`expan`, `orig`/`reg`), `del`, `add`, `supplied`, `unclear`, `gap`, `hi`, `foreign`, `note place="margin"`, `list`/`item` et `p type="piece"` pour les pièces recopiées dans le registre.

## État de l'édition

L'édition est provisoire. La transcription n'a pas encore été relue sur les manuscrits ; elle a été faite sur des images de basse définition. Les corrections seront intégrées au fil de la relecture.
