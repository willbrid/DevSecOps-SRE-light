# Node Selectors

> Le `nodeSelector` : le moyen **le plus simple** de contraindre où un Pod est planifié, en le liant à des nœuds portant des **labels** précis.

### Le scénario

Cluster de 3 nœuds : 2 petits + 1 gros (plus de CPU/mémoire/I/O). Pour une charge lourde (ex. traitement batch), on veut que ces Pods tournent **uniquement sur le gros nœud**, sans entrer en concurrence avec les charges légères.

**Problème** : par défaut, le scheduler peut placer n'importe quel Pod sur n'importe quel nœud satisfaisant les ressources → un Pod lourd peut atterrir sur un petit nœud et dégrader les performances.

→ Le `nodeSelector` fournit un mécanisme **déclaratif** pour exiger qu'un Pod ne soit planifié que sur des nœuds ayant des labels spécifiques.

### Comment ça marche

1. **Étiqueter** les nœuds avec des paires clé/valeur décrivant leurs attributs (ex. `size=large`).
2. Ajouter un **`nodeSelector`** au `spec` du Pod référençant ces clés/valeurs.
3. Le scheduler **matche** le `nodeSelector` du Pod avec les labels des nœuds et ne place le Pod que sur ceux qui satisfont **tous** les labels requis.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
spec:
  containers:
    - name: data-processor
      image: data-processor
  nodeSelector:
    size: large
```

**Étiqueter le nœud AVANT de créer le Pod** :
```bash
kubectl label nodes node01 size=large
kubectl get nodes --show-labels          # vérifier
kubectl create -f pod-definition.yaml
```

→ Le scheduler place le Pod sur `node01` (ou tout nœud portant `size=large`).

> `nodeSelector` fait un **matching exact clé/valeur**. Clés et valeurs **sensibles à la casse** ; **toutes** les paires listées doivent matcher pour que le scheduling ait lieu.

### Limites

- Supporte **uniquement l'égalité** (match exact `key=value`).
- **Pas de OR logique ni de négation** (impossible d'exprimer « large OU medium » ou « pas small »).
- **Pas de notion requis vs préféré** : tout ce qui est sous `nodeSelector` est **requis**.

Pour des règles complexes, utiliser :
- **Node affinity** (opérateurs, requis **vs** préféré).
- **Pod affinity / anti-affinity** (scheduling selon la présence/position d'autres Pods).

### nodeSelector vs Node Affinity

| Critère | nodeSelector | Node Affinity |
| ------- | ------------ | ------------- |
| Opérateurs | Égalité seulement | `In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, `Lt` |
| Requis vs préféré | Requis seulement | `requiredDuringScheduling…` **et** `preferredDuringScheduling…` |
| Cas d'usage | Match simple et exact (`size=large`) | Règles complexes (OR/NOT, préférences pondérées) |

### Mises à jour par rapport à la documentation officielle

- **`nodeSelector` reste valable et recommandé** pour les cas simples : rien ne le déprécie. La doc le présente comme la forme la plus simple ; la node affinity est son sur-ensemble expressif.
- **Attention « IgnoredDuringExecution »** : `nodeSelector` comme la node affinity ne sont évalués **qu'au moment du scheduling**. Si on retire le label d'un nœud **après** le placement, le Pod déjà en cours **n'est pas évincé** — il continue de tourner. C'est le sens du suffixe `IgnoredDuringExecution` de la node affinity.
- **Labels de nœuds standards** à exploiter plutôt que d'en inventer : `kubernetes.io/hostname`, `topology.kubernetes.io/zone`, `topology.kubernetes.io/region`, `node.kubernetes.io/instance-type`, `kubernetes.io/os`, `kubernetes.io/arch`. Pratiques pour cibler une zone, un type d'instance ou une archi sans labelliser à la main.
- **Préférer labels/affinity aux taints pour *attirer*** : `nodeSelector`/affinity **attirent** un Pod vers des nœuds ; les taints/tolerations **repoussent**. Pour **réserver** un gros nœud, on combine souvent les deux (label `size=large` + affinity pour attirer, **et** un taint pour empêcher les autres Pods d'y venir — sinon un Pod sans nodeSelector peut quand même atterrir sur le gros nœud).
- **`matchExpressions` et opérateurs numériques** : la node affinity ajoute `Gt`/`Lt` (comparaisons numériques), impossibles avec `nodeSelector` — utile pour « cœurs > 8 », par exemple.
- **Pod Topology Spread Constraints** (`topologySpreadConstraints`) : mécanisme moderne et complémentaire pour **répartir** équitablement les Pods entre zones/nœuds (haute dispo), là où nodeSelector ne fait que contraindre.

### À retenir

- `nodeSelector` = **la contrainte de placement la plus simple** : labels sur les nœuds + `nodeSelector` sur le Pod → match **exact** et **requis**.
- **Workflow** : `kubectl label nodes <node> key=value` → `nodeSelector` dans le Pod → vérifier avec `--show-labels`.
- **Limites clés** : égalité seulement, **pas de OR/NOT**, pas de « préféré » → au-delà, passer à la **node affinity**.
- **Évalué au scheduling seulement** : retirer un label après coup **n'évince pas** le Pod (`IgnoredDuringExecution`).
- **nodeSelector attire, taint repousse** : pour vraiment dédier un nœud, combiner les deux.
- **Nouveautés vs leçon** : opérateurs `Gt`/`Lt` en affinity ; **labels de nœuds standards** (`topology.kubernetes.io/zone`, `instance-type`…) ; **topology spread constraints** pour répartir ; affinity = sur-ensemble de nodeSelector.

### Liens utiles

- Concepts Kubernetes (accueil) : https://kubernetes.io/docs/concepts
- Node selection et affinity : https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/
- Node affinity (section dédiée) : https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#node-affinity
- Labels et selectors : https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/
