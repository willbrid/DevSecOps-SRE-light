# Manual Scheduling

> Planifier manuellement un Pod sur un nœud précis : en fixant `nodeName` à la création, ou en créant un objet `Binding` — ce que fait le scheduler sous le capot.

### Comment le scheduler fonctionne

Chaque Pod possède un champ **`nodeName`**, **non défini** par défaut dans le manifeste. Le scheduler :
1. **Surveille** les Pods sans `nodeName`,
2. **sélectionne** un nœud adapté,
3. **lie** le Pod au nœud via un objet **`Binding`** (v1 Binding) → le `nodeName` du Pod est renseigné et le Pod est planifié.

Deux façons de planifier **manuellement** :
- **Fixer `nodeName`** dans le manifeste à la création (le plus simple).
- **Créer un `Binding`** pour un Pod déjà existant (imite le scheduler).

### Option 1 — Fixer `nodeName` à la création

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  labels:
    name: nginx
spec:
  containers:
  - name: nginx
    image: nginx
    ports:
    - containerPort: 80
  nodeName: node02      # épingle le Pod sur node02
```

```bash
kubectl apply -f pod.yaml
# Pending → Running une fois lié au nœud
kubectl get pods -o wide   # colonne NODE = node02
```

> `nodeName` ne peut être défini **qu'à la création** : il est **immuable** et ne peut pas être modifié sur un Pod existant.

Deux méthodes pratiques pour planifier manuellement un Pod :

- Modifier le manifeste pour y inclure `nodeName`, puis recréer le Pod.
- Utiliser la commande `kubectl replace --force -f <fichier>`, qui supprime le Pod existant et en crée un nouveau à partir du manifeste.

### Option 2 — Créer un `Binding` pour un Pod existant

Si un Pod a été créé **sans** `nodeName`, on le lie en POSTant un objet `Binding` sur la sous-ressource `binding` du Pod (exactement ce que fait le scheduler) :

```json
{
  "apiVersion": "v1",
  "kind": "Binding",
  "metadata": { "name": "nginx" },
  "target": {
    "apiVersion": "v1",
    "kind": "Node",
    "name": "node02"
  }
}
```

Chemin de l'API : `/api/v1/namespaces/<namespace>/pods/<pod>/binding`

Méthode locale pratique avec `kubectl proxy` + `curl` :

```bash
kubectl proxy &
curl -X POST \
  -H "Content-Type: application/json" \
  --data-binary @binding.json \
  http://127.0.0.1:8001/api/v1/namespaces/default/pods/nginx/binding
```

> Créer un Binding manuellement exige la **permission RBAC** de créer la sous-ressource `binding` du Pod. Souvent limitée aux **comptes de contrôleurs** (ex. le scheduler) ; les utilisateurs ordinaires ne l'ont pas par défaut.

### Comportement sans scheduler

Sans scheduler qui surveille les Pods non planifiés, un Pod sans `nodeName` **reste en `Pending`** jusqu'à ce qu'il soit :
- lié manuellement (`nodeName` à la création ou `Binding`), ou
- pris en charge par un scheduler démarré/installé plus tard.

### Comparaison rapide

| Méthode | Quand l'utiliser | Notes |
| ------- | ---------------- | ----- |
| `nodeName` dans le manifeste | Tu contrôles la création et veux un placement direct | Immuable après création |
| Objet `Binding` | Le Pod existe déjà sans `nodeName` | POST sur `…/pods/<pod>/binding` + RBAC adéquat |

**Bonnes pratiques** : préférer les primitives de haut niveau (Deployments, DaemonSets, StatefulSets) + **nodeSelector, node affinity, taints/tolerations** pour un placement piloté par le scheduler. Le manual scheduling sert surtout aux **labs, au debug, ou à des cas de contrôle très spécifiques**.

### Mises à jour par rapport à la documentation officielle

- **`nodeName` court-circuite le scheduler** : aucun filtrage n'a lieu avant l'assignation, et un taint `NoSchedule` est ignoré. Le **kubelet** du nœud fait ensuite ses propres vérifications : le Pod **échoue** si le nœud manque de CPU/mémoire (`OutOfcpu`/`OutOfmemory`) ou ne satisfait pas son `nodeSelector`/sa node affinity requise, et il est rejeté si un taint **`NoExecute`** n'est pas toléré. Avec le scheduler, le Pod resterait simplement `Pending`. Si le nœud nommé n'existe pas, le Pod ne tourne pas.
- **`nodeName` est incompatible avec les scheduling gates** : la fonctionnalité **Pod Scheduling Readiness** (`spec.schedulingGates`, GA en v1.30) permet de retenir un Pod « non prêt à planifier » ; l'API **rejette** un Pod créé avec à la fois `nodeName` et des `schedulingGates`.
- **Alternative moderne à l'épinglage dur** : plutôt que `nodeName`, préférer **`nodeSelector`** (simple) ou **`nodeAffinity`** (`requiredDuringSchedulingIgnoredDuringExecution` pour un placement strict mais toujours validé par le scheduler). On garde les vérifications de ressources/taints tout en contraignant le nœud.
- **Plusieurs schedulers** : on peut faire tourner un scheduler personnalisé en parallèle et cibler un Pod avec `spec.schedulerName` — intermédiaire entre « tout automatique » et « binding manuel ».
- **Débogage** : `kubectl get pod <nom> -o wide` (colonne NODE) et surtout `kubectl describe pod <nom>` (section **Events** → messages du scheduler comme `FailedScheduling` avec la raison : ressources, taints, affinité non satisfaite).

### À retenir

- Le scheduler = surveille les Pods **sans `nodeName`** → choisit un nœud → crée un **`Binding`** qui renseigne `nodeName`.
- **2 méthodes manuelles** : `nodeName` au manifeste (simple, **immuable**) ou **`Binding`** POSTé sur `…/pods/<pod>/binding` (pour un Pod existant, **RBAC requis**).
- **Sans scheduler**, un Pod sans `nodeName` reste bloqué en **`Pending`**.
- **Piège clé** : `nodeName` **contourne le scheduler** (ressources, taints `NoSchedule`, affinité) → le kubelet peut rejeter le Pod ; préférer `nodeSelector`/`nodeAffinity` qui gardent ces contrôles.
- En prod, utiliser les primitives de haut niveau + mécanismes de placement du scheduler ; le binding manuel reste un outil de lab/debug.
- **Diagnostic** : `kubectl describe pod` → Events `FailedScheduling`.

### Liens utiles

- Vue d'ensemble du kube-scheduler : https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/
- Assigner des Pods aux nœuds (nodeSelector, affinity) : https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/
- Référence d'API — Binding : https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.37/#binding-v1-core
- Documentation `kubectl proxy` : https://kubernetes.io/docs/tasks/access-application-cluster/access-cluster/#enabling-unauthenticated-access-to-the-kubernetes-api
