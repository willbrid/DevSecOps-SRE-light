# Kubectl Explain Command

> Utiliser `kubectl explain` pour inspecter les types de ressources Kubernetes, leurs champs et leur schéma, directement depuis l'API server (notation pointée, listing récursif).

### À quoi ça sert

`kubectl explain` inspecte les types de ressources et leurs champs **depuis le terminal**, sans quitter la ligne de commande. Très utile quand on ne connaît pas le nom exact d'un champ, son type ou sa place dans le manifeste. Pour trouver le nom d'une ressource, son nom court ou sa version d'API, utiliser `kubectl api-resources`.

> Point clé : `kubectl explain` **lit le schéma OpenAPI exposé par ton API server** → la sortie reflète **ce que ta version de cluster supporte réellement**, pas une doc générique en ligne.

### Vue d'ensemble du workflow

1. Découvrir les ressources disponibles avec `kubectl api-resources`.
2. Utiliser le `NAME` ou le `SHORTNAMES` de cette liste avec `kubectl explain`.
3. Inspecter les champs de premier niveau (`spec`, `status`, `metadata`) ou descendre dans les champs imbriqués avec la **notation pointée**.
4. Utiliser `--recursive` pour lister **tous** les champs imbriqués.

### Découvrir les ressources

```bash
kubectl api-resources
```

Sortie (extrait) — noter les colonnes **SHORTNAMES**, **APIVERSION**, **NAMESPACED**, **KIND** :
```console
NAME                      SHORTNAMES   APIVERSION   NAMESPACED   KIND
configmaps                cm           v1           true         ConfigMap
deployments               deploy       apps/v1      true         Deployment
namespaces                ns           v1           false        Namespace
nodes                     no           v1           false        Node
resourcequotas            quota        v1           true         ResourceQuota
```

→ La colonne **NAMESPACED** indique si la ressource est namespacée (`true`) ou cluster-scoped (`false`).

### Référence rapide

| Commande | Ce qu'elle montre | Exemple |
| -------- | ----------------- | ------- |
| `kubectl api-resources` | Noms, noms courts et groupes d'API disponibles | `kubectl api-resources` |
| `kubectl explain <resource>` | Champs de premier niveau + types | `kubectl explain pods` |
| `kubectl explain <resource>.<field>` | Détail d'un champ précis (notation pointée) | `kubectl explain pods.spec` |
| `kubectl explain <resource> --recursive` | Tous les champs, imbriqués inclus | `kubectl explain pods --recursive` |

### Utilisation

**1. Champs de premier niveau** (types + descriptions courtes) :
```bash
kubectl explain pods
```
```console
KIND:       Pod
VERSION:    v1
FIELDS:
  apiVersion   <string>
  kind         <string>
  metadata     <ObjectMeta>
  spec         <PodSpec>
  status       <PodStatus>
```

**2. Descendre dans un champ** (notation pointée) :
```bash
kubectl explain pods.spec
# → FIELD: spec <PodSpec> + liste : activeDeadlineSeconds, affinity, automountServiceAccountToken…
```

On peut descendre plus profond : `kubectl explain pods.spec.containers`, `pods.spec.containers.resources`, etc.

**3. Tous les champs imbriqués** :
```bash
kubectl explain pods --recursive
# arborescence complète : metadata → labels, managedFields… ; spec → containers → name, image, ports → containerPort…
```

> **Deux limites importantes** :
> - `kubectl explain` montre ce que **l'API server expose** : si un champ manque ou diffère de la doc en ligne, vérifier le groupe/la version d'API via `kubectl api-resources` et la version du cluster.
> - Si le schéma d'un **CRD ne décrit pas** certains champs (ex. `x-kubernetes-preserve-unknown-fields`), `explain` **ne peut pas les détailler**. Les droits RBAC sur les objets n'entrent pas en jeu : le schéma est lisible par défaut par tout utilisateur authentifié.

### Mises à jour par rapport à la documentation officielle

Compléments utiles (concepts stables, non couverts par la leçon) :

- **OpenAPI v3 par défaut** : les versions récentes de kubectl s'appuient sur le schéma **OpenAPI v3** du cluster pour `explain` (descriptions plus riches et plus fidèles aux CRD). L'ancien format reste accessible avec `--output=plaintext-openapiv2`, qui est **déprécié**.
- **Cibler une version d'API** : `kubectl explain <resource> --api-version=<group/version>` permet d'inspecter une version précise (utile quand plusieurs versions coexistent, ex. `autoscaling/v2`).
- **Alternative orientée exemples** : `kubectl create <resource> --dry-run=client -o yaml` génère un squelette de manifeste réel — complémentaire d'`explain` pour démarrer vite à l'examen.
- **`kubectl api-versions`** : liste tous les couples `group/version` activés sur le cluster — complément d'`api-resources` quand on cherche la bonne `apiVersion` à mettre dans un manifeste.
- **CRD et `explain`** : depuis que les CRD publient un schéma structurel OpenAPI, `kubectl explain` fonctionne aussi sur les ressources custom (ex. `kubectl explain virtualservices`) — à condition que le schéma soit publié.
- **`-o`/jsonpath pour explorer autrement** : `kubectl get <resource> -o yaml` sur un objet existant complète `explain` en montrant des **valeurs réelles** plutôt que le schéma.

### À retenir

- `kubectl explain` = **documentation vivante du cluster** : elle reflète la version et les CRD de **ton** API server, pas une doc générique.
- Workflow type : `api-resources` (trouver nom/shortname/apiVersion) → `explain <resource>` → **notation pointée** pour descendre → `--recursive` pour tout voir.
- **Colonne NAMESPACED** d'`api-resources` = rappel rapide ressource namespacée vs cluster-scoped.
- Piège : un **CRD au schéma incomplet** → champs non détaillés.
- **Outil d'examen** : combiné à `--dry-run=client -o yaml`, c'est le duo gagnant pour écrire un manifeste sans erreur de champ.
- **Nouveautés vs leçon** : **OpenAPI v3** par défaut (`--output=plaintext-openapiv2` déprécié) ; `--api-version` pour cibler une version ; `kubectl api-versions` ; `explain` fonctionne sur les **CRD** publiant un schéma.

### Liens utiles

- Documentation kubectl officielle : https://kubernetes.io/docs/reference/kubectl/
- Conventions de l'API Kubernetes : https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md
- Référence de l'API Kubernetes (ajuster la version) : https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.37/
