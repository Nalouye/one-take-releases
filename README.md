<p align="center">
  <img src="docs/animation.gif" alt="one take." width="660">
</p>

<p align="center"><b>Toute la chaîne voix dans un seul plugin.</b><br>
Pour Windows (VST3) et Mac (VST3, Audio Unit), pensé pour enregistrer au micro comme pour mixer.</p>

<p align="center"><b><a href="https://nalouye.github.io/one-take-releases/">Voir le site de One Take</a></b></p>

<!-- version -->
## Dernière version : 0.4.0

**[Télécharger One Take 0.4.0 pour Windows](https://github.com/Nalouye/one-take-releases/raw/main/OneTake-0.4.0-Installateur.exe)** (installateur, 64 bits)

**[Télécharger One Take 0.4.0 pour Mac](https://github.com/Nalouye/one-take-releases/raw/main/OneTake-Mac-0.4.0.dmg)** (Intel et Apple Silicon)

14 effets à cumuler, Reverse, Stutter et Tape stop, textes corrigés.
<!-- /version -->

**[Voir la présentation vidéo (1 min 14, sans son)](docs/presentation.mp4)**

![One Take, correction de hauteur](docs/interface-autotune.png)

## Installer

### Windows

1. Télécharge l'installateur de la dernière version, en haut de cette page.
2. Ferme ton logiciel de musique, puis lance l'installateur. Il n'est pas signé : si Windows affiche « Windows a protégé votre ordinateur », clique sur **Informations complémentaires**, puis sur **Exécuter quand même**.
3. Dans FL Studio : **Options > Manage plugins > Find installed plugins**, puis ajoute One Take sur la piste de ta voix.

Pour le retirer, passe par les applications installées de Windows. Une case permet de supprimer aussi tes réglages et sauvegardes.

### Mac (première version, Intel et Apple Silicon, macOS 10.13 ou plus)

1. Télécharge le fichier `.dmg` pour Mac, en haut de cette page, et ouvre-le.
2. Ferme ton logiciel de musique, puis double-clique sur **Installer One Take**. Il n'est pas signé par Apple : si macOS le bloque, va dans **Réglages Système > Confidentialité et sécurité**, puis clique sur **Ouvrir quand même**.
3. Relance ton logiciel de musique et cherche les nouveaux plugins.

## En bref

- **Mode Auto** : One Take écoute ta voix et règle la chaîne pour toi.
- **Préréglages** pour le chant, le rap et les effets, et 19 ambiances inspirées d'artistes.
- **Voix de référence** : rapproche l'égalisation et la compression d'une voix que tu lui donnes.
- **Latence faible** pour chanter au casque, **qualité maximale** pour le mixage.
- **Quatre thèmes** : Sombre, Clair, Bleu nuit, Prune, avec des effets de lumière que tu peux couper.

## La chaîne

| Module | Ce qu'il fait |
|---|---|
| Nettoyage | Réduit le bruit, les plosives et les respirations |
| Gate | Coupe le fond entre les phrases : gate, expander, ducker, souffle doux |
| Égaliseur | Jusqu'à 24 bandes à la souris, bandes dynamiques, écoute d'une bande en solo, gain automatique |
| Tune | Correction de hauteur, clés majeures et mineures (C à B), entrée MIDI, effet robot |
| Compresseur | Cinq caractères, de l'optique doux au moderne transparent |
| De-esser | Adoucit les sifflantes |
| Saturation | Cinq couleurs, de la lampe à la bande |
| Air | Ouvre le haut du spectre |
| Effets | 14 effets à cumuler, chacun avec son dosage : téléphone, radio, mégaphone, lo-fi, doubleur, chorus, délai, phaser, flanger, vocodeur, sous l'eau, auto-pan, shimmer, vinyle / K7 |
| Réverb | Calable sur le tempo |
| Limiteur | Empêche la sortie de saturer |

![One Take, égaliseur](docs/interface-egaliseur.png)

![One Take, module Effets](docs/interface-effets.png)

![One Take, préréglages](docs/interface-artistes.png)

*Les préréglages « Esprit… » sont inspirés d'un univers musical. Ils ne sont ni réalisés ni approuvés par les artistes cités.*

## Aussi dans One Take

- **Quatre boutons à tenir**, automatisables : **Throw** envoie un mot dans l'écho, **Reverse** relit la voix à l'envers, **Stutter** la répète en rafale, **Tape stop** l'arrête comme une bande.
- **Détection de la clé** à partir d'une instru.
- **Mesure du volume (LUFS)** en sortie.
- En option : **ordre libre des modules** et **volume automatique** de la voix.

## Mises à jour

One Take vérifie de temps en temps s'il existe une nouvelle version et l'annonce en haut à droite. Rien ne s'installe sans ton accord : ouvre l'engrenage, clique sur **Mettre à jour**, puis redémarre ton logiciel de musique. La version précédente est conservée à côté.

Selon l'option choisie dans l'installateur, Windows peut demander une autorisation à chaque mise à jour.

## Versions précédentes

Elles restent disponibles dans [versions-precedentes](versions-precedentes), si tu as besoin de revenir en arrière.

## À propos

One Take est en cours de développement. Ce dépôt sert à distribuer les mises à jour et ne contient pas le code source.

Le logo utilise la police [Comfortaa](docs/Comfortaa-LICENSE.txt), sous licence OFL.
