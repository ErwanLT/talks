# Apprivoisez le chaos dans Quarkus
## Résumé
Votre `@Fallback`, vous l'avez déjà vu se déclencher ? Pas dans un test avec un mock, mais en vrai, sous une vraie latence ?

Quarkus offre d'excellents mécanismes de résilience (`@Timeout`, `@Retry`, `@Fallback`, `@CircuitBreaker`), mais aucun moyen simple de **déclencher** les pannes qu'ils sont censés gérer. Résultat : une résilience déclarée, jamais prouvée.

**Quarkus Goblin** comble ce manque. Cette extension de Chaos Engineering injecte des pannes directement dans votre application en mode dev : latence, exceptions, statuts HTTP forcés, dépendances dégradées, réponses corrompues. Le tout piloté depuis la Dev UI, sans modifier une seule ligne de code et sans aucun artefact de chaos dans le build de production.

## Objectif
Dans ce talk, nous verrons comment **Quarkus Goblin** permet de vérifier, dès la boucle de développement, que vos mécanismes de résilience tiennent réellement : injecter une panne choisie, observer le comportement du système, comparer avec l'attendu et corriger. Avec en démonstration la preuve, en 5 minutes, qu'un `@Timeout` et son `@Fallback` fonctionnent.

## Liens
- [Documentation](https://docs.quarkiverse.io/quarkus-goblin/dev)
- [GitHub](https://github.com/quarkiverse/quarkus-goblin)

## Références