<p align="center">
  <img src="assets/novamind.png" alt="Icône NovaMind" width="112" height="112">
</p>

<h1 align="center">NovaMind</h1>

<p align="center">
  <strong>Un assistant IA qui tourne sur votre machine.</strong><br>
  Chat, agent et code, avec un modèle de langage local, sans abonnement ni compte.
</p>

<p align="center">
  <a href="https://github.com/jeromebaudy64/nova-mind-releases/releases/latest"><img alt="Dernière version" src="https://img.shields.io/github/v/release/jeromebaudy64/nova-mind-releases?label=version&color=f08a4b"></a>
  <img alt="Plateforme" src="https://img.shields.io/badge/Windows-x64-0078d4">
  <img alt="Inférence" src="https://img.shields.io/badge/inf%C3%A9rence-100%25%20locale-2b2b2b">
</p>

<p align="center">
  <a href="https://github.com/jeromebaudy64/nova-mind-releases/releases/latest"><strong>⬇ Télécharger la dernière version</strong></a>
</p>

---

NovaMind est une application de bureau qui fait tourner un modèle de langage **sur votre
ordinateur** et lui donne de quoi travailler : lire et modifier les fichiers d'un projet, lancer
des commandes, chercher dans le code, déléguer à des sous-agents. Vos conversations et vos
fichiers restent chez vous : l'inférence se fait en local, et rien n'est envoyé à un service
d'IA tiers.

## Ce qu'elle fait

- **Trois façons de travailler.** Une conversation simple, un agent qui agit dans un dossier de
  projet, et une vue Code qui suit les fichiers modifiés et leurs diffs.
- **Un agent outillé.** Une quarantaine d'outils : lecture, écriture et patchs de fichiers,
  recherche, shell et PowerShell, LSP, tâches de fond, recherche et lecture web, sous-agents,
  navigateur Playwright.
- **Vous gardez la main.** Chaque action sensible demande votre accord, avec un aperçu de ce qui va
  changer. Les outils sont confinés au dossier du projet, et les secrets sont repérés avant
  d'être écrits.
- **Les modèles en quelques clics.** Le Cookbook installe les modèles depuis Hugging Face, avec leur
  projecteur vision quand ils lisent les images. Le moteur llama.cpp est fourni ; les versions
  GPU (CUDA, Vulkan) se téléchargent à la demande.
- **Images et PDF.** Joignez une image à un modèle qui les accepte, ou les pages choisies d'un PDF.
- **Un terminal aussi.** La commande `novamind` ouvre le même agent dans une console : rendu en
  couleurs, autorisations d'une touche, historique par projet, reprise des conversations.
  `novamind -p "consigne"` exécute un seul tour, pour un script.
- **Toujours à jour.** L'application vérifie les nouvelles versions et les installe en un clic.
  Chaque mise à jour est **signée et vérifiée** avant installation.

## Installer

1. Téléchargez `NovaMind_<version>_x64_en-US.msi` depuis la
   [dernière release](https://github.com/jeromebaudy64/nova-mind-releases/releases/latest).
2. Lancez-le. L'installeur n'est pas encore signé par un certificat éditeur : si Windows
   SmartScreen l'arrête, cliquez sur **Informations complémentaires**, puis **Exécuter quand même**.
3. Ouvrez NovaMind, choisissez un modèle dans le **Cookbook**, et ouvrez un dossier de projet.

La commande `novamind` est disponible dans tout **nouveau** terminal après l'installation.

**Configuration** : Windows 64 bits. Une carte graphique NVIDIA ou compatible Vulkan accélère
nettement l'inférence ; sans elle, le moteur CPU fourni fonctionne, plus lentement. La mémoire
nécessaire dépend du modèle choisi.

**macOS (Apple Silicon)** : l'application est prête et attend sa signature Apple. Elle sera
publiée ici dès qu'elle l'aura.

## Mises à jour

Une fois installée, NovaMind se met à jour seule : elle vérifie au démarrage puis toutes les
30 minutes, et propose « Installer et relancer » en bas de la barre latérale. La vérification se
désactive dans **Réglages › Mises à jour**.

Les notes de chaque version sont publiées avec sa
[release](https://github.com/jeromebaudy64/nova-mind-releases/releases).

## Ce que contient ce dépôt

Ce dépôt publie les **binaires** de NovaMind : l'installeur MSI, sa signature de mise à jour
(minisign) et le manifeste `latest.json` que lit l'application. Le code source est privé.

## Signaler un problème

Ouvrez une [issue](https://github.com/jeromebaudy64/nova-mind-releases/issues) en précisant la
version (visible dans **Réglages › Mises à jour**, ou avec `novamind --version`) et ce que vous
avez fait.

Pour une faille de sécurité, en particulier une sortie du dossier de projet, ne décrivez **pas**
le défaut dans une issue publique : ouvrez une issue sans aucun détail technique en demandant un
canal privé, et le mainteneur vous répondra avec un moyen de le transmettre.

## Conditions d'utilisation

© 2026 Digital Novator. Tous droits réservés.

Les binaires sont mis à disposition pour un **usage personnel**, tels quels et **sans aucune
garantie**. NovaMind exécute des commandes, lit et écrit des fichiers et fait des requêtes réseau
sur votre machine, à la demande du modèle et dans les limites que vous autorisez : relisez ce que
vous approuvez. Les textes de licence des composants tiers embarqués sont livrés avec
l'application (`THIRD-PARTY-NOTICES.md`).
