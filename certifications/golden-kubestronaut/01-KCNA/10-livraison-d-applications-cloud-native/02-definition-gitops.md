# Définition GitOps

**GitOps** est une approche innovante de gestion des environnements Kubernetes utilisant les **dépôts Git comme source unique de vérité (single source of truth)** pour l'**infrastructure as code**. Cette méthode :
- **suit et versionne** chaque changement ;
- **automatise la synchronisation** entre le dépôt de code et les clusters Kubernetes live.

### Le problème sans GitOps (exemple concret)

**Scénario** : une équipe gère un site e-commerce avec des objets Kubernetes (Deployments, Services, ConfigMaps).

Un jour :
- Un membre modifie **directement dans l'environnement live** le ConfigMap des **couleurs de branding** (pour une campagne marketing), sans coordination ;
- Simultanément, un autre membre met à jour le Deployment du service **Checkout** vers une nouvelle version.

**Résultat : un conflit** → les couleurs de branding du checkout ne correspondent plus au design du site, le service mis à jour peine à fonctionner avec les anciens réglages. Les clients rencontrent des problèmes et l'équipe perd du temps à déboguer.

### La solution GitOps

Avec GitOps, les membres gèrent les objets Kubernetes en **committant les changements dans un dépôt Git central**. Quand un changement est commité, un **outil GitOps** (comme **Flux** ou **Argo CD**) **récupère automatiquement (pull)** les mises à jour et les déploie dans l'environnement live.

**Le workflow GitOps** :
1. Pour modifier les couleurs, on modifie le ConfigMap **dans le dépôt Git** et on crée une **pull request (PR)** ;
2. La PR **notifie l'équipe pour approbation** avant le merge ;
3. Une fois **approuvée**, l'outil GitOps **synchronise** les changements vers le cluster.

Dans l'exemple : le membre modifiant le checkout crée aussi une PR, mais l'équipe, **voyant le changement de branding**, décide de **retarder le merge** du checkout jusqu'à la fin de la campagne → cohérence préservée, perturbation client minimisée.

> GitOps exploite Git pour garantir **reproductibilité, traçabilité et automatisation**.

### Comment GitOps fonctionne

GitOps traite le **dépôt Git comme la source de vérité faisant autorité** :
- Tous les changements étant **versionnés dans Git**, il est simple de **revoir, suivre et annuler** les modifications ;
- Les outils GitOps **surveillent toute divergence** entre l'état défini dans Git et l'état réel du cluster ;
- En cas de **divergence (discrepancy)**, les **reconcilers** Kubernetes peuvent **automatiquement mettre à jour ou rollback** l'état du cluster selon les spécifications définies.

→ En automatisant les mises à jour via le **continuous delivery**, GitOps permet des déploiements **efficaces et précis**.

### Les principaux outils GitOps

#### Flux (Flux CD)

- Outil **Kubernetes-native** qui synchronise en continu l'état de Kubernetes avec les fichiers de config d'un dépôt Git ;
- Créé par **Weaveworks** (société fermée en 2024), désormais **projet CNCF graduated** maintenu par la communauté ;
- Utilise un **modèle pull-based** ;
- Architecture modulaire (**GitOps Toolkit** : source-controller, kustomize-controller, helm-controller…) : **Flux v2** gère **plusieurs dépôts** (Git, OCI, Helm), le **multi-tenancy** et plusieurs namespaces/clusters.
- **Historique** : la limite « un seul dépôt Git / un seul namespace par installation » concernait **Flux v1**, aujourd'hui **archivé** (fin de vie en 2022).

#### Argo CD

- Outil GitOps **déclaratif** conçu spécifiquement pour Kubernetes ;
- Une seule installation peut surveiller **plusieurs dépôts Git** et déployer vers **plusieurs namespaces et clusters** ; propose une **web UI** riche ;
- Développé initialement chez **Intuit**, désormais projet **CNCF graduated** (2022) ;
- Application **Kubernetes-native** en **modèle pull-based**.

#### Jenkins X

- Se concentre sur GitOps pour Kubernetes en couvrant le **processus CI/CD complet** ;
- Combine plusieurs outils open-source ;
- Configuration et opération **plus complexes** que Flux et Argo CD.

### Comparaison Flux vs Argo CD

| Aspect | **Flux** | **Argo CD** |
|--------|----------|-------------|
| Dépôts surveillés | **Plusieurs** (Flux v2 ; un seul en Flux v1, archivé) | **Plusieurs** |
| Déploiement | Plusieurs namespaces/clusters | **Plusieurs namespaces/clusters** |
| Modèle | Pull-based | Pull-based |
| Origine | Weaveworks (CNCF graduated) | Intuit (CNCF graduated) |
| Interface | CLI + CRD (UI via outils tiers) | **Web UI intégrée** + CLI + CRD |


GitOps révolutionne la gestion d'infrastructure en utilisant **Git comme source de vérité centralisée et fiable**. Tous les changements sont **suivis, versionnés et audités**. En synchronisant et déployant automatiquement, GitOps aide à maintenir la **cohérence**, réduire les **erreurs manuelles** et rationaliser le **continuous delivery**.

### Mises à jour par rapport à la documentation officielle

- La limite « un seul dépôt Git / un seul cluster et namespace » concernait **Flux v1**, **archivé** depuis 2022. **Flux v2** (GitOps Toolkit) gère plusieurs sources (Git, OCI, buckets, Helm), le **multi-tenancy** et le multi-cluster. Le texte et le tableau comparatif ont été corrigés.
- **Weaveworks**, la société qui a créé Flux, a **fermé en 2024** ; Flux reste un projet **CNCF graduated** maintenu par la communauté.
- **Argo CD** est **CNCF graduated** depuis **décembre 2022** et en est à la série **3.x** ; il gère plusieurs clusters et propose une web UI.
- **Jenkins X** existe toujours (projet de la CD Foundation), mais il est bien moins adopté que Flux et Argo CD.

### À retenir

- **GitOps** = gérer Kubernetes via un **dépôt Git comme source unique de vérité** (infrastructure as code), avec synchronisation automatique vers les clusters.
- **Workflow** : commit → **PR** → revue/approbation → l'outil GitOps **pull** et déploie ; évite les changements manuels non coordonnés (source de conflits).
- Les outils GitOps **surveillent les divergences** entre Git et le cluster, et **reconcilent** (mise à jour ou rollback automatique).
- **3 outils clés** : **Flux** (Kubernetes-native, modulaire, multi-dépôts en v2, CNCF graduated), **Argo CD** (déclaratif, multi-dépôts/multi-clusters, web UI, CNCF graduated), **Jenkins X** (CI/CD complet, plus complexe).
- Bénéfices : **reproductibilité, traçabilité, automatisation, rollbacks faciles**, cohérence et audit.

### Liens utiles

- Documentation officielle Kubernetes : https://kubernetes.io/docs/
- Docker Hub : https://hub.docker.com/
