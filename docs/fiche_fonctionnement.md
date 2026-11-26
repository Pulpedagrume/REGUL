# Fiche de fonctionnement : simulation, automate, IHM

Résumé des valeurs, des seuils et de la logique du projet, sans le code.
Les adresses Modbus sont en base 0. Le détail complet est dans
`docs/specification.md`.

## 1. Vue d'ensemble

| Programme | Rôle | Cycle | Lancement |
|---|---|---|---|
| **Automate** (`automate.py`) | Héberge la mémoire Modbus (serveur TCP, port 5020) et régule la tension | 100 ms | en 1er |
| **Simulation** (`simulation.py`) | Fait vivre le poste : réseau HTB, charge, transformateur, régleur | 100 ms | en 2e |
| **IHM** (Node-RED, `node-red/`) | Affiche, règle, commande | lecture toutes les 500 ms | en 3e |

- Les trois programmes passent tous par la **même mémoire Modbus**, dans
  l'automate : 16 coils et 32 holding registers. L'automate lui-même y lit et
  y écrit comme un client.
- Chaque cycle suit le même ordre : **LIRE → TRAITER → ÉCRIRE**. Les
  temporisations utilisent la durée réelle mesurée de chaque cycle.

## 2. Le poste simulé

### Le transformateur

**U_HTA = 20 kV × (U_HTB / 63) × (1 + 0,0125 × (prise − 9)) − 0,001 × I_charge**

| Grandeur | Valeur |
|---|---|
| Tension nominale | 63 kV / 20 kV |
| Prises | 17 (de 1 à 17), **prise 9 = neutre** |
| Effet d'une prise | **1,25 %**, soit environ 0,25 kV au secondaire |
| Plage de réglage | ± 10 % (18 kV en prise 1, 22 kV en prise 17, à vide sous 63 kV) |
| Chute de tension en charge | 1 V par ampère (1 kV à 1000 A) |
| Tension calculée | jamais négative (0 kV si U_HTB = 0) |

**Sens de réglage : monter = prise + 1 = tension HTA plus haute**, car il y a
moins de spires en service au primaire.

### Le régleur en charge

- Un ordre « monter » ou « descendre » n'est pris que si le régleur est **au
  repos** et **pas en butée** (prise 1 ou 17 : butée mécanique).
- La manœuvre dure **5 s**. Pendant ce temps, « manœuvre en cours » = 1 et la
  prise ne change pas. Elle change d'un cran **à la fin**.
- Un ordre reçu pendant une manœuvre est ignoré.
- Le registre « prise visée » (HR 7) indique la prise de destination pendant
  une manœuvre, et vaut 0 au repos. L'IHM s'en sert pour animer le sélecteur.

### Le temps accéléré

| Temps réel | Temps simulé |
|---|---|
| 1 s | 6 min |
| 4 min | 1 journée |
| 1 journée simulée | le calendrier avance de **15 jours** |
| environ 1 h 40 | 1 année |

- Départ : **15 janvier à 6 h**, prise 9.
- Conséquence de l'accélération : la temporisation de 10 s dure 1 h simulée,
  et une manœuvre de 5 s dure 30 min simulées. Le régulateur paraît donc
  plus lent qu'en vrai. Dans un vrai poste, 30 s et 5 s sont négligeables
  devant les variations de la charge.

### La « vie réelle » (interrupteur « Vie réelle » = 1, mode par défaut)

**Charge = 950 A × courbe type de la journée × saison**, sans aléa (entre
257 A une nuit d'été et 950 A un soir d'hiver).

Courbe type (part de la pointe, heure par heure ; entre deux heures, on
interpole en ligne droite) :

| Heure | 0 h | 2 h | 4 h | 6 h | 8 h | 9 h | 12 h | 15 h | 17 h | 19 h | 21 h | 23 h |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Part | 0,55 | 0,47 | **0,45** creux | 0,58 | 0,85 | **0,85** pointe du matin | 0,85 | 0,76 | 0,88 | **1,00** pointe du soir | 0,85 | 0,62 |

| Élément | Règle |
|---|---|
| Saison | S = 0,8 + 0,2 × cos(2π × (jour − 15) / 365) : × 1 à la mi-janvier (chauffage électrique), × 0,6 à la mi-juillet |
| U_HTB | 64 kV − 2 kV × courbe type, ± 1 kV d'aléa lent (le seul aléa du modèle) : plus haute la nuit, plus basse aux heures de pointe (environ 61 à 64 kV, dans ± 5 %) |
| Température | 12 °C − 9 °C en hiver (+ 9 °C en été), + 4 °C à 15 h et − 4 °C à 3 h. Elle sert à l'affichage, pas au calcul de la charge |

Ordres de grandeur calculés avec le modèle (U_HTB sans son aléa) :

| | 4 h | 9 h | 15 h | 19 h |
|---|---|---|---|---|
| **15 janvier** : charge | 428 A | 808 A | 722 A | **950 A** |
| **15 janvier** : température | − 1 °C | 3 °C | 7 °C | 5 °C |
| **15 juillet** : charge | **257 A** | 485 A | 433 A | 570 A |
| **15 juillet** : température | 17 °C | 21 °C | 25 °C | 23 °C |
| U_HTB (toutes saisons) | 63,1 kV | 62,3 kV | 62,5 kV | 62,0 kV |

### Le mode curseurs (interrupteur « Vie réelle » = 0)

- U_HTB et la charge viennent des **curseurs de l'IHM** : U_HTB de 55 à 70 kV,
  charge de 0 à 1200 A.
- L'horloge simulée et la température s'arrêtent.
- Exemple : mettre U_HTB à 0 kV fait passer U_HTA à 0 kV, ce qui montre le
  blocage sous-tension.

## 3. L'automate (le régulateur)

### Réglages (modifiables depuis l'IHM)

| Réglage | Par défaut | Plage autorisée | Codage Modbus |
|---|---|---|---|
| Consigne | **20,50 kV** | 19,00 à 22,00 kV | HR 10, kV × 100 (2050) |
| Bande morte | **± 1,00 %**, soit 20,295 à 20,705 kV | ± 0,70 à 5,00 % | HR 11, % × 100 (100) |
| Tempo 1re manœuvre (T1) | **10 s** (30 s en réel) | 1 à 120 s | HR 12, s |
| Tempo manœuvres suivantes (T2) | **5 s** (10 s en réel) | 1 à 120 s | HR 13, s |

- Une valeur hors plage est **ramenée dans la plage** par l'automate, qui
  **réécrit** la valeur appliquée. L'IHM affiche donc toujours la vraie
  valeur.
- **Pourquoi au moins ± 0,7 % de bande morte ?** Une prise vaut 1,25 %. Si la
  bande (2 × bande morte) est plus étroite, chaque manœuvre fait passer la
  tension de l'autre côté de la bande : le régleur « pompe » sans fin.

### Seuils fixes (non réglables)

| Seuil | Valeur | Effet |
|---|---|---|
| Blocage sous-tension | **U_HTA < 16 kV** (80 % de 20 kV) | plus aucun nouvel ordre en AUTO |
| Durée maximale d'une manœuvre | **10 s** depuis l'ordre | défaut régleur |
| Butées | prise 1 et prise 17 | aucun ordre au-delà |

### Le Grafcet (5 étapes, code envoyé à l'IHM dans HR 20)

| Étape | Ce qui se passe | On en sort quand… |
|---|---|---|
| **0 ATTENTE** | rien | **AUTO** : tension hors bande, pas de blocage, pas en butée dans ce sens → étape 1. **MANUEL** : bouton + (prise < 17) ou bouton − (prise > 1) → étape 2 |
| **1 TEMPORISATION** | tempo T1 (1re manœuvre) ou T2 (suivantes), temps restant affiché | tempo écoulée → étape 2 ; retour dans la bande, écart dans l'autre sens, passage en MANUEL ou blocage → étape 0 |
| **2 ORDRE** | ordre « monter » ou « descendre » maintenu ; surveillance de la durée (10 s) | le régleur répond « manœuvre en cours » → étape 3 |
| **3 MANŒUVRE** | l'ordre retombe ; la surveillance des 10 s continue | fin de manœuvre → étape 0, compteur + 1 |
| **4 DÉFAUT RÉGLEUR** | alarme, mode forcé en **MANUEL**, plus aucun ordre | acquittement **et** régleur arrêté → étape 0 |

Depuis l'étape 2 ou 3 : plus de 10 s depuis l'ordre → étape 4.

### Les règles à retenir

1. **T1 ou T2 ?** La 1re manœuvre attend T1 (10 s). Les suivantes attendent
   T2 (5 s) tant que la tension n'est pas revenue dans la bande. Dès qu'elle
   y revient, la prochaine manœuvre repart sur T1.
2. **Ordre puis accusé.** L'ordre reste à 1 jusqu'à ce que le régleur réponde
   « manœuvre en cours ». Il ne peut donc pas se perdre entre deux échanges
   Modbus.
3. **Un seul ordre à la fois.** Aucun nouvel ordre tant que la manœuvre en
   cours n'est pas finie.
4. **Le blocage n'agit qu'en AUTO.** Une manœuvre déjà lancée se termine, et
   le mode MANUEL reste possible.
5. **Défaut régleur.** Le mode AUTO est **refusé** tant que le défaut n'est pas
   acquitté. L'acquittement est **refusé** tant que le régleur est en
   mouvement. Après l'acquittement, on reste en MANUEL : l'opérateur doit
   remettre l'AUTO lui-même.
6. **Impulsions.** Les boutons +, − et « Acquitter » sont remis à 0 par
   l'automate dès qu'il les a lus.
7. **Mot de vie.** Il augmente de 1 à chaque cycle (HR 23), ce qui montre que
   l'automate tourne.

## 4. L'IHM (Node-RED, une seule page)

Adresse : `http://127.0.0.1:1880/dashboard/regulation`. Elle lit la mémoire
toutes les **500 ms**.

| Bloc | Contenu et seuils |
|---|---|
| **État du poste** | Tension HTA en **vert** dans la bande, **orange** hors bande, **rouge** sous 16 kV. Prise sur 17, mesures, date et heure simulées, étape du Grafcet et temps restant, compteur, mot de vie. 4 voyants : manœuvre en cours, défaut régleur, blocage, butée. **« Communication perdue »** si plus rien n'arrive pendant **3 s** |
| **Transformateur et régleur en charge** | Vue en coupe : 3 colonnes, secondaire HTA, primaire HTB, 17 sorties de prises, sélecteur et commutateur. Pendant une manœuvre, le bras tourne en **5 s** vers la prise visée et le commutateur clignote. Écart affiché : (prise − 9) × 1,25 % |
| **Vie réelle** | Scène (voir ci-dessous) et courbe de charge de la journée simulée (0 à 24 h, une valeur par tranche de 10 min simulées, veille en pointillés) |
| **Commande** | Interrupteur AUTO / MANUEL, boutons − prise et + prise (en MANUEL), « Acquitter le défaut » |
| **Réglages** | Consigne (pas de 0,05 kV), bande morte (pas de 0,1 %), T1 et T2 (pas de 1 s), limités aux plages ci-dessus |
| **Simulation** | Interrupteur vie réelle / curseurs, curseurs U_HTB, charge et jour de l'année (1 à 365) |
| **Courbes** | Tension HTA avec la bande morte (18 à 23 kV) et prise du régleur (1 à 17), sur les **10 dernières minutes réelles**, soit environ 2,5 jours simulés |

Seuils de la scène « vie réelle » :

| Élément | Règle |
|---|---|
| Ciel | nuit avant 6 h et après 21 h 30 ; aube 6 h à 7 h 30 ; jour 7 h 30 à 18 h 30 ; coucher du soleil 18 h 30 à 20 h ; soirée 20 h à 21 h 30 |
| Soleil ou lune | soleil de 7 h à 20 h, lune le reste du temps |
| Saison (sol) | hiver avant le jour 80 et à partir du jour 355 ; printemps du jour 80 au jour 171 ; été du jour 172 au jour 265 ; automne du jour 266 au jour 354 |
| Moment affiché | creux de nuit avant 6 h ; pointe du matin 6 à 10 h ; journée 10 à 17 h ; pointe du soir 17 à 21 h ; soirée après 21 h |
| Fenêtres allumées | 0 à 150 A, puis 1 de plus tous les 80 A, 10 sur 10 à 950 A |
| Fumée des cheminées | température **< 15 °C** (chauffage électrique) |
| Climatisation (texte) | température **> 25 °C** |
| Courant sur la ligne | plus épais et plus rapide quand la charge augmente |

## 5. Ce qu'on observe

Chiffres obtenus en faisant tourner l'automate et la simulation ensemble, sans réseau.
Ils varient un peu d'un essai à l'autre à cause de l'aléa sur U_HTB.

| Situation | Résultat |
|---|---|
| Démarrage (15 janvier, 6 h) | U_HTA ≈ 19,4 kV, sous la bande. Après T1, la prise monte, puis environ une prise toutes les 10 s (T2 + manœuvre). Elle atteint environ 14 vers midi |
| 2e journée d'hiver (calendrier bloqué au 15 janvier) | environ 6 manœuvres, prises 13 à 16, écart maximal 2,6 % (0,54 kV) à la montée de la charge du matin |
| 2e journée d'été (calendrier bloqué au 15 juillet) | environ 4 manœuvres, prises 12 à 14, écart maximal 2,3 % (0,47 kV) |
| Test automatique de boucle fermée | le 2e jour, l'écart reste **sous 3 %** de la consigne |

L'écart dépasse la bande morte (1 %) quand la charge monte vite : il faut
T1 ou T2 puis 5 s de manœuvre avant que la prise change.

## 6. Démonstration : action et réaction attendue

| Action dans l'IHM | Réaction attendue |
|---|---|
| Rien (départ) | La prise monte toute seule, la courbe rejoint la bande verte |
| Passer en **MANUEL**, puis cliquer **+ prise** | Ordre immédiat, sans temporisation ; le bras du sélecteur tourne en 5 s ; compteur + 1 |
| **+ prise** en prise 17 | Rien ne se passe, le voyant « Butée » est allumé |
| Consigne à **22 kV** en AUTO | La prise monte jusqu'à 17, puis le voyant « Butée » s'allume |
| Écrire une consigne hors plage (par exemple 30 kV) | Le champ de l'IHM n'accepte que 19 à 22 kV ; si une valeur hors plage arrive quand même dans la mémoire, l'automate la ramène à 22,00 kV et la réécrit |
| Curseurs, **U_HTB = 0 kV** | U_HTA = 0 kV, voyant « Blocage » allumé, aucune manœuvre |
| Curseur **jour = 196** (été) | Herbe sèche, charge environ 40 % plus faible (× 0,6), la prise redescend |
| Arrêter la simulation pendant une manœuvre | Après 10 s : défaut régleur, passage en MANUEL, AUTO refusé jusqu'à l'acquittement |

## 7. Mapping Modbus en bref

| Coils | Rôle | Registres | Rôle |
|---|---|---|---|
| 0 · 1 | ordres monter · descendre (automate → régleur) | 0 · 1 | U_HTA (kV × 100) · prise |
| 2 | manœuvre en cours (régleur → automate) | 2 · 3 | U_HTB (kV × 10) · charge (A) |
| 3 | mode AUTO (1) / MANUEL (0) | 4 · 5 · 6 | température (°C × 10, signée) · heure (min) · jour |
| 4 · 5 · 6 | boutons + · − · acquittement (impulsions) | 7 | prise visée (0 au repos) |
| 7 · 8 · 9 | défaut régleur · blocage · butée | 10 à 13 | consigne · bande morte · T1 · T2 |
| 10 | vie réelle (1) / curseurs (0) | 20 à 23 | étape · temps restant · compteur · mot de vie |
