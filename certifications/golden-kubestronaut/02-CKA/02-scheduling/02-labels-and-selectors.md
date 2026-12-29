# Labels et Selectors

> Les **labels** (métadonnées clé/valeur attachées aux objets) et les **selectors** (requêtes qui filtrent par labels) : la façon standard de grouper et filtrer les ressources Kubernetes.

### Qu'est-ce que c'est et pourquoi ?

- **Labels** = petites métadonnées **clé/valeur** attachées aux objets (Pods, Deployments, Services…), comme des tags de blog ou des filtres produit.
- **Selectors** = requêtes qui **matchent** les objets par leurs labels.

Exemples d'idée : « tous les animaux verts » → `color = green` ; « tous les oiseaux verts » → `color = green` **ET** `class = bird`.

En pratique, on étiquette par **application, rôle, environnement, propriétaire…** Dans un cluster non trivial (des centaines/milliers d'objets), les labels donnent un moyen **léger et cohérent** d'organiser et retrouver les objets liés.

### Comment appliquer des labels

- Dans le champ **`metadata.labels`** de l'objet.
- Paires clé/valeur arbitraires (chaînes), autant que nécessaire.
- Les selectors interrogent ces valeurs lors du listing ou des opérations.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: simple-webapp
  labels:
    app: app1
    function: front-end
spec:
  containers:
    - name: simple-webapp
      image: simple-webapp
      ports:
        - containerPort: 8080
```

### Filtrer avec kubectl

```bash
kubectl get pods --selector app=app1
kubectl get pods -l app=app1                      # forme courte
kubectl get pods -l app=app1,function=front-end   # ET logique
```

Lister les pods avec leurs étiquettes :

```bash
kubectl get pods --show-labels
```

Compter le nombre de pods avec une étiquette `env=dev` :

```bash
kubectl get pods -l env=dev --no-headers | wc -l
```

### Comment les controllers utilisent labels et selectors

Les controllers (ReplicaSets, Deployments…) utilisent les **selectors** pour découvrir les Pods à gérer, et les Services pour savoir vers quels Pods router le trafic.

**Placement des labels dans un ReplicaSet** (3 endroits distincts, à ne pas confondre) :
- `metadata.labels` → labels du ReplicaSet **lui-même** (pour sélectionner le RS).
- `spec.template.metadata.labels` → labels **appliqués aux Pods** créés par le RS.
- `spec.selector.matchLabels` → **quels Pods** le RS gère ; doit **correspondre** aux labels du template, qui peut en porter d'autres en plus (ici `function`).

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: simple-webapp
  labels:
    app: app1
    function: front-end
  annotations:
    buildversion: "1.34"
spec:
  replicas: 3
  selector:
    matchLabels:
      app: app1
  template:
    metadata:
      labels:
        app: app1
        function: front-end
    spec:
      containers:
        - name: simple-webapp
          image: simple-webapp
```

> Si le `selector` ne matche pas les labels du template, l'API **rejette** le ReplicaSet → source d'erreur classique.

**Services** : `spec.selector` matche les labels des Pods → le Service route le trafic vers **tous** les Pods satisfaisant le selector.

### Contraintes et bonnes pratiques

- Clés/valeurs généralement **en minuscules** ; clés qualifiées possibles (`example.com/key`).
- **Clé** : préfixe DNS optionnel + nom séparés par `/`. Le **nom** ≤ 63 caractères ; le **préfixe DNS** (s'il existe) ≤ 253 caractères.
- **Valeur** : ≤ 63 caractères, peut être vide ; commence/finit par alphanumérique, avec `-`, `_`, `.` au milieu.
- Labels **uniquement pour identifier/sélectionner** ; **annotations** pour les métadonnées **non identifiantes** (build, contacts, liens externes). Les annotations **ne servent pas** à la sélection.

### Annotations vs labels

Structure similaire, usage opposé : les **annotations** stockent des infos **non identifiantes** (versions de build, données CI/CD, contacts). Jamais utilisées pour la sélection.

### Commandes courantes

| Ressource | Usage typique des labels | Exemple |
| --------- | ------------------------ | ------- |
| Pod | Identifier app, rôle, env | `kubectl get pods -l app=app1` |
| ReplicaSet / Deployment | Selectors pour gérer les Pods ; le template reçoit les labels | `kubectl describe rs simple-webapp` |
| Service | Sélectionne les Pods à router (`spec.selector`) | `kubectl describe svc <service>` |
| Namespace / Node | Étiquetables pour organisation et scheduling | `kubectl label node node01 size=large` |

### Mises à jour par rapport à la documentation officielle

- **Selectors *set-based* (matchExpressions)** : au-delà de `matchLabels` (égalité), Kubernetes supporte les expressions d'ensemble avec les opérateurs **`In`, `NotIn`, `Exists`, `DoesNotExist`**. Exemple :
  ```yaml
  selector:
    matchExpressions:
      - {key: environment, operator: In, values: [prod, staging]}
      - {key: tier, operator: Exists}
  ```
  En CLI : `kubectl get pods -l 'environment in (prod,staging)'`, `-l '!tier'` (DoesNotExist).
- **Labels recommandés (`app.kubernetes.io/...`)** : la doc définit un jeu de labels **standardisés** pour l'interopérabilité des outils : `app.kubernetes.io/name`, `instance`, `version`, `component`, `part-of`, `managed-by`. Les adopter aide Helm, les dashboards et les outils tiers à comprendre tes ressources.
- **Selectors immuables** : en `apps/v1`, le `spec.selector` d'un ReplicaSet, d'un Deployment, d'un DaemonSet ou d'un StatefulSet **ne peut pas être modifié** après création (il faut recréer l'objet). Celui d'un **Service**, en revanche, est **modifiable**.
- **Gérer les labels à la volée** : `kubectl label pod simple-webapp tier=frontend` (ajouter/modifier) ; `kubectl label pod simple-webapp tier-` (le **`-`** final supprime le label). Voir les labels avec `kubectl get pods --show-labels`.
- **Labels de nœuds et scheduling** : les labels de nœuds (`kubectl label node …`) sont la base de **`nodeSelector`** et de la **node affinity** — le lien direct entre ce chapitre et le scheduling. Kubernetes pose aussi des labels standards sur les nœuds (`kubernetes.io/hostname`, `topology.kubernetes.io/zone`, `node.kubernetes.io/instance-type`…).
- **Field selectors** : complémentaires aux label selectors, ils filtrent sur des **champs** (non des labels), ex. `kubectl get pods --field-selector status.phase=Running` ou `spec.nodeName=node01`.

### À retenir

- **Label = identifier/sélectionner** ; **annotation = décrire** (jamais pour la sélection).
- **Règle d'or des controllers** : `spec.selector` **doit matcher** `spec.template.metadata.labels`, sinon l'API rejette l'objet.
- **3 emplacements de labels dans un RS** : sur le RS (`metadata.labels`), sur les Pods créés (`template.metadata.labels`), et le `selector` (quels Pods gérer).
- Filtrer : `-l key=value`, plusieurs = **ET** (`-l a=1,b=2`).
- Contraintes : valeurs ≤ 63 car. ; clés avec préfixe DNS optionnel ≤ 253 car.
- **Nouveautés vs leçon** : selectors **set-based** (`In/NotIn/Exists/DoesNotExist`) ; **labels recommandés** `app.kubernetes.io/*` ; **selectors immuables** après création pour les workloads `apps/v1` (mais pas pour les Services) ; `kubectl label … key-` pour supprimer, `--show-labels` ; **field selectors** pour filtrer sur des champs ; labels de nœuds → base de `nodeSelector`/affinity.

### Liens utiles

- Concepts Kubernetes (accueil) : https://kubernetes.io/docs/concepts
- Labels et Selectors : https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/
- Labels recommandés (common labels) : https://kubernetes.io/docs/concepts/overview/working-with-objects/common-labels/
