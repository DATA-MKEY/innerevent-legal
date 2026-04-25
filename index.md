# Politique de confidentialité — Inner Event P2P

Dernière mise à jour : 25 avril 2026

## 1. Responsable du traitement

Inner Event P2P est édité par DataMKey. Pour toute question, contact : info@datamkey.com.

## 2. Philosophie

Inner Event P2P est une application peer-to-peer. Aucune donnée utilisateur n'est stockée sur des serveurs contrôlés par DataMKey. L'application fonctionne sans compte, sans inscription et sans collecte d'identifiants personnels.

## 3. Données traitées

### Données stockées localement sur votre appareil

- Phrase de récupération (seed BIP-39) : générée localement, stockée dans le keychain sécurisé du système (iOS Keychain / Android EncryptedSharedPreferences). Elle ne quitte jamais l'appareil.
- Identités cryptographiques dérivées : clés publiques et privées générées à partir de votre seed. Stockées localement dans une base Isar chiffrée.
- Événements, invitations, tickets et check-ins : stockés localement sur votre appareil.
- Photos prises pour le scan QR : aucune. La caméra est uniquement utilisée pour décoder les QR codes en temps réel ; aucune image n'est enregistrée ni transmise.

### Données transitant par les relays Nostr

L'application communique avec les autres utilisateurs via des relays Nostr (serveurs de transport publics). Les messages échangés sont :

- Chiffrés de bout en bout (NIP-04 / AES-256) avant émission
- Signés cryptographiquement (Schnorr) pour authentification
- Identifiés uniquement par votre clé publique cryptographique

Les relays ne peuvent ni lire le contenu des messages, ni vous identifier autrement que par votre clé publique. DataMKey n'opère aucun relay et n'a accès à aucune donnée transitant par ces relays.

## 4. Permissions demandées

- Caméra : nécessaire pour scanner les QR codes d'invitation et de check-in. Aucune capture n'est enregistrée.
- Internet : nécessaire pour la communication avec les relays Nostr.

## 5. Partage avec des tiers

Aucun. L'application n'intègre aucun SDK publicitaire, aucun outil d'analytics, aucun tracker tiers.

## 6. Conservation des données

Toutes les données sont stockées sur votre appareil. La désinstallation de l'application supprime intégralement vos données locales. Les messages chiffrés transitant par les relays Nostr sont conservés selon les politiques de chaque relay (généralement temporaire).

## 7. Vos droits

Étant donné que DataMKey ne stocke aucune de vos données :

- Droit d'accès : toutes vos données sont consultables directement dans l'application.
- Droit à l'effacement : la désinstallation supprime l'ensemble des données locales.
- Droit à la portabilité : votre seed BIP-39 vous permet de restaurer votre identité sur un autre appareil.

## 8. Sécurité

- Toutes les communications sont chiffrées de bout en bout (NIP-04 / AES-256-CBC).
- Les messages sont authentifiés par signature Schnorr.
- Les clés privées ne quittent jamais l'appareil.
- La seed est protégée par le keychain système.

## 9. Mineurs

L'application n'est pas destinée aux enfants de moins de 13 ans. Aucune donnée n'étant collectée par DataMKey, aucun traitement spécifique aux mineurs n'est effectué.

## 10. Modifications

Cette politique peut être mise à jour. La version en vigueur est celle publiée à l'URL ci-dessous, avec date de dernière mise à jour en haut du document.

## 11. Contact

DataMKey — info@datamkey.com
