# Orchestration des conteneurs

Après avoir maîtrisé les fondamentaux des conteneurs et de Docker, cette section explique comment **déployer des applications conteneurisées en production**. Trois questions essentielles se posent :
- Comment exécuter l'application en environnement de production ?
- Comment gérer les services dépendants (bases de données, systèmes de messagerie, composants backend) ?
- Comment adapter l'échelle (scaling) selon la demande, à la hausse comme à la baisse ?

### Qu'est-ce que l'orchestration ?

Une **plateforme d'orchestration** est nécessaire pour gérer la connectivité entre conteneurs et ajuster dynamiquement les services selon la charge. Ce processus s'appelle l'**orchestration de conteneurs**.

### Les outils d'orchestration

Trois solutions principales existent :

| Outil | Caractéristiques |
|-------|------------------|
| **Docker Swarm** | Configuration simple, mais fonctionnalités limitées pour les applications complexes. |
| **Apache Mesos** | Puissant, mais difficile à configurer au départ. |
| **Kubernetes** | Configuration initiale plus exigeante, mais offre une personnalisation étendue, supporte les architectures complexes et est intégré aux principaux clouds publics (GCP, Azure, AWS). Très populaire sur GitHub. |

### Les avantages de l'orchestration

- **Haute disponibilité** : réduction des interruptions grâce à plusieurs instances réparties sur différents nœuds.
- **Répartition de charge (Load Balancing)** : distribution équilibrée du trafic entre les conteneurs.
- **Scalabilité** : déploiement fluide d'instances supplémentaires selon la demande.
- **Flexibilité** : adaptation des services et des nœuds sous-jacents sans interruption.
- **Simplicité** : gestion via des fichiers de configuration déclaratifs.

### Kubernetes

Kubernetes permet de gérer et déployer des **centaines, voire des milliers de conteneurs** dans un environnement en cluster.

### Mises à jour par rapport à la documentation officielle

- **Apache Mesos** : le projet a été déplacé dans l'**Apache Attic** (projets retirés) et n'est plus développé activement ; Marathon/DC/OS sont également arrêtés. Il ne faut plus le considérer comme une alternative actuelle à Kubernetes, même s'il apparaît encore dans les comparaisons historiques.
- **Docker Swarm** : toujours disponible (mode Swarm intégré à Docker Engine, maintenu par Mirantis), mais son écosystème est bien plus restreint que celui de Kubernetes. **HashiCorp Nomad** est une autre alternative encore active.
- **Kubernetes aujourd'hui** : projet **gradué de la CNCF** (le premier, en 2018). Il est proposé en service managé par tous les grands clouds (GKE, AKS, EKS…) et maintient **3 versions mineures** en parallèle (1.36, 1.37 et 1.38 en décembre 2026).
- **Limites de scalabilité** (documentation « Considerations for large clusters ») : un cluster Kubernetes est testé jusqu'à **5 000 nœuds**, **150 000 Pods** au total, **110 Pods par nœud** et **300 000 conteneurs**.
