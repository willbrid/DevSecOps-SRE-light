# Taints and Tolerations

> Contrôler **quels Pods peuvent être planifiés sur quels nœuds** : les **taints** (sur les nœuds, ils repoussent) et les **tolerations** (sur les Pods, elles autorisent).

Les taints **repoussent** les Pods qui ne les tolèrent pas explicitement ; les tolerations signalent qu'un Pod **a le droit** d'être placé sur un nœud taché correspondant.

> **Ce n'est PAS un mécanisme de sécurité** : ce sont des **contrôles de scheduling**. Ils n'empêchent pas un Pod déjà présent d'accéder à quoi que ce soit.

**Résumé : les taints vont sur les nœuds ; les tolerations sur les Pods.**

### Scénario d'exemple

3 nœuds, Pods A/B/C/D. Sans taint, le scheduler équilibre les Pods. Si Node 1 est dédié à `app=blue`, on le **tache** pour que **seuls** les Pods qui tolèrent ce taint (ex. Pod D) puissent y être planifiés.

### Appliquer un taint

```bash
kubectl taint nodes <node> <key>=<value>:<effect>
kubectl taint nodes node1 app=blue:NoSchedule        # ajouter
kubectl taint nodes node1 app=blue:NoSchedule-       # retirer (hyphen final)
kubectl describe node <node> | grep Taint            # voir les taints
```

### Les 3 effets de taint

| Effet | Comportement | Cas d'usage |
| ----- | ------------ | ----------- |
| **`NoSchedule`** | Les Pods qui ne tolèrent pas le taint **ne sont pas planifiés** sur le nœud. | Dédier des nœuds à certaines charges. |
| **`PreferNoSchedule`** | Le scheduler **évite** d'y placer les Pods non tolérants, **sans garantie**. | Préférence souple de placement. |
| **`NoExecute`** | Les nouveaux Pods non tolérants ne sont pas planifiés **et** les Pods existants non tolérants sont **évincés**. `tolerationSeconds` peut retarder l'éviction. | Drainer/migrer les Pods après une contrainte opérationnelle. |

### Ajouter une toleration à un Pod

Déclarée sous `spec.tolerations`. Elle correspond à un taint si la **clé** et l'**effet** sont identiques, et si l'opérateur est `Exists`, ou `Equal` avec la même **valeur**. `Equal` est l'opérateur par défaut.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
spec:
  containers:
  - name: nginx-container
    image: nginx
  tolerations:
  - key: "app"
    operator: "Equal"
    value: "blue"
    effect: "NoSchedule"
```

> Une toleration **n'oblige pas** un Pod à aller sur un nœud précis : elle **autorise** seulement le placement sur un nœud qui le rejetterait sinon. Le scheduler applique toujours les **autres contraintes** (ressources, affinité, taints d'autres nœuds…).

### Comportement `NoExecute` (éviction)

Si Node 1 est taché `app=blue:NoExecute` et que seul Pod D a la toleration correspondante, les **autres Pods** de Node 1 (sans toleration) sont **évincés** après application du taint. Une toleration `NoExecute` peut inclure **`tolerationSeconds`** pour retarder l'éviction d'un délai donné.

### Taint du nœud control-plane

Avec kubeadm, les nœuds control-plane sont **tachés automatiquement** à l'initialisation pour empêcher les charges normales d'y être planifiées :

```bash
kubectl describe node controlplane | grep Taint
# Taints:  node-role.kubernetes.io/control-plane:NoSchedule
```

> On peut modifier/retirer ce taint, mais la bonne pratique est d'**éviter** de faire tourner des applications sur les nœuds control-plane (risque de contention de ressources sur le plan de contrôle).

### Mises à jour par rapport à la documentation officielle

- **Le taint `master` a disparu** : la clé historique `node-role.kubernetes.io/master` a été **dépréciée puis retirée** (nettoyage achevé en v1.25). Sur un cluster kubeadm récent, le taint du control-plane est `node-role.kubernetes.io/control-plane:NoSchedule`.
- **Operator `Exists`** : en plus de `Equal` (clé **et** valeur), il existe `operator: Exists` (la **clé** suffit, pas de `value`). Cas spécial : une toleration avec `operator: Exists` **sans `key` ni `effect`** **tolère TOUS les taints** — utile pour des DaemonSets système. Avec une clé mais sans `effect`, elle couvre tous les effets de cette clé.
- **Taints intégrés posés par Kubernetes** (le node controller les ajoute automatiquement selon l'état du nœud), tous à connaître pour l'examen : `node.kubernetes.io/not-ready`, `unreachable`, `memory-pressure`, `disk-pressure`, `pid-pressure`, `network-unavailable`, `unschedulable`. Les deux premiers sont en `NoExecute`.
- **Tolerations par défaut + `tolerationSeconds=300`** : Kubernetes ajoute automatiquement à chaque Pod des tolerations pour `not-ready` et `unreachable` avec `tolerationSeconds: 300` → d'où le fameux **délai de 5 minutes** avant éviction quand un nœud tombe (vu dans la leçon sur le Node Controller). On peut le réduire pour une bascule plus rapide.
- **`taint` ≠ `cordon`/`drain`** : `kubectl cordon` positionne `spec.unschedulable: true` sur le nœud, et le control plane ajoute alors le taint `node.kubernetes.io/unschedulable:NoSchedule` ; `kubectl drain` fait un cordon, puis évince les Pods via l'**API d'éviction** (en respectant les PodDisruptionBudgets).
- **À combiner, pas à confondre** : les taints/tolerations **repoussent** (côté nœud) ; `nodeSelector`/**node affinity** **attirent** (côté Pod). Pour *dédier* vraiment un nœud, on combine souvent les deux (taint pour exclure les autres + affinity pour y attirer les bons Pods).

### À retenir

- **Taint sur le nœud (repousse), toleration sur le Pod (autorise).** Ce n'est **pas** de la sécurité.
- **3 effets** : `NoSchedule` (bloque les nouveaux), `PreferNoSchedule` (évite, sans garantie), `NoExecute` (bloque **et évince** les existants).
- Une toleration **autorise** mais **ne force pas** le placement → combiner avec `nodeSelector`/affinity pour attirer.
- Ajouter/retirer : `kubectl taint nodes node1 key=value:NoSchedule` / même commande avec **`-`** final.
- `NoExecute` + **`tolerationSeconds`** = délai avant éviction.
- **Nouveautés vs leçon** : clé control-plane = `node-role.kubernetes.io/control-plane` (le `master` est retiré depuis 1.25) ; operator **`Exists`** (sans clé ni effet = tout tolérer) ; **taints intégrés** (`not-ready`, `unreachable`…) + **tolerations par défaut à 300 s** (le délai de 5 min) ; `cordon`/`drain` pour la maintenance des nœuds.

### Liens utiles

- Concepts Kubernetes (accueil) : https://kubernetes.io/docs/concepts
- Taints and Tolerations : https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/
- Référence `kubectl taint` : https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#taint
- Assigner des Pods aux nœuds (nodeSelector, affinity) : https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/
