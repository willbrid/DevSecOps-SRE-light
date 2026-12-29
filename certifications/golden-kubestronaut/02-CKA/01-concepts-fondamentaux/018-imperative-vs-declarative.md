# Imperative vs Declarative

> Les deux approches de gestion des objets Kubernetes : **impérative** (commandes étape par étape) vs **déclarative** (manifestes décrivant l'état désiré), leurs compromis IaC et les bonnes pratiques d'examen.

### L'analogie

Pour aller chez un ami rue B :
- **Impératif** : on hèle un taxi et on dicte chaque étape (« à droite rue A, puis à gauche rue C, encore à gauche… ») → on précise **quoi faire et comment**.
- **Déclaratif** : avec une app de VTC, on indique **la destination** et l'app calcule le meilleur trajet → on **déclare l'état final voulu** et le système détermine les étapes.

Appliqué à l'infrastructure :
- **Impératif** : suite de commandes (créer la VM, installer le logiciel, éditer la config, démarrer les services).
- **Déclaratif** : on déclare l'état désiré (une VM `web-server` faisant tourner NGINX sur le port 8080) et le système (Ansible, Terraform, **controllers Kubernetes**) **réconcilie** l'état réel vers l'état déclaré.

### Avantages / inconvénients

**Avantages du déclaratif :**
- **Idempotence** : réappliquer converge vers le même état, sans duplication.
- **Maintenance et correction de dérive (drift)** faciles : le système détecte les différences et n'applique que le nécessaire.
- Meilleur pour le **versioning, la revue de code, la collaboration**.

**Inconvénients de l'impératif :**
- Les **échecs partiels** sont plus durs à détecter et à rattraper.
- Les commandes shell sont **transitoires**, non enregistrées dans un dépôt revu.
- Reproduction d'environnements **moins fiable** entre équipes.

### Comparaison

| Aspect | Impératif | Déclaratif |
| ------ | --------- | ---------- |
| Interaction | Commandes CLI (étape par étape) | Manifestes (YAML/JSON) en VCS |
| Idéal pour | Tâches rapides, ad-hoc | Déploiements répétables, audités |
| Idempotence | Non inhérente | Intégrée (réconciliable) |
| Collaboration | Limitée | Forte (revues, CI/CD) |
| Outils | `kubectl run`, `kubectl create` | `kubectl apply`, Helm, Kustomize, GitOps |

### Commandes impératives

Utiles pour les tâches rapides et les raccourcis d'examen, mais pas pour le suivi long terme :
```bash
kubectl run --image=nginx nginx
kubectl create deployment --image=nginx nginx
kubectl expose deployment nginx --port=80

kubectl edit deployment nginx
kubectl scale deployment nginx --replicas=5
kubectl set image deployment nginx nginx=nginx:1.18
```
**Limites** : lourdes pour des Pods complexes ; l'historique shell ne remplace pas des fichiers de config suivis ; inadaptées au travail d'équipe et à l'automatisation reproductible.

### Le piège `kubectl edit` : objet vivant vs fichier local

`kubectl edit pod myapp-pod` récupère l'objet **vivant** depuis l'API server et l'ouvre. Cette représentation contient souvent des **champs en plus** (ex. `status`) et peut différer du manifeste local.

> Éditer l'objet vivant change l'état du cluster **mais pas** les fichiers locaux. Si quelqu'un réapplique le fichier d'origine, **les éditions vivantes portant sur des champs définis dans ce fichier sont écrasées**. → Préférer éditer le manifeste local puis `kubectl apply -f`, pour garder les changements versionnés.

### Synchroniser fichiers locaux et cluster

```bash
# Flux recommandé : éditer le fichier local → commit → apply
kubectl apply -f nginx.yaml

# Remplacer une ressource depuis un fichier
kubectl replace -f nginx.yaml

# Delete/recreate impératif (à éviter sauf nécessité)
kubectl delete -f nginx.yaml --force --grace-period=0
```
> `--force --grace-period=0` **contourne la terminaison gracieuse** → risque de **perte de données** pour les workloads stateful. À n'utiliser qu'en connaissance de cause.

### Déclaratif avec `kubectl apply`

`kubectl apply` = flux **idempotent et déclaratif** : crée la ressource si absente, sinon calcule et applique le **minimum de changements**.
```bash
kubectl apply -f nginx.yaml
kubectl apply -f /path/to/config-files
```
Quand on modifie les fichiers du répertoire (images, variables d'env, nouveaux manifestes) et qu'on relance `apply`, les controllers et `kubectl` **réconcilient** l'état du cluster vers l'état déclaré.

### Mises à jour par rapport à la documentation officielle

Compléments utiles (concepts stables, non couverts par la leçon) :

- **Server-Side Apply (SSA)** : `kubectl apply` historique calculait le diff **côté client** via l'annotation `kubectl.kubernetes.io/last-applied-configuration`. Le mécanisme moderne est le **Server-Side Apply** (GA depuis la v1.22), où le serveur suit la propriété des champs (*managed fields*) et gère les conflits entre plusieurs acteurs (`kubectl apply --server-side`, `--field-manager`, `--force-conflicts`). C'est la base d'une gestion déclarative multi-contrôleurs propre.
- **`kubectl diff`** : prévisualiser ce que `apply` changerait **avant** de l'appliquer → `kubectl diff -f nginx.yaml`.
- **`--dry-run=client|server`** : valider sans créer. Combo très utile à l'examen pour **générer un manifeste de base** :
  ```bash
  kubectl create deployment nginx --image=nginx --dry-run=client -o yaml > deploy.yaml
  ```
  (l'ancien `--dry-run` booléen est déprécié au profit de `--dry-run=client`/`server`).
- **Kustomize intégré** : `kubectl apply -k ./` applique directement une surcouche Kustomize, sans binaire séparé — approche déclarative native pour gérer les variantes (dev/staging/prod).
- **GitOps** : extension logique du déclaratif (Argo CD, Flux) → Git devient la **source de vérité**, un contrôleur réconcilie en continu le cluster vers les manifestes du dépôt (y compris correction automatique de dérive).
- **`kubectl replace` vs `apply`** : `replace` **écrase** l'objet entier (il doit exister), `apply` fusionne les changements — préférer `apply` dans un flux déclaratif.

### À retenir

- **Impératif = comment** (commandes) ; **déclaratif = quoi** (manifestes + réconciliation).
- Le déclaratif gagne sur l'**idempotence, le versioning, la collaboration** → à privilégier en prod.
- **`apply`** (déclaratif, fusion minimale) > **`create`** (échoue si existe) et > **`replace`** (écrase tout).
- **Piège `kubectl edit`** : modifie le cluster mais pas tes fichiers → un `apply` du fichier d'origine écrase l'édition des champs qu'il définit. Édite le fichier, pas l'objet vivant.
- `--force --grace-period=0` = dangereux (pas de terminaison gracieuse).
- **Stratégie d'examen** : impératif pour les tâches rapides, déclaratif (`apply`) pour tout ce qui doit être suivi/réutilisé ; astuce reine : `--dry-run=client -o yaml` pour générer un squelette de manifeste.
- **Nouveautés vs leçon** : **Server-Side Apply** (managed fields) ; **`kubectl diff`** ; **`--dry-run=client/server`** ; **Kustomize** via `-k` ; **GitOps** (Argo CD/Flux).

### Liens utiles

- Manage Kubernetes Objects : https://kubernetes.io/docs/tasks/manage-kubernetes-objects/
- Object Management (impératif/déclaratif) : https://kubernetes.io/docs/concepts/overview/working-with-objects/object-management/
