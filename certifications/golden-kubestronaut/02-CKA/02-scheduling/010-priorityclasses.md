# Priority Classes

> Les **PriorityClass** : assigner une priorité (entier) aux Pods pour que le scheduler préfère les plus importants et, si besoin, **évince** (préemption) des Pods moins prioritaires pour leur faire de la place.

### Principe

Kubernetes planifie les Pods selon leur **priorité**. Les composants système, bases de données ou services métier critiques doivent passer **avant** les charges secondaires (jobs de fond). Une PriorityClass associe un **entier** à une classe réutilisable.

> Les objets PriorityClass sont **cluster-scoped** (non namespacés) → référençables par des Pods de **n'importe quel namespace**.

Les PriorityClass intégrées existent déjà :
```bash
kubectl get priorityclass
# NAME                      VALUE        GLOBAL-DEFAULT   AGE   PREEMPTIONPOLICY
# system-cluster-critical   2000000000   false            8d    PreemptLowerPriority
# system-node-critical      2000001000   false            8d    PreemptLowerPriority
```

### Champs clés

| Champ | Rôle | Exemple |
| ----- | ---- | ------- |
| `apiVersion` | Groupe/version | `scheduling.k8s.io/v1` |
| `kind` | Type | `PriorityClass` |
| `metadata.name` | Nom utilisé par les Pods (`priorityClassName`) | `high-priority` |
| `value` | Priorité entière utilisée par le scheduler | `1000000000` |
| `description` | Description optionnelle | `"…mission critical pods"` |
| `globalDefault` | Si `true`, classe par défaut quand un Pod omet `priorityClassName` (**une seule** autorisée dans le cluster) | `true` |
| `preemptionPolicy` | `PreemptLowerPriority` (défaut) ou `Never` | `PreemptLowerPriority` |

### Créer et utiliser

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 1000000000
description: "Priority class for mission critical pods"
globalDefault: true
---
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
    - name: nginx
      image: nginx
  priorityClassName: high-priority
```

> Si un Pod omet `priorityClassName` **et** qu'aucune classe n'est `globalDefault: true`, sa priorité par défaut est **`0`**. Une **seule** classe peut être `globalDefault: true` (sinon création/màj rejetée).

### Priorité et préemption

- Le scheduler **trie** les Pods en attente par priorité et planifie les plus prioritaires d'abord.
- Si un Pod prioritaire en attente **ne peut pas** être planifié faute de ressources, le scheduler consulte sa **`preemptionPolicy`** :
  - **`PreemptLowerPriority`** (défaut) : peut **évincer** des Pods moins prioritaires pour libérer des ressources.
  - **`Never`** : n'évince personne ; reste dans la file jusqu'à ce que des ressources se libèrent.
- La préemption n'a lieu que si évincer un/des Pod(s) **rend réellement** le scheduling faisable ; le scheduler minimise le **coût** de l'éviction.

Exemple non-préemptif :
```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority-nonpreempt
value: 1000000000
preemptionPolicy: Never
```

**À considérer** : priorités élevées **avec parcimonie** et documentées (des priorités trop agressives → évictions fréquentes, instabilité) ; réserver les très grandes valeurs au **système** ; surveiller les **events d'éviction** (`kubectl get events`, métriques, logs).

### Mises à jour par rapport à la documentation officielle

- Un objet **PriorityClass** peut avoir n'importe quel entier 32 bits inférieur ou égal à 1 milliard ; la plage va donc de **-2147483648 à 1000000000** inclus, les nombres plus grands étant réservés aux PriorityClass intégrées des Pods système critiques. La constante interne est HighestUserDefinablePriority = 1000000000 ; les valeurs supérieures à 1 milliard sont réservées à l'usage système de Kubernetes. Donc l'API **rejette** une valeur utilisateur > 1 000 000 000.
- **Noms réservés** : le nom d'une PriorityClass doit être un nom de sous-domaine DNS valide et ne peut pas être préfixé par **system-** (ce préfixe est réservé aux classes système).
- **Les deux classes intégrées** : system-cluster-critical à 2000000000 et system-node-critical à 2000001000, destinées aux composants critiques du cluster et des nœuds. Leur valeur dépasse le plafond des classes utilisateur : un Pod d'une classe utilisateur ne peut donc pas préempter les leurs.
- **Limiter qui peut utiliser une classe** : comme une PriorityClass est cluster-scoped, un **ResourceQuota** avec un `scopeSelector` sur `PriorityClass` permet de limiter son usage par namespace — utile pour empêcher une équipe d'abuser d'une classe haute.
- **Préemption « best-effort » vis-à-vis des PodDisruptionBudget** : la doc officielle précise que le scheduler **respecte au mieux** les PDB lors de la préemption, mais les ignore si c'est le seul moyen de planifier le Pod prioritaire.
- **Terminaison gracieuse** : les Pods préemptés reçoivent leur **`terminationGracePeriodSeconds`** pour s'arrêter proprement (ce n'est pas un kill brutal).
- **`preemptionPolicy: Never`** = priorité **au scheduling** sans éviction : le Pod passe devant dans la file mais attend des ressources libres plutôt que d'en libérer.

### À retenir

- **PriorityClass = objet cluster-scoped** mappant un nom → un entier ; référencé par `priorityClassName` dans le Pod.
- **Plus la valeur est haute, plus la priorité est grande** ; sans classe et sans `globalDefault`, priorité = **0**.
- **Plafond utilisateur = 1 000 000 000** (pas 2^31−1) ; au-delà = **réservé au système** (`system-cluster-critical` = 2e9, `system-node-critical` ≈ 2e9) ; nom interdit en `system-`.
- **Préemption** : `PreemptLowerPriority` (défaut, évince les moins prioritaires) vs `Never` (attend sans évincer). Un seul `globalDefault: true` autorisé.
- La préemption n'a lieu que si elle **rend le scheduling possible**, minimise le coût, respecte au mieux les **PDB** et laisse la **grâce** de terminaison.
- **Contrôle d'usage** : un **ResourceQuota à scope PriorityClass** limite l'usage d'une classe par namespace.

### Liens utiles

- Concepts Kubernetes (accueil) : https://kubernetes.io/docs/concepts
- Scheduling & Eviction : https://kubernetes.io/docs/concepts/scheduling-eviction/
- Pod Priority and Preemption : https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/
- Référence API PriorityClass : https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.37/#priorityclass-v1-scheduling-k8s-io
