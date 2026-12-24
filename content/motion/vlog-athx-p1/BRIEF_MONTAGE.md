# BRIEF DE MONTAGE — Vlog « Avant la simulation ATHX » (partie 1)

Tout est dans le dossier `MONTAGE_VLOG_ATHX_P1`. Lis ce brief en entier avant de commencer.

## 1. LA VIDÉO EN BREF
- Val, coach de force athlétique, raconte où il en est avant de refaire l'ATHX en entier
  le 4 janvier : un électrochoc au squat sur le bloc précédent, puis tout qui remonte.
- Réel vertical **1080 × 1920**, **30 i/s**, **≈ 65 s** (la durée de la voix off).
- **Format overdub** : la voix off est FIXE (vidéo dans `01_VOIX_OFF`, on garde seulement
  le son). Par-dessus, une image par seconde environ : **≈ 65 plans de 1 s** (½ à 2 s).
- Ton : vlog d'athlète honnête, rythme vif, pas d'effets gadgets.

## 2. LES DOSSIERS
```
MONTAGE_VLOG_ATHX_P1/
├── 00_A_LIRE/          ← ce brief + TEXTE_VOIX.md (texte de la voix, temps par temps)
├── 01_VOIX_OFF/        ← la voix de Val (vidéo, on n'utilise que l'audio)
├── 02_INCRUSTATIONS/   ← 6 PNG transparents 1080×1920, à poser tels quels
├── 03_PLANS/           ← 16 sous-dossiers, un par plan, dans l'ordre du montage
├── 04_MUSIQUE/         ← optionnel
└── 05_EXPORT/          ← vidéo finale
```
Chaque sous-dossier de `03_PLANS` contient un `A_DEPOSER_ICI.txt` qui dit quel plan y mettre
et sur quelle phrase l'utiliser. **Dossier vide = on n'invente rien** : on prolonge le plan
précédent ou on le remplace par un autre plan de la même séquence.

## 3. LA TIMELINE (repère : caler sur la voix réelle)
| Temps | Voix (début de phrase) | Plans | Incrustation |
|---|---|---|---|
| 0 – 2,5 s | (début de la voix) | 00_HOOK_SINGLE_SQUAT | 00_HOOK (titre de la série : PRÉPA ATHX · LE POWERLIFTER QUI VOULAIT COURIR) |
| 1. Problème | « Le 4 janvier, je refais l'ATHX… » | 01 salle → 02 montre/calendrier | — |
| 2. Backstory | « Depuis le début de la prépa, je suis descendu à 85 kilos… » | 03 balance (sur « 85 kilos ») → 04 run | I1_85KG |
| 3. Tentative | « Sur le dernier bloc, le deadlift montait bien… » | 05 deadlift → 06 chargement barre | I2_DEADLIFT_240 (optionnelle, voir §4) |
| 4. Échec | « J'ai fini sur un single… » | 07 single squat → 08 jeté raté | — |
| 5. Déclic | « Là, j'ai compris que j'avais perdu trop de poids… » | 09 programme → 10 coach | I3_PROGRAMME |
| 6. Percée | « Mon buste tient enfin au squat… » | 11 pin squat → 12 réception jeté → 13 SkiErg | — |
| 7. Suite | « Le 4 janvier, je skie fort dès le départ… » | 14 compteur SkiErg (sur « 3 000 mètres ») → 15 Val face caméra | I4_3000M puis I5_FIN_4_JANVIER (2 dernières secondes) |

Règle d'or : **ce qu'on voit correspond à ce que Val dit à cet instant.**

## 4. INCRUSTATIONS
- Posées en plein cadre, sans redimensionner. Cartouche en haut (y ≈ 260-560).
- Apparition sur le mot déclencheur, petit « pop » (90 % → 100 % en 6 images).
- Une seule à la fois.
- **I2 (3 × 240 KG)** : la voix ne dit pas « 240 ». Règle de Val : tout ce qui est à l'écran
  doit être dit. Ne la mettre que si Val valide, sinon la retirer.

## 5. MONTAGE ET SON
- Poser la voix en premier, puis les clips par-dessus, puis couper au rythme des phrases.
- Chaque plan bouge (sujet qui bouge OU léger push-in / glissement si le sujet est immobile).
- **Garder le son réel ~1 s** sur le single qui cale et sur le jeté qui retombe, à −15 dB
  sous la voix : c'est ce qui rend l'échec vrai.
- Voix : −14 LUFS, crêtes −1 dB. Musique optionnelle à −22/−25 dB sous la voix, qui monte un peu
  sur le temps 6 (la percée).
- Sous-titres de la voix : groupes de 2-4 mots, blanc cassé #FAF4E6 contour noir, mots-clés
  en jaune #FFDE32 (85 kilos, single, jeté, coach, squat, 3 000 mètres, 4 janvier), en
  bas du tiers central (y ≈ 1350-1450).

## 6. EXPORT
1080 × 1920, 30 i/s, H.264, 12-16 Mbit/s, AAC 320 kbit/s → `05_EXPORT/VLOG_ATHX_P1_FINAL.mp4`.

## 7. CHECKLIST
- [ ] Le hook (single qui cale + titre de la série) est là dès la 1re image.
- [ ] Un plan ≈ toutes les secondes, aucun plan figé.
- [ ] Le son réel du single et du jeté raté est audible.
- [ ] I2 retirée si Val ne l'a pas validée.
- [ ] Dernier plan : Val face caméra + « RÉSULTAT LE 4 JANVIER ».
