# Namespaces

> Les namespaces Kubernetes : isolation et *scoping* des noms, découverte DNS inter-namespaces, patterns kubectl/manifestes, et quotas de ressources.

### L'analogie

Deux garçons s'appellent Mark. Pour les distinguer, on utilise le nom de famille : **Mark Smith** et **Mark Williams**, chacun vivant dans une maison différente. **Dans** une maison, le prénom « Mark » suffit (le contexte est clair) ; **depuis l'extérieur**, on utilise le nom complet.

En Kubernetes, un **namespace = une maison** : il fournit un **scope de noms**, un **regroupement isolé** de ressources, et ses propres **politiques et quotas**. Cette isolation est **logique** : sans NetworkPolicy, les Pods de namespaces différents peuvent communiquer. Les objets (Pods, Deployments, Services) sont créés **dans** un namespace. Sans précision, Kubernetes les place dans le namespace **`default`**.

### Namespaces intégrés

| Namespace | Rôle | Contenu typique |
| --------- | ---- | --------------- |
| `default` | Namespace par défaut pour les ressources utilisateur | Pods, Deployments, Services créés sans namespace explicite |
| `kube-system` | Composants système et add-ons du cluster | DNS, réseau, kube-proxy, controllers |
| `kube-public` | Namespace lisible par **tous** les clients, même non authentifiés (convention) | Infos du cluster visibles par tous (rarement utilisé) |
| `kube-node-lease` | Heartbeats des nœuds | Un objet **Lease** par nœud, renouvelé par le kubelet |

> Ne pas modifier/supprimer les ressources de `kube-system` sans en comprendre pleinement les conséquences → risque de **déstabiliser le cluster**.

### Pourquoi des namespaces ?

- **Scope de noms** : un même nom de ressource peut exister dans plusieurs namespaces (`db` dans `dev` **et** `db` dans `prod`).
- **Frontières de politiques** : RBAC, NetworkPolicies et ResourceQuota s'appliquent **par namespace**.
- **Multi-tenancy léger** : séparer équipes/environnements (dev, staging, prod) sur un cluster partagé, tout en isolant les ressources (un dev dans `dev` ne modifie pas `prod` par accident).

### DNS et découverte de services inter-namespaces

- **Même namespace** : un Pod joint un Service par son **nom court** (`db-service`).
- **Autre namespace** : préciser au moins le namespace (`db-service.dev`), ou utiliser le **FQDN** :
  ```text
  name.namespace.svc.cluster.local
  ```
  - `name` → nom du service ; `namespace` → namespace cible ; `svc` → c'est un Service ; `cluster.local` → domaine du cluster par défaut (peut varier).

```python
mysql.connect("db-service")                              # même namespace
mysql.connect("db-service.dev.svc.cluster.local")        # namespace "dev"
```

> À la création d'un Service, Kubernetes crée **automatiquement** les entrées DNS correspondantes.

### kubectl et namespaces

```bash
kubectl get pods                          # namespace courant (souvent default)
kubectl get pods -n kube-system           # namespace précis (--namespace)
kubectl get pods --all-namespaces         # tous les namespaces (-A)
```

**Créer dans un namespace** — soit via `metadata.namespace` dans le manifeste, soit via `--namespace` en CLI :
```bash
kubectl apply -f pod-definition.yml                   # namespace pris dans le manifeste
kubectl apply -f pod-definition.yml --namespace=dev   # si le manifeste ne précise pas de namespace
```
> Si le manifeste contient un `metadata.namespace` **différent** de `--namespace`, kubectl renvoie une **erreur** : l'option ne remplace pas la valeur du manifeste.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
  namespace: dev        # cible le namespace dev
  labels:
    app: myapp
    type: front-end
spec:
  containers:
  - name: nginx-container
    image: nginx
```

**Créer un namespace** :
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
```

```bash
kubectl create -f namespace-dev.yml
# ou
kubectl create namespace dev
```

**Changer le namespace par défaut du contexte** (pour éviter `-n` à chaque fois) :
```bash
kubectl config set-context $(kubectl config current-context) --namespace=dev
```

### Resource Quotas

Pour limiter la consommation d'un namespace, créer un **ResourceQuota** (nombre de Pods, CPU, mémoire…) :
```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute-quota
  namespace: dev
spec:
  hard:
    pods: "10"
    requests.cpu: "4"
    requests.memory: "5Gi"
    limits.cpu: "10"
    limits.memory: "10Gi"
```

→ Appliqué **par namespace**, il évite qu'une seule équipe épuise les ressources du cluster.

**Bonnes pratiques** : séparer les environnements/équipes par namespace ; combiner **ResourceQuota + LimitRange** contre les « noisy neighbors » ; garder les composants cluster dans `kube-system` ; ne pas stocker de secrets sensibles dans `kube-public`.

### Référence rapide

| Tâche | Commande |
| ----- | -------- |
| Pods du namespace courant | `kubectl get pods` |
| Pods d'un namespace | `kubectl get pods -n kube-system` |
| Tous les namespaces | `kubectl get pods --all-namespaces` |
| Créer un namespace | `kubectl create namespace dev` |
| Appliquer un manifeste (sans `metadata.namespace`) à un namespace | `kubectl apply -f resource.yaml --namespace=dev` |
| Namespace par défaut du contexte | `kubectl config set-context $(kubectl config current-context) --namespace=dev` |

### Mises à jour par rapport à la documentation officielle

- **Toutes les ressources ne sont pas « namespacées »** : les objets sont soit *namespaced* (Pods, Deployments, Services, Secrets…), soit *cluster-scoped* (Nodes, PersistentVolumes, StorageClasses, ClusterRoles… et les Namespaces eux-mêmes). Pour lister la distinction : `kubectl api-resources --namespaced=true` / `--namespaced=false`.
- **Label automatique sur les namespaces** : depuis Kubernetes 1.21, le control plane ajoute automatiquement le label immuable `kubernetes.io/metadata.name` (égal au nom du namespace) sur chaque Namespace. Très pratique pour cibler un namespace dans un `namespaceSelector` de NetworkPolicy, de webhook ou de PodAffinity.
- **`LimitRange` complète `ResourceQuota`** : le ResourceQuota plafonne le **total** du namespace ; le **LimitRange** fixe des valeurs **par Pod/conteneur** (requests/limits par défaut, min/max). Les deux sont souvent utilisés ensemble — une subtilité fréquente : si un ResourceQuota impose `requests/limits`, tout Pod sans ces valeurs est **rejeté**, sauf si un LimitRange fournit des valeurs par défaut.
- **Supprimer un namespace supprime tout son contenu** : `kubectl delete namespace dev` détruit en cascade toutes les ressources namespacées qu'il contient — opération irréversible.
- **Outillage pratique** : `kubens` (du projet kubectx) pour basculer de namespace plus vite que `kubectl config set-context`.
- **`-A`** est l'alias court et courant de `--all-namespaces`.

### À retenir

- **Namespace = scope de noms + isolation + politiques/quotas** ; sans précision → `default`.
- **4 namespaces initiaux** : `default`, `kube-system` (ne pas toucher), `kube-public`, `kube-node-lease`.
- **DNS** : nom court dans le même namespace, sinon FQDN `name.namespace.svc.cluster.local`.
- Cibler un namespace : `-n/--namespace` en CLI **ou** `metadata.namespace` dans le manifeste ; `-A` pour tous.
- **ResourceQuota** (total du namespace) + **LimitRange** (par conteneur) contre les « noisy neighbors ».
- **Nouveautés vs leçon** : distinction ressources *namespaced* vs *cluster-scoped* (`kubectl api-resources --namespaced`) ; label auto `kubernetes.io/metadata.name` (≥ 1.21) ; `delete namespace` supprime tout en cascade ; outil `kubens`.

### Liens utiles

- Namespaces (doc officielle) : https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/
- DNS pour Services et Pods : https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/
- ResourceQuota : https://kubernetes.io/docs/concepts/policy/resource-quotas/
