# Journal de l'abbaye de Port-Royal

Édition numérique du *Journal de l'abbaye de Port-Royal* (BnF, département des Manuscrits, Français 17774-17779), d'avril 1661 à mars 1696 : transcription originale et version modernisée, alignées phrase à phrase, encodées en XML-TEI.

Direction scientifique: Tony Gheeraert. Version 0.1, provisoire : la transcription n'a pas encore été relue sur les manuscrits.
Transcription et édition: Claude (Anthropic), modèle opus 5.5, level 'high'.

Site : https://gheeraert.github.io/journal-port-royal/

## Contenu

- `tei/` : le corpus TEI. Maître général `tei/jpr.xml`, maîtres de tome `tei/tN/jpr-vN.xml`, et 438 unités (un mois du registre ou une pièce insérée).
- `jpr-units.json` : le manifeste des unités (identifiants, libellés, routes, liens Gallica).
- `aldines-jpr.json` : le projet de publication.
- `ressources/` : les pages éditoriales.
- `images/` : le visuel d'accueil.

## Publication

Le site est généré avec [Aldines](https://github.com/gheeraert/aldines) et publié sur GitHub Pages à chaque modification de la branche `main` (`.github/workflows/pages.yml`).

Pour le générer localement :

```
pip install "git+https://github.com/gheeraert/aldines"
python -m aldines check aldines-jpr.json
python -m aldines build aldines-jpr.json
python -m aldines serve aldines-jpr.json
```

Pandoc doit être installé.

## Licence

Transcriptions, encodage TEI, manifeste et textes éditoriaux : [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.fr).

Fichiers techniques (workflow de publication) : licence MIT, voir `LICENSE`.

Le visuel d'accueil (BnF, Français 17775, f. 1) provient de Gallica : source gallica.bnf.fr / BnF, réutilisation selon les conditions de la BnF. Les fac-similés des six volumes sont consultables sur Gallica.
