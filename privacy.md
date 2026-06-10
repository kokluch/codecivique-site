---
title: Politique de confidentialité
permalink: /privacy/
---

# Politique de confidentialité

_Dernière mise à jour : 11 mai 2026._

Code Civique est une application iOS conçue pour fonctionner entièrement sur votre appareil. La présente politique décrit, en termes simples et exhaustifs, ce que l'application fait et ne fait pas avec vos données.

## Données collectées par l'éditeur

**Aucune.**

L'éditeur de Code Civique ne collecte aucune donnée vous concernant. Aucune information n'est transmise à un serveur de l'éditeur ni à un service tiers. L'application fonctionne hors ligne ; elle n'a pas besoin d'une connexion Internet pour vous accompagner dans votre préparation.

Concrètement :

- **Aucun compte** n'est requis pour utiliser l'application.
- **Aucun identifiant** publicitaire, analytique ou de suivi (IDFA, IDFV, etc.) n'est lu ni partagé.
- **Aucune donnée de session** (réponses, scores, statistiques) ne sort de votre appareil.
- **Aucune donnée de paiement** n'est traitée par l'application : Code Civique est gratuit et ne propose pas d'achat intégré.
- **Aucun pisteur** tiers (analytics, crash reporting externe, publicité, A/B testing) n'est intégré au binaire.

## Données stockées localement sur votre appareil

L'application conserve uniquement les informations nécessaires à son fonctionnement, dans le conteneur sandboxé que iOS attribue à l'application. Ces données ne quittent jamais l'appareil et ne sont jamais lues par l'éditeur :

- **Vos préférences** (nombre de questions par défaut en mode entraînement, état d'acceptation de l'avertissement officiel) via `UserDefaults`.
- **Vos statistiques** (historique des sessions, résultats par thème, scores) via `UserDefaults`, en lecture/écriture locale uniquement.

Lorsque vous désinstallez Code Civique depuis votre appareil, iOS supprime l'intégralité de ces données. Vous pouvez également réinitialiser les statistiques depuis l'écran **Réglages** de l'application à tout moment.

## Permissions système demandées

Code Civique ne demande **aucune permission sensible** :

- Pas d'accès au micro, à l'appareil photo, à la localisation, aux contacts, au calendrier, à la galerie photo, à la santé, ni aux notifications.
- Pas d'accès au réseau (l'application n'a pas besoin d'Internet pour fonctionner).

## Synthèse vocale et intelligence artificielle sur l'appareil

L'application peut utiliser la synthèse vocale système (`AVSpeechSynthesizer`) pour lire les questions à voix haute. Cette synthèse est effectuée localement par iOS et n'envoie aucun texte à un serveur.

Sur les appareils compatibles, les explications après chaque réponse peuvent être générées par les modèles de langage embarqués dans iOS (Foundation Models). Tout ce traitement reste local : aucun texte de question, de réponse ou d'explication n'est transmis à un serveur tiers ni à l'éditeur.

## Fichier de manifeste de confidentialité (Apple Privacy Manifest)

Le fichier `PrivacyInfo.xcprivacy` joint à l'application déclare officiellement à Apple :

- `NSPrivacyTracking = false` — aucun suivi.
- `NSPrivacyTrackingDomains = []` — aucun domaine tiers contacté.
- `NSPrivacyCollectedDataTypes = []` — aucune donnée collectée.
- Une seule API à raison requise déclarée : `NSPrivacyAccessedAPICategoryUserDefaults` avec le motif `CA92.1` (accéder aux informations de la même application), correspondant au stockage local des préférences et des statistiques décrit ci-dessus.

## Enfants

Code Civique s'adresse à un public adulte préparant un examen administratif. L'application ne s'adresse pas aux enfants et n'en collecte volontairement aucune donnée — comme elle n'en collecte aucune de qui que ce soit.

## Modifications de cette politique

En cas d'évolution de la politique de confidentialité, la date « Dernière mise à jour » en haut de cette page sera modifiée. Si une mise à jour introduit un nouveau traitement de données, elle sera également signalée dans les notes de version de l'application.

## Contact

Pour toute question relative à la confidentialité ou à l'exercice de vos droits (accès, rectification, suppression — bien qu'aucune donnée ne quitte votre appareil), vous pouvez écrire à :

**Johan Delouche**
[deleuil.florian@gmail.com](mailto:deleuil.florian@gmail.com)
