# StychBot
A simple bot watching driving lesson available and notifying / registering on those lessons

# Robot de veille et de réservation conditionnelle de leçons de conduite

## Statut

Étude du MVP — développement non commencé.

## Objectif

Développer un service capable de surveiller les disponibilités
de leçons de conduite, selon une ville, un moniteur et des
critères horaires définis.

Le système doit détecter les nouveaux créneaux pertinents
et notifier l'utilisateur.

## Périmètre

### MVP 1 — Surveillance

- Récupération des disponibilités.
- Filtrage des créneaux.
- Détection des nouveautés et des modifications.
- Déduplication.
- Notifications.

### MVP 2 — Réservation conditionnelle

Réservation automatique uniquement après validation
du parcours, des droits applicables et des règles métier.

Désactivée par défaut.

## Principes de sécurité

- Ne jamais versionner de credentials ou de tokens.
- Ne pas commiter de cookies ou d'exports réseau sensibles.
- Anonymiser les données utilisées pour les tests.
- Respecter les droits et restrictions du compte.

## Documentation

La gestion du projet, le backlog et les décisions fonctionnelles
sont suivis dans Notion.

La documentation technique et les décisions d'architecture
sont conservées dans ce dépôt.

## État technique

- Langage : non décidé.
- Framework : non décidé.
- Méthode d'accès au planning : à étudier.
- Hébergement : non décidé.
