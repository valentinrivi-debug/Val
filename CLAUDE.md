# Mémoire du projet — Val, coach Force Athlétique

Ce fichier est lu automatiquement au début de chaque session. Il contient tout ce qui
n'est pas déjà dans les commandes (`.claude/commands/`) : comment on travaille avec Val,
ses préférences, ses athlètes, les stats de ses vidéos et ce qui reste à faire.
**Mets-le à jour à chaque fois qu'une info durable apparaît** (nouvelle stat, nouveau cas
athlète, nouvelle préférence, idée produite), puis commit + push.

## Le projet

Val (Valentin), coach de force athlétique (SBD). Ce dépôt sert à produire son contenu
Instagram : scripts de réels, carrousels, stories, threads format tweet. Profil business
détaillé (offre 140€/mois, mot-clé DM COACHING, ton) : `.claude/context/story-profil.md`.

Commandes disponibles :
- `/script` : réels (Talking Head, One Shot, Vlog, Yap) + toutes les règles de hooks
  validées par les stats réelles (hook texte mystère, pastille clones, gabarit B-roll…).
- `/carrousel` : carrousels (7 familles, ROT, AIDA).
- `/story` : stories (17 templates Stories Pro).
- `/idees` : interview d'extraction d'idées en 2 phases.
- `/debrief` : questionnaire sur les cas concrets récents des athlètes, pour parler plus
  du coaching (et moins seulement d'éducatif) ; sort une fiche par cas + idées de contenus.
- `/vlog` : méthode de vlog imposée par Val (récit en vrac → 7 temps, une phrase de
  voix off par temps + plan + durée, hook shot, liste de tournage, captation 3 plans,
  montage 45 s = 45 plans). À appliquer absolument pour les vlogs.
- `/cas-athlete` : cas client avant/stratégie/après/projection, en carrousel ou en réel.

Carte des problématiques (stratégie d'acquisition : le prospect doit se dire « c'est
moi ») : `.claude/context/problematiques.md`, utilisée par toutes les commandes de contenu.

Sources de formation (14 PDF) : `content/ressources/`.

## Règles de travail (techniques)

- **Branche** : développer et pousser sur `claude/scripts-hooks-file-access-8fqcq9`.
- **Désynchronisation récurrente** : la copie locale perd souvent ses fichiers (dossier
  quasi vide, 1 seul commit). Diagnostic : `git fetch origin <branche>` puis
  `git merge-base --is-ancestor HEAD origin/<branche>` ; correction :
  `git merge --ff-only origin/<branche>`. Le dire à Val en une phrase, rien n'est perdu.
- **Fichiers envoyés par Val** : le dossier d'upload est effacé à chaque redémarrage.
  Copier tout fichier utile dans `content/ressources/` puis commit + push aussitôt.
  Les brouillons et extractions temporaires vont dans le scratchpad, jamais dans le dépôt.
- **Google Drive** connecté au compte `valentinrivi@gmail.com` (un seul compte possible,
  changement uniquement via les réglages de connecteurs claude.ai). Val y a un dossier
  **CLAUDE** pour m'envoyer les gros fichiers. Limite de téléchargement : **10 Mo**.
- **Vidéo** : `ffmpeg` est disponible pour extraire des images d'une vidéo < 10 Mo.
  Impossible de transcrire l'audio : toujours demander le texte du script à Val.
- **Pas d'accès au Mac de Val** (session cloud). Instagram est bloqué par le proxy réseau
  (pas de téléchargement de réels par lien) : passer par enregistrement d'écran + compression.
- **Compression iPhone** : raccourci "Encoder la vidéo", taille 640, qualité Faible.
  Sur Mac : clic droit → "Encoder les fichiers vidéo sélectionnés" → 480p.
- **Données personnelles** : Val a déjà envoyé par erreur un document fiscal (Urssaf).
  Ne jamais traiter ni recopier ce genre de document ; le signaler et l'ignorer.
- **Canva** connecté (compte de Val) : je peux lire ses designs, en créer, les dupliquer
  et les éditer. Son gabarit habituel (fond photo sombre, texte blanc + un mot jaune) :
  Val a demandé de ne PAS le réutiliser pour le carrousel Christophe. Nouveau style créé :
  fond noir texturé, gros titre condensé en majuscules, mot-clé jaune, sous-titre fin,
  cadre photo, compteur 1/9 + flèche. Val a des photos à mettre en fond.
  Il m'autorise à enregistrer les modifs Canva sans redemander ("autorise tout").
- **Identité visuelle** : logo "Riviere Strength Development" (RSD) dans
  `content/ressources/visuels/` (.ai d'origine + PNG transparent gris clair), photo de
  compète de Val, `val-detoure.png` (Val seul, 1080x1440, aligné sur la couverture).
  Canva : www.canva.com, media.canva.com et export-download.canva.com autorisés dans
  l'environnement (upload = create-upload-url + POST des octets ; export PNG transparent
  possible ; pour isoler une personne : remove-background puis masque polygonal local
  avec ImageMagick).
- **Motion design** : je fais les animations ici (HTML animé → MP4 1080x1920 via
  Playwright + ffmpeg) : `node content/motion/render.js <page.html> <sortie.mp4> <durée>`.
  Polices Anton + Inter dans `content/motion/fonts/`. Style : fond #0D0D0D, jaune #FFDE32,
  blanc cassé #FAF4E6, tiers bas laissé libre pour Val (green screen). Kit partagé
  `content/motion/common.js` (en-tête, graphique semaine par semaine, légende, textes).
  Fait : Lara, 7 séquences (`content/motion/lara/`, voix calée dans `script-voix.md`),
  format validé par Val. Kit montage ATHX bloc 2 (`content/motion/athx-bloc2/` : script validé,
  14 incrustations PNG transparentes via `content/motion/incrustation.html` (gabarit partagé, 3 lignes max), BRIEF_MONTAGE, zip) envoyé le 26/11.
  DA des incrustations : on GARDE l'actuelle (cartouche noire, Anton, mot jaune). Le 05/12, Val a
  refusé les alternatives (éditorial serif, texte Insta natif, machine à écrire, feutre, DA logo RSD
  en Passion One) : ne pas reproposer de changement de DA sans qu'il le demande.
  Règle : chaque chose visible à l'écran doit être dite à l'oral
  (Val a fait ajouter "la charge monte chaque semaine").
- **Vidéos dans Drive** : beaucoup de IMG_xxxx.mov sans nom, toutes > 10 Mo, donc
  impossibles à ouvrir ici ; le dossier Drive CHRISTOPHE ne contient que des tableurs.
- **Graphiques/schémas** : publiés en Artifact (lien), palette dataviz validée, sobres,
  mode clair/sombre. Pas de bouton d'export : pour un PDF, Safari → Partager → Imprimer
  → pincer l'aperçu → Enregistrer dans Fichiers.

## Comment travailler avec Val

- Val dicte beaucoup à la voix : coquilles fréquentes ("PDC" = PDF, "Kaizen" = ok…).
  Interpréter le sens ; si une phrase est ambiguë sur un point technique réel
  (programme d'un athlète), demander plutôt que deviner.
- Deux règles absolues déjà dans `/script` : **la voix de Val, jamais IA** et
  **posture directeur marketing + scripteur pro** (proposer, signaler les points faibles).
- Quand il demande une correction ("tu peux corriger"), ne corriger que la grammaire et
  signaler ce qui a changé, sans réécrire son style.
- Il aime : les hooks qui gardent le mystère, les analogies universelles (partir du grand
  public pour descendre vers la niche), les threads au registre réfléchi et profond,
  les incrustations texte qui portent la notation technique pendant que la voix vulgarise.
- Il n'aime pas : annoncer "3 points" d'entrée, comparer son offre à "un programme à 30€",
  l'idée que l'athlète "n'aura plus besoin du coach" (il croit au suivi long terme),
  les textes qui sonnent victime ou trop personnels, l'analogie avec la course à pied.

### Formats préférés

- **Carrousel classique** : TITRE EN MAJUSCULES + sous-titre en minuscules + mots
  surlignés en jaune.
- **Carrousel format tweet** : 1 à 2 phrases par slide, ton réfléchi, souvent une
  question en commentaire comme CTA.
- **Yap green screen** : notation de prog brute à l'écran, explication claire à l'oral.

## Journal des stats vidéo (données réelles)

Rétention = durée moyenne / durée totale.

| Vidéo | Format | Hook texte | Vues | Rétention | Followers |
|---|---|---|---|---|---|
| Dérack squat | 3 clones | "3 niveaux, 1 seul dérack efficace" | 17K | 41% | +18 |
| Mal au dos | 3 clones | "Ce que tu dois faire si t'as mal au dos" (déclaratif) | 3,3K | 28% | 0 |
| Hanche deadlift | 2 clones | "La solution pour ancrer ta hanche au deadlift" (déclaratif) | 6,8K | 30% | +4 |
| Dérack bench (nuque) | 3 clones | "3 niveaux, 1 seul dérack efficace" | 23,7K | 47% | +34 |
| Tension bench (pause) | 3 clones **sans pastille** | "3 niveaux, 1 seul détail les sépare" | 2K | 30% | +1 |
| **Poignet bench** | 3 clones + pastilles 90/120/180 kg | "3 NIVEAUX, 1 SEULE TECHNIQUE EFFICACE (tuto fin de vidéo)" | **77,7K** | **53%** | **+208** |
| Nuque bench | B-roll "Est-ce que tu savais que…" | "TA NUQUE : LE DÉTAIL QUI CHANGE TOUT (EN 30 SECONDES)" | 28,1K | 50% | +58 |

Détails du record (poignet bench) : 3K likes (4,8%), 1,1K enregistrements, 53 republications,
17 commentaires, abandon 27,5%, toutes les métriques au-dessus de sa moyenne.
Le script de cette vidéo n'a pas encore été transmis.

Leçons déjà intégrées dans `/script` : hook texte mystère > déclaratif (portée, rétention
et followers), pastille de charge obligatoire sur chaque clone, hook verbal plus tolérant en
B-roll, gabarit "Est-ce que tu savais que…". Le nombre de clones (2 ou 3) n'a pas montré
d'effet propre ; Val préfère 3.

Vidéos tournées dont les stats manquent encore : deadlift clones (hinge / se grandir),
genoux qui rentrent (clones + Yap), hanche low bar (B-roll), pied au deadlift (B-roll),
sortie de barre squat en A/B test ("je t'explique" vs sans), "Si j'avais une seule vidéo
pour faire exploser ton dérack" (a bien marché selon Val).

## Cas athlètes (données réelles données par Val)

**Louis** : bench 193 kg, soit 0,5 kg au-dessus du record de France. Athlète qui se
challenge beaucoup.
- Semaine : lundi Bench CG (quaternaire), mercredi Bench 2CT (principal), jeudi Bench
  Larsen (secondaire), samedi Bench 2CT (ternaire, charges indiquées pour ne pas pousser trop).
- Larsen par bloc : B1 1x1 + 3x5, B2 1x2 + 3x4, B3 1x3 + 3x3. Dans un bloc : S1 RPE 6,
  S2 RPE 7, S3 RPE 8 (pic), S4 charge indiquée 1x2x150 + 2x4x130.
- CG : S1 3x6 RPE 6, S2 3x6 RPE 7, S3 3x6 CAP 8, S4 2x6 CAP 7.
- À confirmer avec Val : 2CT = pause 2 temps ? CG = prise serrée ? Son script parlait
  de "deux formats challenge" mais n'en détaillait qu'un.
- Schémas publiés : répartition hebdo https://claude.ai/artifact/YaSShFrFiq5nJntVaPiTbS ,
  Larsen par bloc https://claude.ai/artifact/Q3VUK4G7vE9CVgdmoLKe8y ,
  Larsen par semaine https://claude.ai/artifact/7XhfeztfAG8tYFW3xVmh6g ,
  CG https://claude.ai/artifact/TRPGk2nhWgouQW1k9L5vmT .

**Léa** : a commencé en deadlift tradi avec de grosses douleurs de dos, max 80 kg →
sumo, 130 kg (+50). Transition progressive (1 sumo / 1 tradi), RDL pour le hinge,
back extension iso/dynamique + Pallof press. Principal 3-2-1 en top set + back-off
de 5 à 3 reps ; secondaire en cluster 8-10 reps ; incrémentation linéaire ; dernière
semaine du bloc le secondaire passe en 1x1 + 4-5x1. Suite : continuer le linéaire,
baisser l'intensité sur le volume (récup plus dure), gros changements pro à anticiper.

**Yazan** : squat 250, bench 155, deadlift 265 → 320. Problème de placement de hanche /
compréhension du hinge / répartition dans la semaine. Straight sets, retrait de la
variation pause (gênait le fessier), gros travail fessier sur 2 blocs. Deadlift primaire
en compétition (top set + back-off), secondaire en pause ; loin des compétitions on inverse.
En ce moment : phase de vie très stressante, performances qui se dégradaient →
**bloc pivot** (une séance en moins, exercices inhabituels, moins spécifique, plus de récup).
Athlète discipliné qui communique beaucoup.

**Axel** : au squat, initiait la descente par les genoux (descente en deux temps, pas
de tension en bas, extension thoracique). Consigne : laisser la hanche reculer comme
pour s'asseoir sur une chaise, accepter un buste un peu plus incliné. Tempo excentrique
+ pause isométrique en bas, RDL tempo pour les fessiers. Bloc en cours, gros progrès
en contrôle moteur.

**Christophe** (coaché en présentiel) : au bench, en reculant dans le banc, la nuque
décollait (on voyait le jour entre nuque et banc) et il perdait sa dépression scapulaire
dès qu'il tenait la barre. Correction : se placer et reculer **sans toucher la barre**
jusqu'à l'avoir au niveau des yeux (double menton, nuque enfoncée), saisir la barre sans
décrocher les épaules, reculer les derniers centimètres jusqu'à la barre au niveau de la
bouche, puis ouvrir les coudes et sortir. Résultat (vidéo avant/après) : épaules loin des
oreilles, beaucoup plus stable. On peut le nommer dans le contenu. Sur la vidéo avant,
l'espace nuque/banc ne se voit pas : ce qui se voit, ce sont les épaules collées aux
oreilles (manque de dépression scapulaire), c'est donc ça qu'il faut montrer en hook.

**Noelia** (peut être nommée, accepte qu'on cite l'endométriose) : endométriose sévère,
douleurs insertion ischio + sacrum/lombaires, mauvaise relation à l'entraînement (se
dévalorisait, pleurait, coupait les séances, a envisagé d'arrêter le sport). Objectif :
retrouver de la sérénité. 4 → 3 séances ; squat 2 → 1, deadlift 2 → 1, bench 2 gardés ;
plus d'hypertrophie et d'exos qu'elle aime ; séances courtes et rentables. Travail mental :
réflexion sur l'entraînement, recul, détachement émotionnel ; beaucoup d'écoute active et
d'empathie de Val. Endométriose bien mieux gérée via la diète (aliments bruts). Val
s'appuie sur sa formation réhab pour cibler ses déficits et lui faire produire de la force
dessus. ~3-4 mois. Aujourd'hui : bench revenu à un bon niveau, squat/deadlift encore en
retrait, mini-rechutes de douleur mieux gérées, cercle vertueux ; elle explique elle-même
son raisonnement après une séance difficile (grande maturité). Suite : début de prépa avec
un schéma plus spécifique. Pas de chiffres précis. Preuves : vocaux. Val ne diffusera QUE les vocaux
positifs (jamais ceux qui la mettraient en porte-à-faux) ; l'avant est raconté par Val.

**Lara** : -57 kg open, compète le week-end du 14-15/11/2026 : 95 kg au bench validés,
soit 2,5 kg au-dessus du minima Europe. Place aux championnats de France de bench
décrochée ~2 mois avant. Objectif : se rapprocher des 100 kg aux France. Départ : 80 kg en
début de collaboration (+15 kg). Point faible : perd sa tension pendant la pause (s'enfonce),
pas de stabilité de leg drive. Bloc de 3 semaines de pic + S4 taper (compète en fin de S4) :
- Lundi : Spoto press lourd, pause 2 secondes au-dessus de la poitrine : S1-S2 5x2, S3 2x2 + 3x2,
  S4 1x2 + 3x2.
- Mercredi : bench compèt 4x4, pause irréprochable, incrémentation linéaire ; S4 3x4.
- Jeudi : 3CT (pause 3 temps) 3x1 + Larsen 2x3, petites incréments, charge jamais
  limitante ; S3 3CT 2x1 à 83 kg ; S4 3CT 1x1 à 77,5 + Larsen 2x3 à 70 kg.
- Fin de semaine : single + 5x2 lourd ; S3 single 90 kg, 5x2 à 82,5 ;
  absent en S4 (compète).
Taper : on retire des séries mais on garde l'intensité, sinon elle se déconditionne.
Script Yap green screen écrit le 18/11 (hook "4 BENCHS PAR SEMAINE. AUCUN N'A LE MÊME
RÔLE."). Accord pour la nommer : OK.

**Matheo** (orthographe confirmée par Val ; accord pour le nommer ; kinés 2Ksport cités avec accord de Val ; vidéo de son tradi « avant » dispo) : grosses douleurs de dos (sorte de hernie), incapable de
deadlifter en tradi. Réhab autour des fonctions du dos : anti-extension, anti-flexion, rotation,
gainage général. Passage tradi → sumo (moins de flexion lombaire au départ, positions plus
faciles à tenir, morphologie adaptée au sumo). Aujourd'hui (4 mois après les douleurs) : 2 deadlifts sumo/semaine tolérés,
**220 kg**, plus grosse barre depuis le début du suivi. Très impliqué. Principal : cluster qui
mène à un single en fin de bloc (bloc du 220 : S1 10x1 à 180, S2 8x1 à 195, S3 220 avec gros
jumps). Secondaire : 3x3 + iso-yielding (positions de gainage). Pas encore de tradi ni de RDL
barre ; hinge via crossbody RDL haltère (hinge + rotation + neutralité). Réhab/préhab : BSS lourd
top set + back-off (déficit de force entre les jambes), side bend poulie, Copenhagen plank iso
(adducteurs, car 2 sumos/semaine), iso + dynamique. + réhab des kinés (cabinet 2Ksport, programme du 28/09/2026 « douleur lombaire » :
supprimer les compensations + augmenter la tolérance du bas du dos en le chargeant
progressivement au lieu de le protéger ; activation Iso GHD + ramper / Jefferson curl tempo 3-0-3-0 ;
jour OFF anti-flexion : dead bug, Zercher iso hold, Zercher Jefferson curl en position basse,
fentes bulgares ; guide douleur 0-3 continue / 4-5 réduis / 6+ stop). PDF non versionné
(données de santé d'un tiers). Orthographe du prénom sur le PDF : Matthéo. Réel « analyse d'athlète » : script + kit de montage (`content/motion/matheo/`, 20 incrustations, brief) le 03/12.

**Val lui-même** : blessure au dos sur un deadlift (surcharge sacrum/lombaire), plus
d'un an à un an et demi pour revenir, causée par une progression trop rapide (trop de
volume, de fréquence, d'intensité). Origine de sa philosophie santé + long terme.
- **Prépa ATHX (mai 2027, avec Julien et Émilien)** — point au 26/11/2026 : bloc 1 fini,
  bloc 2 en cours. 85 kg (−9 kg depuis sa dernière compète de power), poids de forme visé
  84-86 kg (sinon trop de force perdue). Run : de mieux en mieux, tolère des intensités
  plus hautes ; galère encore sur le souffle, points de côté. Force : très en retrait au
  bloc 1 (focus jeté / run / cardio) ; bloc 2 focus squat + deadlift → tout remonte ;
  squat un peu moins fort en bas ; deadlift tradi repassé du full strap au crochet (hook) →
  bien plus léger, très bonnes sensations. Métcon : avant trop vite / trop fort puis longues
  récups ; maintenant rythme de croisière constant → moins de fatigue, séries moins cassées ;
  sur les overhead il repasse par les épaules à chaque descente (épaules préservées) ;
  rythme trouvé sur burpees et sandbag. Jeté : insertion du grand dorsal encore très gênante,
  overhead douloureux à chaque réception (déficit de mobilité scapula droite) ; prise
  élargie + beaucoup d'exos spécifiques à l'échauffement → ça va mieux, mais volume et
  intensité à doser finement sinon ça s'enflamme : c'est LE gros chantier de la prépa. WOD CrossFit le lundi jusqu'à mi-décembre.
- **Point au 24/12/2026** : bloc précédent : squat, triplé prévu fini en single, bien plus dur
  que prévu, grosses erreurs techniques → électrochoc, il pense avoir perdu trop de poids (objectif :
  faire remonter) ; jeté raté à 100, PR à 95 ; deadlift PR 240 en triplé ; run et ski en progrès.
  Bloc actuel (se termine par une simulation complète d'ATHX, prévue le lundi 4 janvier 2027) :
  retour au schéma de référence avec son coach (pin squat 2x2 + back-off high bar squat 2x5) → buste
  bien plus fort, moins de dégradation technique ; WOD CrossFit retiré → grand dorsal beaucoup moins
  contraint au lock du jeté, mais toujours du mal à emboîter et à avoir une fente solide ; deadlift
  toujours très bien ; semaine 2 : séance très dure (force l'après-midi + run et ski le soir).
  Objectifs simulation : plus de 3000 m au ski ; nouvelle stratégie : skier fort dès le départ (~85 %)
  et tenir, au lieu de skier pour récupérer comme la dernière fois ; run visé à 4 min/km. Fêtes à gérer.
  Série de vidéos prépa ATHX : nom signature « DU POWER À L'ATHX », numéroté par épisode (ép. 1 = vlog du 24/12) ;
  vlog partie 1 publié le 24/12 (kit `content/motion/vlog-athx-p1/`), partie 2 = simulation du 4 janvier.

## Idées en réserve (pas encore produites)

- **Interview `/idees`** : histoire de sa blessure ; hyperfréquence SBD ("300 au squat,
  pas capable d'un squat à vide") ; le sous-maximal (60-85%) qui transfère au 1RM,
  vu chez ses athlètes revenus de blessure ; le cardio négligé en power ; l'éthique
  (coachs qui démarchent des athlètes déjà suivis) ; programmation simple (à développer) ;
  sa passion cartes Pokémon (One Shot autodérision).
- **Clones écrits et validés, à tourner** : regard au squat (plafond → pieds → regard
  neutre fixé au sol 1-2 m devant, hook "3 niveaux, 1 seul regard efficace") ; rebond sur
  la poitrine au bench (rebond → descente contrôlée mais relâchement au contact → pousser
  contre la barre même au contact, hook identique au record "3 niveaux, 1 seule technique
  efficace"). Le bench reprend le fond de la vidéo "tension bench" qui avait floppé sans
  pastille : bon test de la règle des pastilles.
- **10 clones techniques écrits le 24/12** (`content/scripts/clones-technique-2026-12-24.md`), sujets jamais traités :
  squat profondeur, descente, écartement des pieds, départ de la descente (cas Axel non nommé) ; bench respiration,
  descente, grip ; deadlift prise (crochet), respiration, descente de la barre.
- **8 clones pour le tournage du 13/12** (`content/scripts/tournage-2026-12-13.md`) : regard, respiration,
  placement barre, talons (squat) ; leg drive, poignet V2 (bench) ; hauteur des hanches + barre loin des
  tibias en NOUVEAU PATTERN (le Clone 3 repère l'erreur d'entrée, « Stop. Là, tu… ») à comparer au classique.
- **4 clones techniques écrits le 26/11, à tourner le 27/11** (`content/scripts/clones-technique-2026-11-26.md`) :
  fesses qui montent au squat, trajectoire de barre au bench, verrouillage au deadlift,
  respiration au squat (proche du sketch « gaine-toi » : les espacer à la publication).
- **Clones non techniques** : **format discussion** à table, sans "ça ressemble à quoi"
  ni démo (la démo tombe à plat hors technique). Hook texte "3 niveaux…" gardé sans
  "(tuto fin de vidéo)", tension gardée par une dernière réplique qui fait sourire.
  **Toujours 3 athlètes qui incarnent un problème courant, jamais 3 coachs** (Val a
  refusé le format "3 niveaux de coaching"). Validé : séance compliquée (forcer coûte que
  coûte → couper la séance → ajuster la charge pour rester dans le RPE, chute "Je vais
  peut-être enlever 20 kilos alors" / "Commence par 10"). Écrit, en attente de
  validation : la douleur en séance (forcer dans la douleur → tout arrêter → adapter
  amplitude/variante/charge pour rester dans l'indolore, prévenir le coach, kiné si ça
  persiste ; chute sur le "no pain no gain" de la bio).
- **Clones "douleur"** (Val constate que la douleur marche bien en clones) : la douleur
  va dans la 1re réplique du Clone 1, jamais dans le hook texte (record poignet = douleur
  dans le dialogue + hook mystère ; "mal au dos" = douleur dans un hook déclaratif →
  flop). Idées proposées : épaule au bench, coudes au bench, bas du dos au bench,
  genoux au squat, bas du dos au squat (réutiliser le script bassin/bracing), poignets
  et coudes au squat low bar, bas du dos au deadlift, hanche/aine en sumo.
- **Clones** : clones non techniques sur la stagnation, la douleur, le test du max, le
  retour au coach, la nutrition, le mental pré-compétition ; dos qui s'arrondit au
  deadlift.
- **B-roll "Est-ce que tu savais que…"** : le grip (irradiation, déclinable sur les 3
  mouvements), le regard au squat, la respiration avant le décollage au deadlift.
- **Psycho / threads** : syndrome de l'imposteur du lifteur intermédiaire, le contrôle
  comme refuge (brouillon écrit), la dépendance à la sensation de "forcer", le coach
  qui ne doit pas rassurer en permanence, le coach miroir plutôt que sauveur.
- **Yap discours intérieur / comparaison** (04/12, 2 scripts écrits dans `content/scripts/yaps-mental-2026-12-04.md` : comparaison + discours intérieur, sans citer CrossFit ni athlète ni livre, choix de Val) : analogie
  de Val « ton volume hebdo de négativité > ton volume de séries de bench » ; le discours
  intérieur est une technique qui s'entraîne (repérer = retour vidéo, remplacer = nouveau cue,
  répéter, commencer sur les séances faciles). Val n'a PAS lu *Chasing Excellence* (Bergeron) :
  ne pas citer le livre comme source. Pas de faux chiffre (« 60 000 pensées/jour »).
  + Yap 3 « boule de neige » (version modifiée par Val) et Yap 4 « 8 clés pour sortir de la
  comparaison » (liste) : kits de montage dans `content/motion/yaps-mental/` (05/12).
- Carrousel du cas Louis (famille L'Histoire).
- **Format "objection"** (sans clones, inspiré d'un autre créateur) : objection → réponse
  courte → insistance ("mais…") → recadrage en une phrase → etc. Val le veut un peu plus
  long, sans "ok, et…" à la fin. Écrit, en attente : "Je débute, un coach c'est pas trop
  tôt ?" (pas lourd → apprendre seul avec Insta → je progresse déjà → je verrai quand je
  stagnerai ; chute possible sur sa propre blessure). Tournage : en réponse à un
  commentaire, ou voix hors champ qui pose les questions.
- **Format "hook conditionnel"** (inspiré d'une vidéo running à 253K likes) : "Si tu
  [action difficile] et que tu [étape]…" → une phrase par étape, un plan par phrase →
  "…voilà ce que tu verras" → résultat montré en grand, plus un mot. Écrit, en attente :
  le bench de Louis (sa semaine décrite sans les sigles CG/2CT, non confirmés → payoff le
  193 kg). Alternative proposée : journée de compétition vue par le coach. Val aime ce
  format pour montrer ce qu'il met en place avec ses athlètes → série possible, un
  athlète par vidéo (Léa 130 kg, Yazan 320 kg écrits en brouillon).
- **Sketch "le cue incompris"** (à tester au tournage, PAS encore dans `/script` tant que
  Val n'a pas ses propres stats) : inspiré d'une vidéo performante d'un autre créateur
  ("bend the bar" → pression des auriculaires). 5 temps : cue répété en boucle, l'athlète
  craque → "explique-moi ce que tu fais" (mauvaise interprétation révélée) → "Voilà",
  recadrage partie du corps + direction, "essaie" → l'athlète reformule et commente en
  direct → mécanisme en une phrase, le coach assume ("j'ai mal expliqué, celle-là je la
  prends pour moi"), relance sur le défaut suivant. Scripts écrits : "éloigne tes épaules
  de tes oreilles" (bench, validé par Val : le twist révèle que ses épaules ne touchent
  pas le banc quand il recule ; nouveau cue = enfoncer la nuque dans le banc et l'allonger
  en reculant, le plus relâché possible) et "gaine-toi" (squat, validé par Val : il rentre le ventre au lieu de le gonfler à 360°).
  Aussi "remonte tes fesses" (deadlift, validé : part trop assis, en remontant les
  fesses son dos perd sa position ; twist = descendre vers la barre hanche en arrière,
  épaules légèrement devant ; relance finale "pourquoi tu l'arraches" → partie 2 possible
  sur "mets-toi en tension"). Hook texte commun conseillé pour la série : "Le cue que tout
  le monde comprend de travers". Candidats restants : "plie la barre", "genoux dehors",
  "pousse avec les talons", "mets-toi en tension", "garde le dos droit".

- **Lot de 10 scripts écrits le 05/11, en attente de retour de Val** :
  clones "douleur" épaule au bench (coudes 45-70°, barre bas des pecs), bas du dos au
  deadlift (mise en tension avant de décoller), coudes au squat low bar (le dos porte,
  les mains tiennent), aine en sumo (genoux = orteils) ; clone discussion "test du max"
  (sous-max 60-85 %, chute "En compète." / "…On s'inscrit où ?"). Sketchs cue incompris :
  "pousse avec tes jambes" (bench, pousser vers le rack, fesses collées), "genoux dehors"
  (squat, trois appuis du pied), "garde le dos droit" (deadlift, droit ≠ cambré à fond).
  Sketchs coaching : "le RPE 7 le plus suspect" (retour vidéo, RPE = reps en réserve) et
  "je me sens trop bien, je rajoute une série ?" (semaine de décharge).

## Déjà produit ou publié (ne pas refaire)

- Carrousel tweet « l'intention sous chaque barre » (écrit le 22/12, angle de Val : intention > focus technique une fois la technique répétable ; `content/carrousels/tweet-intention.md`).
- Carrousel tweet « prophétie autoréalisatrice » (écrit le 20/12, `content/carrousels/`, pour le soir même).
- Carrousel tweet « effet nouveau départ » (écrit le 11/12, `content/carrousels/`, à publier ~15/12 pour préparer les ventes de janvier).
- Carrousel tweet « biais du survivant » (V1 écrite le 06/12, `content/carrousels/`, angle à ajuster).
- Carrousel tweet « adaptation hédonique » (écrit le 01/12, `content/carrousels/`), 1er d'une
  série psycho/socio (autres sujets proposés : biais du survivant, effet nouveau départ pour
  mi-décembre, Dunning-Kruger, aversion à la perte, coût irrécupérable, Goodhart, paradoxe du choix…).

- Carrousel « Je vérifie juste que… » (écrit le 01/12, format repris d'un autre créateur :
  même photo sur 8 slides, étiquette blanche « Je vérifie juste que » + une phrase « tu sais
  que… » qui change). Val a refusé le carrousel imposteur pour ce soir-là. Clones du 27/11
  publiés : stats à récupérer.

- Thread tweet "la discipline, un mot trop utilisé" (écrit le 24/11, angle validé par Val) :
  la discipline = conséquence d'un bon système (organisation, clarté, plaisir), pas une
  vertu morale ni de la volonté pure ; mal comprise elle devient rigidité. Chute : "Être
  discipliné, c'est s'organiser pour que les bons choix deviennent faciles."

- Thread tweet "syndrome de l'imposteur du lifteur intermédiaire" (écrit le 24/11, en
  attente) : S1 "Trop fort pour te dire débutant. Pas assez pour te sentir légitime.",
  chute "Tu n'as pas à mériter ta place sous la barre. Tu l'as déjà."

- Couverture Canva "PERFORMANCES ATHLÈTES" (11/11) pour un carrousel des perfs de ses
  athlètes : https://canva.link/oc7kcib8waqmf1f — refaite avec la vraie photo de compète
  de Val (fond assombri, SEUL Val détouré par-dessus le titre = effet calque ; les autres
  et la barre restent dans le fond ; logo RSD en bas). Val = l'athlète en noir au centre,
  poings serrés, sur sa photo de compète.

- Carrousel "TU STAGNES ? avant de changer de programme" (écrit le 10/11, en attente) :
  6 slides, sommeil / séries à l'échec / technique / régularité → CTA COACHING.
  Val a aussi refusé les Yaps "tu notes tout sauf l'essentiel", "le coach qui rassure",
  "pas besoin d'un coach quand tout va bien".

- 5 Yaps "donner envie de prendre du coaching" (écrits le 10/11, à tourner) : douleur
  (Léa, "la pire chose à faire quand t'as mal"), vie chargée (Yazan, bloc pivot), plafond
  (Louis, 193 kg, chaque séance a un rôle), retour vidéo (Christophe, "tu regardes quoi ?" : REFUSÉ par Val, remplacé par "tu notes
  tout sauf l'essentiel" : sommeil, boulot, stress, le contexte autour de la barre),
  le programme parfait n'existe pas (ajustements : Noelia 4→3 séances, Léa sumo).
  Tous en CTA COACHING en DM. Val a demandé de NE PAS citer Léa (Yap 1, réécrit en
  générique) ni Yazan (Yap 2, "un de mes athlètes") : demander avant de nommer un athlète.

- Script clones "barre trop lourde au dérack bench" (écrit le 08/11, en attente) : hook
  "3 NIVEAUX, 1 SEULE SORTIE DE BARRE EFFICACE (TUTO FIN DE VIDÉO)", pastilles 70/100/140 ;
  angle hauteur des supports + bras tendus + barre posée au-dessus des épaules sans la
  tirer (différent de la vidéo dérack nuque).

- Script réel Noelia (facecam + B-roll, 30-45 s, écrit le 07/11, en attente de retour) :
  hook texte "ON A FAIT MOINS. ELLE A TOUT CHANGÉ.", vocal positif de Noelia en payoff,
  CTA COACHING.

- Thread tweet "la dépendance à la sensation de forcer" (écrit le 06/11, en attente de
  retour ; S1 "Si tu ne sors pas détruit de ta séance, tu as l'impression de ne rien
  avoir fait.", chute "j'en avais encore"). Angle voulu par Val, réparti dans les slides
  (pas de slide dédiée) : oui il faut forcer, c'est un sport de force, mais les séries qui
  construisent la base sont loin de l'échec ; garder du rendement pour récupérer et être
  en forme sur la séance principale.
- Threads tweet : attachement émotionnel à l'échec ; total ≠ identité ; la négativité
  sur les réseaux ; la performance est contextuelle ; réagir à une séance ratée (publié) ;
  la proactivité de l'athlète et les clés données par le coach (prêt, dernière version :
  S9 "La proactivité, c'est ce qui peut vraiment faire décoller ta progression. Alors
  deviens acteur de celle-ci.").
- Carrousel Christophe (épaules collées aux oreilles → 4 étapes → résultat → CTA
  COACHING), 9 slides, Canva « CAROUSEL CHRISTOPHE — ÉPAULES BENCH » ; reste à mettre
  les captures avant (slide 1) / après (slide 8) et les photos de fond.
- Carrousels : ce qui se passe derrière un retour technique de 24h ; 5 erreurs de
  programmation (format tweet) ; checklist dérack bench ; Yazan ; jeu de cartes.
- Vidéo épinglée de présentation de l'offre (script final validé).
- Graphique de progression en fourchette de reps :
  https://claude.ai/artifact/2mVBrUJG8tf6vVbDw5qnBQ

## Chantiers en cours

0. **Stratégie stories (29/11)** : Val a perdu 6-7 athlètes en 2 mois et ne fait presque plus
   de stories. Plan proposé : routine 7 jours (quotidien, sondage, preuve, Q/R, perf athlètes,
   prépa ATHX, vente COACHING), relance en DM de chaque réponse, places annoncées. Raisons des
   départs (Val) : budget, changement d'objectif, difficulté à suivre la programmation.
   Pistes : pause au lieu d'arrêt, prog adaptée au temps réel dispo dès le bilan, stories qui
   répondent à ces 3 objections (Noelia 4→3 séances, bloc pivot).
   **Tâche planifiée « Story du jour pour Val »** (trig_01LdK3NYXJDSLVYxLmdF2wYp) : chaque jour
   à 7 h 47 (Paris), nouvelle session + notif push ; suit `content/stories/plan-hebdo.md` et
   tient `content/stories/journal.md` (anti-répétition). Sans connecteurs (Canva/Drive).
   16/12 : Val ne veut que 2-3 CTA par semaine ; le reste = vie + « CTA cachés » (montrer son travail).
   Fichiers : `content/stories/banque-cta.md` (10 CTA 1 slide), `content/stories/idees-cta-caches.md`.
   Le rappel tournait bien mais n'écrivait jamais dans le journal (aucune entrée après le 30/11).
   20/12 : rappel renommé « Stories du jour pour Val », message court : CTA (banque) le mardi, jeudi,
   dimanche ; les autres jours, 1 CTA caché + 1 story de vie formulés en déclencheurs.

1. **Analyser la vidéo record (poignet bench)** : elle est dans le dossier Drive CLAUDE
   mais fait 58 Mo. Il faut une version < 10 Mo + le texte du script, puis en faire la
   référence du format clones dans `/script`.
2. **Yap "garde les mêmes exercices d'assistance"** : script écrit (fourchettes de reps,
   3x8-12), il reste à choisir l'analogie d'ouverture (piano, régime, jeu vidéo, recette).
3. **Yap record de Louis** : script réécrit, attend la confirmation de 2CT / CG.
4. **PDF force athlétique de 147 pages** jamais reçu (échecs d'envoi) : passer par le
   dossier Drive CLAUDE.
5. Récupérer les stats manquantes listées plus haut et compléter le journal.
