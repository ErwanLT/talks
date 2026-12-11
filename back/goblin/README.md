# Apprivoisez le chaos dans Quarkus
## Résumé
Votre `@Fallback`, vous l'avez déjà vu se déclencher ? Pas dans un test avec un mock, mais en vrai, sous une vraie latence ?

Quarkus offre d'excellents mécanismes de résilience (`@Timeout`, `@Retry`, `@Fallback`, `@CircuitBreaker`), mais aucun moyen simple de **déclencher** les pannes qu'ils sont censés gérer. Résultat : une résilience déclarée, jamais prouvée.

**Quarkus Goblin** comble ce manque. Cette extension de Chaos Engineering injecte des pannes directement dans votre application en mode dev : latence, exceptions, statuts HTTP forcés, dépendances dégradées, réponses corrompues. Le tout piloté depuis la Dev UI, sans modifier une seule ligne de code et sans aucun artefact de chaos dans le build de production.

## Objectif
Dans ce talk, nous verrons comment **Quarkus Goblin** permet de vérifier, dès la boucle de développement, que vos mécanismes de résilience tiennent réellement : injecter une panne choisie, observer le comportement du système, comparer avec l'attendu et corriger. Avec en démonstration la preuve, en 5 minutes, qu'un `@Timeout` et son `@Fallback` fonctionnent.

## Plan
1. La question qui fâche : votre @Fallback, l’avez-vous déjà vu se déclencher ? 
2. Le chaos engineering 
   - Définition, avantages et limites 
   - Quatre temps : injecter, observer, comparer, corriger
3. Le trou dans la raquette de Quarkus : une résilience déclarée, jamais éprouvée en local 
4. Quarkus Goblin
   - La promesse : zéro ligne de code modifiée, zéro artefact de chaos en production
   - L’architecture : injection en entrée, sur la réponse et sur les appels sortants
   - L’arsenal : performance et stabilité, corruption et contrat
   - Les profils d’assaut : SLOW_FAILURE, INTERMITTENT, TIMEOUT…
   - Le contrôle du rayon d’action : pourcentage de requêtes, packages, annotations
5. La Dev UI : piloter, garder la trace des assauts et exporter un rapport
6. Démo : prouver en 5 minutes qu’un `@Timeout` tient 
7. Pour finir : un mécanisme de résilience se prouve, il ne se déclare pas

## Liens
- [Documentation](https://docs.quarkiverse.io/quarkus-goblin/dev)
- [GitHub](https://github.com/quarkiverse/quarkus-goblin)

## Références