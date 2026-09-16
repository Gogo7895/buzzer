# Buzzer 🔴

Un site (installable comme une app) avec un gros bouton rouge : quand l'un de vous
appuie, l'autre reçoit une alerte sonore immédiate sur son téléphone, via le service
gratuit [ntfy.sh](https://ntfy.sh).

## Fichiers

- `index.html` — la page avec le buzzer
- `manifest.json` — permet d'installer la page comme une app (icône sur l'écran d'accueil)
- `sw.js` — service worker (mise en cache pour un fonctionnement hors-ligne partiel)
- `icons/` — icônes de l'app

Les deux "topics" secrets ntfy utilisés sont codés dans `index.html` :
- `hl-hugo-b5dfb19cf4` (Hugo reçoit ici)
- `hl-lana-0d9dbdd976` (Lana reçoit ici)

Ce sont juste des noms aléatoires, pas de vrai secret de sécurité — n'importe qui
qui devine le nom exact pourrait envoyer une alerte. C'est suffisant pour un usage
perso, mais ne les partage pas publiquement.

## Important à savoir : "sonner" a une limite sur iPhone

- **Android** : en réglant la priorité du topic sur "Urgent" dans l'app ntfy, la
  notification peut s'afficher plein écran avec une sonnerie qui boucle, comme un
  appel entrant.
- **iPhone** : Apple interdit aux apps tierces (dont ntfy) de faire sonner le
  téléphone en boucle façon appel — ça nécessite une autorisation spéciale
  ("Critical Alerts" / CallKit) qu'Apple ne donne pas à ce type d'app. Lana aura
  donc un son fort et une notification bien visible, mais pas une sonnerie infinie
  jusqu'à ce qu'elle décroche.

Si un jour vous voulez une vraie sonnerie façon appel sur iPhone, il faudra une
vraie app native avec un compte développeur Apple (99$/an) — dites-le moi si vous
voulez qu'on en discute plus tard.

**Pour compenser sur iPhone** : un appui sur BUZZ ne fait pas qu'un seul envoi,
il relance automatiquement l'alerte toutes les 4 secondes (donc plusieurs sons/
vibrations coup sur coup) jusqu'à ce que la personne qui a appuyé tape sur
ARRÊTER, avec une coupure de sécurité au bout d'environ 1 minute. C'est gratuit
et ça se rapproche du comportement "ça sonne jusqu'à ce qu'elle réagisse" sans
dépendre d'une app payante comme Pushover.

## 1. Installer l'app ntfy sur les deux téléphones

- iPhone : App Store → chercher "ntfy" → installer
- Android : Play Store → chercher "ntfy" → installer

Puis dans l'app :
- **Hugo** s'abonne au topic `hl-hugo-b5dfb19cf4`
- **Lana** s'abonne au topic `hl-lana-0d9dbdd976`

(Bouton "+" dans l'app ntfy → coller le nom du topic → Subscribe)

Sur Android, pensez à ouvrir les réglages du topic dans l'app ntfy et mettre la
priorité par défaut sur "Urgent" (Max) pour avoir l'alerte plein écran + sonnerie.

## 2. Mettre le site en ligne (gratuit, ~5 min)

Le plus simple sans rien installer sur l'ordinateur : **GitHub Pages**.

1. Créer un compte gratuit sur https://github.com si besoin
2. Créer un nouveau repository (bouton "New repository"), le nommer par exemple `buzzer`
3. Dans le repository, cliquer sur "Add file" → "Upload files"
4. Glisser-déposer les 4 éléments : `index.html`, `manifest.json`, `sw.js`, et le dossier `icons`
5. Cliquer "Commit changes"
6. Aller dans "Settings" → "Pages" → sous "Branch", choisir `main` et `/ (root)` → Save
7. Après 1-2 minutes, l'URL du site apparaît en haut de cette page (genre `https://tonpseudo.github.io/buzzer/`)

Alternative encore plus rapide pour tester tout de suite (site temporaire) :
glisser le dossier entier sur https://app.netlify.com/drop (un compte gratuit
est demandé pour garder le site en ligne durablement).

## 3. Installer la page comme une app sur les deux téléphones

Une fois l'URL en ligne, ouvrez-la dans le navigateur sur chaque téléphone :

- **iPhone (Safari)** : bouton Partager → "Sur l'écran d'accueil"
- **Android (Chrome)** : menu ⋮ → "Ajouter à l'écran d'accueil" / "Installer l'application"

## 4. Utiliser

Ouvrir l'app, choisir son prénom en haut (une seule fois, c'est mémorisé), puis
appuyer sur le gros bouton rouge BUZZ pour faire sonner l'autre.

## 5. Fonctionnalités ajoutées

- **Vibration côté expéditeur** : à chaque envoi, le téléphone qui appuie vibre
  aussi (retour tactile immédiat). Ne fonctionne que si celui qui appuie est sur
  Android — Safari sur iPhone ne supporte pas l'API de vibration web, donc si
  c'est Lana qui buzz depuis son iPhone, son téléphone à elle ne vibrera pas au
  moment d'appuyer (ça n'empêche pas Hugo de recevoir la notif normalement).
- **Deux boutons d'action sur la notification** : "J'ai vu 👀" (je réponds, j'arrive)
  et "⏹ Arrêter" (silence, mais pas maintenant). Les deux, tapés directement depuis
  la notif sans ouvrir l'app, renvoient un message à l'expéditeur qui **arrête sa
  sonnerie en boucle**, avec un texte de confirmation différent selon le bouton
  utilisé. Ça ne marche que si la page de l'expéditeur est restée ouverte pendant
  que ça sonne (elle écoute en direct via une connexion au serveur ntfy).
- **Vibration en boucle côté récepteur** : je ne peux pas définir un pattern de
  vibration personnalisé depuis le code (l'API de ntfy ne l'expose pas), mais
  l'app ntfy a un réglage fait exactement pour ça : **Réglages → "Keep alerting
  for highest priority"** (répéter l'alerte pour priorité maximale). Une fois
  activé, le son/la vibration boucle en continu sur une alerte "Urgent" jusqu'à
  ce que la notification soit ouverte — combiné à nos envois automatiques toutes
  les 4 secondes, ça se rapproche fortement d'un vrai appel qui sonne. **Chaque
  personne doit l'activer elle-même** dans son app ntfy (Hugo et Lana). Limite
  connue : sur certaines versions d'Android, taper sur nos boutons "J'ai vu" /
  "Arrêter" ne coupe pas toujours cette boucle locale immédiatement (bug connu
  de l'app ntfy) — il faudra alors ouvrir/glisser la notification pour la
  silencer complètement, même si le message est bien envoyé à l'expéditeur.
- **Détection hors-ligne** : si le téléphone n'a pas de connexion, le bouton est
  grisé et affiche "Pas de connexion" au lieu d'échouer silencieusement.
- **Demander la position de l'autre 📍** : un petit bouton sous BUZZ envoie une
  demande. La personne qui reçoit doit **explicitement appuyer sur "Envoyer ma
  position"** dans une bannière qui s'affiche — ce n'est jamais automatique ou en
  arrière-plan (ni iOS ni Android ne l'autoriseraient de toute façon, et ça
  respecte la vie privée de chacun). Une fois envoyée, la position arrive sous
  forme de lien Google Maps cliquable directement depuis la notification.

  **Important : cette fonctionnalité ne marche qu'une fois le site déployé en
  ligne** (étape 2 ci-dessous), pas en local — le bouton "Ouvrir" de la
  notification doit pointer vers une vraie URL https accessible depuis
  n'importe quel téléphone. Une fois déployé, ça fonctionne sans rien configurer
  de plus.
- **Messages rapides** : 3 petits boutons (🚨 Urgent, 💭 Pense à toi, 📞 Appelle-moi)
  envoient chacun une notification unique (pas de sonnerie en boucle, contrairement
  à BUZZ) avec un ton et une priorité différents.
- **Bouton "📲 Installer l'app"** : sur Android, il ouvre directement la vraie
  fenêtre d'installation native (une seule pression suffit). Sur iPhone, **Apple
  ne permet à aucun site d'installer une app automatiquement** — le bouton affiche
  donc à la place un petit guide visuel avec les 3 étapes à suivre (Partager →
  Sur l'écran d'accueil → Ajouter). Le bouton se cache tout seul si l'app est
  déjà installée.
