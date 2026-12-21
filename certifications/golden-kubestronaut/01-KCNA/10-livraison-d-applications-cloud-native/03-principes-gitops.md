# Principes GitOps

**le besoin d'une gouvernance**

Quand une nouvelle technologie émerge, des débats sur sa **gouvernance** et ses **principes fondamentaux** sont inévitables. Un **organe de gouvernance dédié** aide à définir des standards et garantit un développement **impartial et communautaire (community-driven)**.

**Exemple** : Kubernetes est guidé par la **CNCF (Cloud Native Computing Foundation)**, qui maintient son éthos **vendor-neutral** et communautaire.

### L'OpenGitOps project et la GitOps Working Group

Pour assurer **clarté et cohérence** dans les pratiques GitOps, la CNCF a formé la **GitOps Working Group**, sous son **App Delivery Special Interest Group (SIG)** (devenu **TAG App Delivery**). Ce groupe vise à :
- définir une compréhension **vendor-neutral** de GitOps ;
- établir un **langage commun** pour la communauté.

> Vendor = fournisseur, éditeur, acteur proposant un produit ou service.
> Vendor-neutral = qui ne privilégie ni ne dépend d'un fournisseur particulier.

La GitOps Working Group a lancé le **projet OpenGitOps**, unissant experts et parties prenantes pour **standardiser les bonnes pratiques**. Ce projet est une étape fondatrice favorisant la **collaboration et l'interopérabilité** entre la communauté open source, les fournisseurs (vendors) et les organisations utilisatrices (end-users).

### Les 4 principes fondamentaux de GitOps

Après de nombreuses discussions, le projet OpenGitOps a défini GitOps via **quatre principes fondamentaux** :

#### 1. Le système entier doit être défini de manière déclarative

Tout le système doit être décrit de façon **déclarative**. Dans Kubernetes, l'**état désiré** est spécifié via des **fichiers YAML** plutôt que par des commandes manuelles. Ces YAML décrivent les réglages essentiels : **images de conteneurs, nombre de replicas, types de service** et autres configurations → ils décrivent **directement l'état voulu** du système.

#### 2. L'état désiré est versionné et immuable (Versioned and Immutable)

Après avoir commité la configuration désirée (fichier YAML) dans **Git**, elle devient **versionnée**, permettant :
- le **suivi des changements** dans le temps ;
- le **retour facile** à des versions antérieures.

> **Point important** : une fois appliqué au cluster, le YAML est traité comme **immuable** ; les mises à jour se font en **créant une nouvelle version**, pas en modifiant l'actuelle.

#### 3. L'état désiré est tiré automatiquement (Pulled Automatically)

Des agents logiciels comme **Flux** ou **Argo CD** surveillent en continu le dépôt Git et **tirent (pull)** eux-mêmes l'état désiré. Quand des changements approuvés sont poussés, ces outils **détectent** la nouvelle config et l'**appliquent automatiquement** au cluster.
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.27
```
→ Cette automatisation **minimise l'intervention manuelle**, accélère les déploiements, améliore la fiabilité et réduit les erreurs.

#### 4. Réconciliation continue (Continuously Reconciled)

Même **après le déploiement**, les outils GitOps **surveillent constamment** le cluster pour garantir que son **état réel correspond à l'état désiré** défini dans Git. En cas de **divergence** (ex. si le nombre de replicas est changé manuellement), l'outil GitOps prend **rapidement des mesures correctives** pour restaurer la configuration voulue.

### Récapitulatif des 4 principes

| # | Principe | Idée clé |
|---|----------|----------|
| **1** | **Déclaratif** | Le système entier décrit via YAML (état désiré, pas de commandes manuelles) |
| **2** | **Versionné et immuable** | Git = source de vérité ; état **immuable**, mises à jour = nouvelles versions |
| **3** | **Tiré automatiquement** | Des agents (Flux/Argo CD) tirent et appliquent automatiquement les changements approuvés |
| **4** | **Réconciliation continue** | Surveillance permanente + **correction automatique** des divergences |

### Mises à jour par rapport à la documentation officielle

- Les intitulés officiels **OpenGitOps v1.0.0** sont : **Declarative**, **Versioned and Immutable**, **Pulled Automatically**, **Continuously Reconciled**. Les titres des principes 2, 3 et 4 ont été alignés sur ces intitulés.
- Le 3ᵉ principe insiste sur le **pull** : ce sont des **agents logiciels** qui tirent l'état désiré depuis la source, pas un système externe qui le pousse.
- Les **SIG** de la CNCF sont devenus des **TAG** (Technical Advisory Groups) en 2021 (TAG App Delivery), et la CNCF a réorganisé ses TAG depuis. Les principes OpenGitOps restent la référence.
- L'exemple de Deployment est complété avec `selector` (champ **obligatoire** en `apps/v1`) et une `image`. L'exemple d'origine était invalide.

### À retenir

- La **CNCF** a créé la **GitOps Working Group** (sous l'App Delivery SIG) et le projet **OpenGitOps** pour standardiser GitOps de façon **vendor-neutral**.
- **4 principes fondamentaux** de GitOps :
  1. **Déclaratif** : tout le système décrit en YAML (état désiré) ;
  2. **Versionné et immuable** : Git = source de vérité, état **immuable** (nouvelles versions) ;
  3. **Tiré automatiquement** : des agents (Flux, Argo CD) tirent et appliquent les changements approuvés ;
  4. **Réconciliation continue** : surveillance permanente + **correction auto** des divergences.
- Ces principes assurent un **état cohérent et fiable**, une **efficacité opérationnelle** accrue et l'**intégrité** du système.

### Liens utiles

- Projet OpenGitOps : https://opengitops.dev/
