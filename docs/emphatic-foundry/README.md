# Emphatic DeepFoundry — cadrage d'architecture

Ce dossier transforme le fork DeepTutor en base de travail pour **Emphatic DeepFoundry** : une plateforme agentique de collecte, curation, graphe de connaissances, datasetisation, fine-tuning et exposition de modèles-outils spécialisés.

## Intention

DeepTutor apporte déjà une base utile : agents, RAG, knowledge base, recherche, génération d'idées, mémoire et interface. Emphatic DeepFoundry ajoute la couche industrielle qui manque pour produire des modèles spécialisés de manière traçable.

## Documents

1. [`00-cahier-des-charges.md`](./00-cahier-des-charges.md) — vision, périmètre, exigences, modules, critères d'acceptation.
2. [`01-architecture-technique.md`](./01-architecture-technique.md) — architecture cible, flux de données, contrats, intégration Gemma.
3. [`02-engineering-standards.md`](./02-engineering-standards.md) — standards de code, sécurité, tests, observabilité, qualité “space-grade”.
4. [`03-roadmap-backlog.md`](./03-roadmap-backlog.md) — phases, epics, backlog initial et jalons.
5. [`04-repo-private-checklist.md`](./04-repo-private-checklist.md) — actions pour passer le repo en privé ou créer un miroir privé.

## Scaffolding code

Un package minimal est ajouté dans [`deeptutor_foundry/`](../../deeptutor_foundry/) pour définir les contrats métiers de départ : sources, licences, concepts, datasets, adapters Gemma et runs de foundry.

Ce package est volontairement non intrusif : il ne modifie pas encore les workflows DeepTutor existants. Il sert de base stable pour ajouter les agents `DataScout`, `LegalGuard`, `ConceptMiner`, `CrossDomainMapper`, `DatasetBuilder`, `FineTuneFactory` et `Evaluator`.
