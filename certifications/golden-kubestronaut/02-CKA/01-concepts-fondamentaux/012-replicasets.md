# ReplicaSets

> Concepts de ReplicationController et ReplicaSet : comment un ReplicaSet gère des pods via **labels** et **selectors**, et comment créer, inspecter et scaler des workloads répliqués.

### Pourquoi la réplication ?

Les **controllers** sont les processus du control-plane qui observent en continu l'état du cluster et agissent pour **converger vers l'état désiré**.

La réplication est essentielle car :
- Un **pod unique = point de défaillance unique** : s'il crashe, les utilisateurs perdent l'accès.
- Plusieurs **réplicas** assurent la **haute disponibilité** : si un pod tombe, les autres continuent de servir.
- La réplication permet la **répartition de charge** entre pods **et entre nœuds**, donc le passage à l'échelle selon la demande.

Principe : on part d'un pod, on en ajoute quand la charge monte ; si un nœud manque de ressources, Kubernetes planifie les pods **sur d'autres nœuds**.

### ReplicationController vs ReplicaSet

- **ReplicationController** = ancien objet (`apiVersion: v1`).
- **ReplicaSet** = successeur **moderne et recommandé** (`apiVersion: apps/v1`).
- Les deux garantissent un **nombre voulu de réplicas**, mais le ReplicaSet offre une **sélection par labels plus riche** et **exige un `selector` explicite**.

### ReplicationController (exemple)

Sections standard + `spec.replicas` + `spec.template` (le pod modèle) :
```yaml
apiVersion: v1
kind: ReplicationController
metadata:
  name: myapp-rc
  labels:
    app: myapp
    type: front-end
spec:
  replicas: 3
  template:
    metadata:
      name: myapp-pod
      labels:
        app: myapp
        type: front-end
    spec:
      containers:
      - name: nginx-container
        image: nginx
```

```bash
kubectl create -f rc-definition.yaml
kubectl get replicationcontroller   # DESIRED / CURRENT / READY
kubectl get pods                    # pods préfixés : myapp-rc-xxxxx
```

→ Le **préfixe** du nom de pod (`myapp-rc-…`) indique quel controller les gère.

### ReplicaSet

Différences clés : `apiVersion: apps/v1`, `kind: ReplicaSet`, et surtout un **`spec.selector`** obligatoire.
```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: myapp-replicaset
  labels:
    app: myapp
    type: front-end
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
      type: front-end
  template:
    metadata:
      name: myapp-pod
      labels:
        app: myapp
        type: front-end
    spec:
      containers:
      - name: nginx-container
        image: nginx
```

```bash
kubectl create -f replicaset-definition.yaml
kubectl get replicaset
kubectl get pods
```

> Même si le ReplicaSet doit **adopter des pods existants**, `spec.template` reste **obligatoire** → il sert à recréer des remplaçants si un pod tombe plus tard.

### Labels et Selectors

- Les **labels** = paires clé/valeur attachées aux objets, pour le **regroupement** et la **sélection**.
- Le ReplicaSet utilise **`spec.selector.matchLabels`** pour choisir et gérer les pods.
- Si des pods correspondant au selector **existent déjà** à la création, et n'appartiennent à **aucun autre controller**, le ReplicaSet les **adopte** et ne crée que les pods manquants (ou supprime l'excédent). Si un pod adopté disparaît ensuite, un remplaçant est créé via `spec.template`.

> **Erreur fréquente** : si `spec.selector` ne correspond **pas** aux labels de `spec.template.metadata.labels`, l'API **rejette** le ReplicaSet. Le template peut porter des labels **supplémentaires**, mais doit satisfaire tout le selector.

### Scaler un ReplicaSet

Trois approches :

1. **Éditer** le manifeste (`spec.replicas: 6`) puis `kubectl replace -f` :
```bash
kubectl replace -f replicaset-definition.yaml
```

2. **Scaler via le fichier** (ne met pas à jour le YAML local) :
```bash
kubectl scale --replicas=6 -f replicaset-definition.yaml
```

3. **Scaler par nom** :
```bash
kubectl scale --replicas=6 replicaset/myapp-replicaset
```
> `kubectl scale` modifie l'objet **vivant** dans le cluster mais **pas** le fichier YAML local → risque de désynchronisation.

Pour un scaling **automatique** basé sur des métriques → **Horizontal Pod Autoscaler (HPA)**.

### Référence rapide des commandes

| Action | Commande |
| ------ | -------- |
| Créer depuis un fichier | `kubectl create -f replicaset-definition.yaml` |
| Lister les ReplicaSets | `kubectl get replicaset` |
| Supprimer un ReplicaSet | `kubectl delete replicaset myapp-replicaset` |
| Remplacer/mettre à jour depuis un fichier | `kubectl replace -f replicaset-definition.yaml` |
| Scaler (via fichier) | `kubectl scale --replicas=6 -f replicaset-definition.yaml` |
| Scaler (par nom) | `kubectl scale --replicas=6 replicaset/myapp-replicaset` |

### Mises à jour par rapport à la documentation officielle

- **ReplicationController : toujours disponible, mais déconseillé**. Il n'est ni supprimé ni formellement déprécié dans l'API `v1`, mais la documentation officielle indique qu'un **Deployment qui pilote un ReplicaSet** est désormais la méthode recommandée pour la réplication.
- **Ne pas créer de ReplicaSet directement** : la documentation recommande d'utiliser un **Deployment**, qui gère les ReplicaSets à votre place et ajoute les rolling updates et les rollbacks. Un ReplicaSet seul ne met **pas à jour** les Pods existants si l'on change `spec.template`.
- **Sélecteurs ensemblistes** : la « sélection plus riche » du ReplicaSet correspond à **`matchExpressions`** (opérateurs `In`, `NotIn`, `Exists`, `DoesNotExist`), en plus de `matchLabels`.
- **`spec.selector` est immuable** en `apps/v1` : on ne peut plus le modifier après création.
- **Ordre de suppression lors d'un scale-down** : le contrôleur supprime d'abord les Pods en attente ou non prêts. L'annotation **`controller.kubernetes.io/pod-deletion-cost`** permet d'influencer ce choix.
- **Adoption** : un Pod adopté reçoit une **`ownerReference`** vers le ReplicaSet (visible avec `kubectl get pod -o yaml`).
- **HPA** : utiliser l'API **`autoscaling/v2`** (les versions `v2beta1`/`v2beta2` ont été supprimées). Pour le CPU et la mémoire, l'HPA nécessite l'API de métriques, généralement fournie par **metrics-server**. Commande rapide : `kubectl autoscale rs myapp-replicaset --min=3 --max=10 --cpu=80%` (`--cpu-percent` est déprécié ; avec un kubectl plus ancien qui ne connaît pas `--cpu`, utiliser `--cpu-percent=80`).

### À retenir

- **RC et ReplicaSet** garantissent tous deux un **nombre désiré de réplicas** ; le **ReplicaSet (`apps/v1`)** est le choix moderne et **exige un `selector`**.
- **Règle d'or** : `spec.selector.matchLabels` **doit** correspondre à `spec.template.metadata.labels` (sinon : rejet par l'API).
- `spec.template` est **toujours requis**, même en cas d'adoption de pods existants (pour recréer les remplaçants).
- L'**adoption** de pods existants par le selector est à double tranchant : choisir les labels **intentionnellement** pour éviter une adoption accidentelle.
- **Différence RC → RS** : `v1`/`ReplicationController` **sans** selector obligatoire → `apps/v1`/`ReplicaSet` **avec** selector obligatoire et sélection plus riche.
- **Scaling** : `kubectl scale` agit sur le cluster mais **pas** sur le YAML local → préférer éditer + `replace` pour rester synchronisé ; **HPA** pour l'automatique.
- Le **préfixe du nom de pod** révèle le controller qui le gère (`myapp-rc-…`, `myapp-replicaset-…`).

### Liens utiles

- Controllers (concepts Kubernetes) : https://kubernetes.io/docs/concepts/architecture/controller/
- Labels et Selectors : https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/
- Horizontal Pod Autoscaler (HPA) : https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/
