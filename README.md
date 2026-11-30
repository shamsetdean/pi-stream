<div align="center">

<img src="assets/readme-banner.svg" alt="π.stream - Diffusion à distance" width="100%" />

<p>
  <a href="https://shamsetdean.github.io/pi-stream/"><img src="https://img.shields.io/badge/D%C3%A9couvrir-%CF%80.stream-2c5cc5?style=flat-square" alt="Découvrir pi.stream" /></a>
  <img src="https://img.shields.io/badge/Mat%C3%A9riel-Raspberry_Pi_4-0f1c2e?style=flat-square" alt="Matériel Raspberry Pi 4" />
  <img src="https://img.shields.io/badge/Statut-en_d%C3%A9veloppement-b7791f?style=flat-square" alt="Statut en développement" />
</p>

**Diffusez vos vidéos sur n'importe quel écran, depuis n'importe où dans le monde.**

</div>

> **Projet en cours de développement** — fonctionnalités incomplètes, comportement susceptible de changer. Usage en production déconseillé. Voir [DISCLAIMER.md](./DISCLAIMER.md).

## Présentation

π.stream est un système embarqué sur Raspberry Pi 4, relié à un téléviseur. Il télécharge automatiquement une vidéo déposée dans Dropbox et la diffuse en boucle, sans aucune intervention sur place. Né pour relier un écran à New York depuis Paris.

## Fonctionnement

1. **Dépôt dans Dropbox** : déposez la vidéo depuis n'importe quel appareil.
2. **Synchronisation automatique** : un script Python détecte le fichier via l'API Dropbox et le télécharge sur le Raspberry Pi.
3. **Diffusion en boucle** : la vidéo passe en continu sur le téléviseur.
4. **Contrôle à distance** : l'écran se pilote depuis n'importe où.

## Ce dépôt

Il contient le site de présentation du système.

## Technologies

Raspberry Pi 4 · Python · API Dropbox · HTML · CSS · GitHub Pages

## Licence

© 2026 Anthropotech Lab — Tous droits réservés. Voir [LICENSE](LICENSE) et [DISCLAIMER.md](DISCLAIMER.md).

---

<p align="center"><sub>Un projet <a href="https://shamsetdean.github.io/anthropotechlab/">Anthropotech Lab</a> · Si π.stream vous plaît, une étoile sur ce dépôt aide à le faire connaître.</sub></p>
