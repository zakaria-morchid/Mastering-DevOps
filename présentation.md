Je travaille sur la mise en place d'un processus de renouvellement des certificats Kubernetes. Ce processus vise à automatiser l'émission d'un nouveau certificat, à assurer son renouvellement périodique, son stockage dans Vault ainsi que sa mise en service au niveau des applications. Il prévoit également un mécanisme de rollback en cas d'incident.

Je travaille sur la mise en place d'un processus de renouvellement des certificats Kubernetes.

Ce processus vise à :

* Automatiser l'émission initiale des certificats.

* Assurer leur renouvellement périodique.

* Automatiser leur stockage dans Vault.

* Assurer la mise en service des nouveaux certificats au niveau des applications.

* Prévoir un mécanisme de rollback en cas d'incident.


Correction : Ajoute les parties communes aux deux stratégies.

### Comparatif des stratégies de mise en service des certificats

| Fonctionnalité                                      | Stratégie contrôlée | Stratégie automatisée |
| --------------------------------------------------- | ------------------- | --------------------- |
| Émission et renouvellement                          |                     |                       |
| Provisionnement initial de la ressource Certificate | ✅                   | ✅                     |
| Émission initiale du certificat                     | ✅                   | ✅                     |
| Renouvellement automatique du certificat            | ✅                   | ✅                     |
| Centralisation des certificats                      | ✅                   | ✅                     |
| Versionnement des certificats                       | ✅                   | ✅                     |
| Mise en service                                     |                     |                       |
| Mise en service contrôlée                           | ✅                   | ❌                     |
| Mise en service automatique                         | ❌                   | ✅                     |
| Sélection de la version cible                       | ✅                   | ❌                     |
| Création d'un changement DevOps                     | ✅                   | ❌                     |
| Envoi de notifications via METIS                    | ✅                   | ❌                     |
| Retour en arrière                                   |                     |                       |
| Possibilité de rollback                             | ✅                   | ✅                     |
| Rollback via un pipeline de déploiement             | ✅                   | ❌                     |
| Rollback directement dans le coffre-fort de secrets | ❌                   | ✅                     |

Les ❌ correspondent aux fonctionnalités non prévues dans la stratégie présentée. La sélection de la version cible est implicite dans la stratégie contrôlée.
| Fonctionnalité globale     | Fonctionnalité détaillée                | Stratégie contrôlée | Stratégie automatisée |
| -------------------------- | --------------------------------------- | ------------------- | --------------------- |
| Émission et renouvellement | Provisionnement initial                 | Oui                 | Oui                   |
|                            | Émission initiale du certificat         | Oui                 | Oui                   |
|                            | Renouvellement automatique              | Oui                 | Oui                   |
| Stockage                   | Centralisation des certificats          | Oui                 | Oui                   |
|                            | Versionnement des certificats           | Oui                 | Oui                   |
| Mise en service            | Activation contrôlée                    | Oui                 | Non                   |
|                            | Activation automatique                  | Non                 | Oui                   |
|                            | Sélection de la version cible           | Oui                 | Non                   |
| Gestion des changements    | Création d'un changement DevOps         | Oui                 | Non                   |
|                            | Envoi de notifications                  | Oui                 | Non                   |
| Retour en arrière          | Possibilité de rollback                 | Oui                 | Oui                   |
|                            | Rollback via un pipeline de déploiement | Oui                 | Non                   |
|                            | Rollback directement dans Vault         | Non                 | Oui                   |

