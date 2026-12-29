# Node Affinity

> La **node affinity** : une façon **basée sur les labels** d'influencer (ou d'exiger) sur quels nœuds un Pod est planifié. Plus expressive que `nodeSelector` (règles composées, opérateurs, préférence vs exigence ferme).

### Du nodeSelector à la node affinity

Pour un match exact simple, `nodeSelector` suffit :
```yaml
spec:
  nodeSelector:
    size: Large
```

La node affinity offre **plus de flexibilité et de lisibilité**. Équivalent :
```yaml
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: size
                operator: In
                values:
                  - Large
```

**Champs clés :**
- `affinity.nodeAffinity` → emplacement de la config.
- `requiredDuringSchedulingIgnoredDuringExecution` → **exigence ferme** que le scheduler doit satisfaire ; sans nœud correspondant, le Pod **reste non planifié**.
- `nodeSelectorTerms` → tableau de termes en **OU** (le Pod matche si **au moins un** terme matche).
- `matchExpressions` → à l'intérieur d'un terme, les expressions sont en **ET** ; chacune a `key`, `operator`, et `values` (optionnel).

**« Large OU Medium »** — ajouter les deux valeurs dans la liste :
```yaml
              - key: size
                operator: In
                values:
                  - Large
                  - Medium
```

### Opérateurs

| Opérateur | Signification | Exemple court |
| --------- | ------------- | ------------- |
| `In` | La valeur du label est **dans** la liste | `operator: In, values: [Large, Medium]` |
| `NotIn` | La valeur **n'est pas** dans la liste (= négation) | `operator: NotIn, values: [Small]` |
| `Exists` | La **clé** est présente (pas de `values`) | `operator: Exists` |
| `DoesNotExist` | La clé est **absente** | `operator: DoesNotExist` |
| `Gt` / `Lt` | Comparaison **numérique** sur une valeur unique | `operator: Gt, values: ["3"]` |

> `NotIn` et `DoesNotExist` permettent la **négation** (impossible avec `nodeSelector`) ; combinés, ils réalisent une **anti-affinity de nœud**.

> **Toujours étiqueter les nœuds avant** de s'appuyer sur un scheduling par labels : `kubectl label nodes node01 size=Large`. Garder des clés/valeurs **cohérentes** dans tout le cluster pour éviter les surprises.

### Types d'affinity et cycle de vie

La node affinity agit sur deux étapes : le **scheduling** (placement) et l'**execution** (après que le Pod tourne, l'état du cluster peut changer).

| Type | Au scheduling | Après scheduling |
| ---- | ------------- | ---------------- |
| `requiredDuringSchedulingIgnoredDuringExecution` | Règle **ferme** ; Pod non planifié si aucun nœud ne matche | Un changement de labels cassant la règle est **ignoré** ; le Pod **n'est pas évincé** |
| `preferredDuringSchedulingIgnoredDuringExecution` | **Préférence** ; le scheduler essaie mais peut placer ailleurs si nécessaire | Idem — **pas d'éviction** automatique |

- Type **futur proposé** : `requiredDuringSchedulingRequiredDuringExecution`, qui **évincerait** aussi les Pods si les labels du nœud cessent de satisfaire la règle.

> Une affinity `required*` peut **empêcher définitivement** un Pod d'être planifié si aucun nœud ne correspond. À réserver aux placements **obligatoires**.

**Si les labels changent après scheduling ?** Avec les types `*IgnoredDuringExecution` actuels, l'affinity n'est appliquée **qu'au scheduling** : une fois le Pod lancé, changer les labels du nœud **ne provoque pas** d'éviction.

### Mises à jour par rapport à la documentation officielle

Compléments utiles (concepts stables, non couverts par la leçon) :

- **`preferred` est pondéré** : chaque terme `preferredDuringScheduling…` porte un **`weight`** (1–100). Le scheduler additionne les poids des termes satisfaits pour **classer** les nœuds. C'est la différence majeure avec `nodeSelector` : des préférences **graduées**, pas binaires.
  ```yaml
  preferredDuringSchedulingIgnoredDuringExecution:
    - weight: 1
      preference:
        matchExpressions:
          - {key: size, operator: In, values: [Large]}
  ```
- **`RequiredDuringExecution` toujours non livré** : début 2026, le type qui évincerait un Pod en cas de changement de labels **n'existe toujours pas** en stable — ne pas compter dessus pour une « enforcement continue ».
- **`matchFields`** : en plus de `matchExpressions` (sur les labels), on peut matcher sur des **champs** du nœud via `matchFields` (ex. `metadata.name`) — utile pour cibler un nœud par son nom.
- **Combiner affinity + taints/tolerations** (le point le plus important en prod) : l'affinity **attire** un Pod vers un nœud, mais **n'empêche pas** les autres Pods d'y venir. Pour **réserver** réellement un nœud : affinity (attirer les bons Pods) **+** taint sur le nœud (repousser les autres).
- **`nodeName` reste le court-circuit brutal** : rappel du chapitre scheduling — `nodeName` bypasse l'affinity et toutes les vérifications ; l'affinity, elle, passe par le scheduler.
- **Alternative/complément** : **Pod affinity/anti-affinity** (placer selon la présence d'**autres Pods**, pas selon les labels de nœuds) et **topology spread constraints** (répartir pour la haute dispo) sont les briques voisines à connaître.

### Quelques commandes utiles sur les noeuds

```bash
kubectl get node node01 --show-labels

kubectl describe node node01 | sed -n '/Labels:/,/Annotations:/p'

kubectl get node node01 -o json | jq '.metadata.labels | keys | length'

kubectl get node node01 -o jsonpath='{range $k,$v := .metadata.labels}{printf "%s\n" $k}{end}' | grep -c .
```

### À retenir

- **Node affinity = nodeSelector en plus puissant** : opérateurs (`In/NotIn/Exists/DoesNotExist/Gt/Lt`), **négation**, et **préférences pondérées**.
- **Logique de matching** : `nodeSelectorTerms` en **OU**, `matchExpressions` d'un terme en **ET**.
- **Deux types actuels** : `required…` (ferme, Pod bloqué si rien ne matche) et `preferred…` (souple, avec **`weight`**). Les deux sont **`IgnoredDuringExecution`** → pas d'éviction si les labels changent après coup.
- **Étiqueter les nœuds d'abord** ; cohérence des labels obligatoire.
- **Piège prod** : l'affinity **attire** mais ne **réserve** pas → combiner avec **taints/tolerations** pour vraiment dédier un nœud.
- **Nouveautés vs leçon** : `preferred` est **pondéré** (`weight` 1–100) ; `matchFields` (match sur un champ, ex. nom du nœud) ; `RequiredDuringExecution` **toujours pas livré** ; voisins utiles = **pod affinity/anti-affinity** et **topology spread constraints**.

### Liens utiles

- Concepts Kubernetes (accueil) : https://kubernetes.io/docs/concepts
- Node affinity (doc officielle) : https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#node-affinity
- Pod affinity et anti-affinity : https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#affinity-and-anti-affinity
