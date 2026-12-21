# Kubectl Apply Command

> Comment `kubectl apply` fonctionne en interne : le **three-way merge** (fusion à trois sources — local, live, last-applied) pour calculer un patch minimal et éviter les écrasements accidentels.

### Exemples rapides

```bash
kubectl apply -f nginx.yaml
kubectl apply -f /path/to/config-files
```
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
  labels:
    app: myapp
    type: front-end-service
spec:
  containers:
    - name: nginx-container
      image: nginx:1.18
```

### Les trois configurations

`kubectl apply` a besoin de **trois sources de vérité** pour décider quoi changer :

| Source | Ce que c'est | Où elle est stockée |
| ------ | ------------ | ------------------- |
| **Local** | Le fichier YAML/JSON que tu appliques | Ton poste (ex. `nginx.yaml`) |
| **Live** | L'objet actuel dans l'API server (inclut `status` et champs gérés par le cluster) | API Kubernetes (`kubectl get pod … -o yaml`) |
| **Last-applied** | Snapshot JSON du **dernier `apply`** | Annotation `kubectl.kubernetes.io/last-applied-configuration` sur l'objet live |

### Ce qui se passe lors d'un `apply`

**1. Création** (objet inexistant) :
- Le cluster stocke la **live configuration**.
- `kubectl` écrit le manifeste local (converti en JSON) dans l'annotation **`last-applied-configuration`**.

**2. Mise à jour** (runs suivants) : `kubectl` fait une **comparaison à trois** entre local, last-applied et live, calcule un **patch** (généralement un *strategic merge patch*), applique **seulement les changements nécessaires**, puis **met à jour l'annotation** last-applied avec le nouveau manifeste.

**Exemple — changer l'image** (`nginx:1.18` → `nginx:1.19`) :
- Compare local vs last-applied vs live → détecte le changement d'image → applique un patch minimal **sur le seul champ image** → met à jour l'annotation last-applied.

### Pourquoi le last-applied est nécessaire

Le snapshot last-applied permet de savoir si un champ du live a été **introduit par `apply`** (donc à gérer) ou **ajouté par un autre acteur** (donc à laisser tranquille) :

- Champ présent dans **last-applied** mais **absent du local actuel** → `apply` le considère comme une **suppression intentionnelle** et le **retire** du live.
- Champ présent dans le **live** mais ni dans le local ni dans le last-applied → `apply` suppose qu'un **autre acteur** l'a ajouté et le **laisse inchangé**.

**Exemple — retirer un label `type` localement** : si le live contient encore `type: front-end-service` et que ce label était dans le last-applied mais plus dans ton manifeste, `apply` le **supprime** du live.

> Ce comportement est **spécifique à `kubectl apply`** : `kubectl create` et `kubectl replace` **ne posent pas** l'annotation last-applied (sauf à le reproduire manuellement).

### Notes pratiques

> **Ne pas mélanger impératif et déclaratif sur les mêmes champs** : si un champ est géré par `apply`, éviter les `kubectl edit`/`kubectl patch` ad-hoc sur ce champ → risque de **suppressions ou écrasements inattendus** dus à l'interaction avec le snapshot last-applied.

- Historiquement, `apply` fait un **three-way merge côté client** via l'annotation last-applied.
- **Server-Side Apply (SSA)** est l'approche plus récente, basée sur les **`managedFields`** avec une sémantique différente.
- Si des **controllers/operators** modifient des champs, préférer SSA ou coordonner la **propriété** des champs pour éviter les frictions.

### Mises à jour par rapport à la documentation officielle

- **Server-Side Apply est désormais la référence** : SSA est **GA depuis la v1.22** et devient le mécanisme recommandé. Au lieu de l'annotation `last-applied-configuration` (lue côté client), le serveur suit la propriété de chaque champ via **`managedFields`** (quel *field manager* possède quel champ). Avantages : gestion propre du **multi-acteurs**, détection et résolution des **conflits**.
  ```bash
  kubectl apply -f nginx.yaml --server-side
  kubectl apply -f nginx.yaml --server-side --field-manager=my-ci --force-conflicts
  ```
- **Gestion des conflits** : en SSA, si un autre *field manager* possède un champ que tu veux modifier, `apply` **échoue avec un conflit** (sécurité) ; `--force-conflicts` prend alors la propriété du champ. Le client-side n'offrait pas cette protection.
- **Migration douce** : Kubernetes gère la transition de l'annotation vers les `managedFields` ; sur les objets déjà gérés en client-side, le premier `--server-side` reprend proprement la propriété.
- **Inspecter la propriété** : `kubectl get pod myapp-pod -o yaml --show-managed-fields` révèle quel manager possède quels champs — utile pour diagnostiquer un conflit.
- **Prévisualiser avant d'appliquer** : `kubectl diff -f nginx.yaml` montre exactement le patch que `apply` produirait (vaut aussi en SSA avec `--server-side`).
- **Direction générale** : à terme, la communauté pousse SSA comme **défaut**, et l'annotation last-applied est appelée à devenir un mécanisme hérité.

### À retenir

- `kubectl apply` = **three-way merge** : **local** (ce que tu veux) + **last-applied** (ce que tu voulais avant) + **live** (ce qui tourne) → **patch minimal**.
- Le **last-applied** sert à distinguer une **suppression voulue** (champ retiré du local) d'un champ ajouté par **un autre acteur** (laissé tranquille).
- Annotation clé : `kubectl.kubernetes.io/last-applied-configuration` — posée **seulement** par `apply`, pas par `create`/`replace`.
- **Piège majeur** : mélanger `apply` et `edit`/`patch` sur les mêmes champs → suppressions/écrasements surprises.
- **Nouveautés vs leçon** : **Server-Side Apply (GA 1.22)** avec **`managedFields`** remplace le merge côté client ; conflits gérés (`--force-conflicts`) ; `--show-managed-fields` pour voir la propriété ; `kubectl diff` pour prévisualiser.

### Liens utiles

- Référence `kubectl apply` : https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#apply
- Three-way merge / gestion des objets : https://kubernetes.io/docs/reference/using-api/object-management-kubectl/
- Server-Side Apply : https://kubernetes.io/docs/reference/using-api/server-side-apply/
