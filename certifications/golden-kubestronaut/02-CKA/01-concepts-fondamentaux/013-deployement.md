# Deployments

> Vue d'ensemble des Deployments Kubernetes : ils gèrent des ReplicaSets (qui gèrent les Pods) et permettent scaling déclaratif, rolling updates, rollbacks et pause/resume.

### Qu'est-ce qu'un Deployment ?

Le Deployment est une **API de plus haut niveau** que le ReplicaSet, adaptée aux applications **sans état** en production. La hiérarchie est : **Deployment → ReplicaSet → Pods**. Le Deployment crée et gère un ReplicaSet, qui lui-même gère les Pods.

Fonctionnalités « production-ready » apportées :
- **Instances multiples** d'un service → disponibilité et répartition de charge.
- **Mises à jour déclaratives et progressives** (*rolling updates*) : les Pods ne sont **pas** tous remplacés d'un coup.
- **Rollbacks faciles** vers une révision précédente quand un déploiement échoue.
- **Pause / resume** : regrouper plusieurs changements du template de Pod (image, variables, ressources) dans **un seul rollout**.

### Manifeste d'un Deployment

Points de configuration clés :
- **`spec.replicas`** → nombre de réplicas souhaité.
- **`spec.selector.matchLabels`** → doit **correspondre** aux labels de `spec.template.metadata.labels` ; il indique au Deployment quels Pods lui appartiennent (obligatoire en `apps/v1`).

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-deployment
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
      labels:
        app: myapp
        type: front-end
    spec:
      containers:
        - name: nginx-container
          image: nginx:latest
```

> Toujours s'assurer que `spec.selector.matchLabels` correspond aux labels de `spec.template.metadata.labels`, sinon l'API **rejette** le Deployment.

### Créer et vérifier

```bash
kubectl create -f deployment-definition.yml
# deployment.apps/myapp-deployment created
```

```bash
kubectl get deployments   # READY / UP-TO-DATE / AVAILABLE
kubectl get replicasets   # le RS créé par le Deployment
kubectl get pods          # pods nommés myapp-deployment-<hash-rs>-<hash-pod>
```
→ Le nom des Pods (`myapp-deployment-6795844b58-xxxxx`) contient le **hash du ReplicaSet** (`pod-template-hash`), preuve de la chaîne Deployment → RS → Pod.

Lister les **principaux** objets du namespace d'un coup :
```bash
kubectl get all   # Deployments, ReplicaSets, Pods, Services…
```
> `get all` n'inclut pas tous les types : ConfigMaps, Secrets, Ingress ou PVC, par exemple, n'y figurent pas.

### Opérations courantes

| Opération | Description | Exemple |
| --------- | ----------- | ------- |
| **Créer** | Depuis un fichier YAML | `kubectl create -f deployment-definition.yml` |
| **Update image** (rolling update) | Met à jour l'image → déclenche un rollout | `kubectl set image deployment/myapp-deployment nginx-container=nginx:1.21` |
| **Statut du rollout** | Suivre la progression | `kubectl rollout status deployment/myapp-deployment` |
| **Rollback** | Revenir à la révision précédente | `kubectl rollout undo deployment/myapp-deployment` |
| **Pause / resume** | Grouper des changements puis reprendre | `kubectl rollout pause …` / `kubectl rollout resume …` |
| **Scale** | Changer le nombre de réplicas | `kubectl scale deployment/myapp-deployment --replicas=5` |

### Mises à jour par rapport à la documentation officielle

Quelques précisions utiles, à jour fin 2026, que la leçon n'aborde pas :

- **Le flag `--record` est déprécié**. Poser explicitement l'annotation **`kubernetes.io/change-cause`** pour obtenir un historique de rollout lisible : c'est elle qu'affiche la colonne `CHANGE-CAUSE` de `kubectl rollout history`. Pour voir l'image d'une révision, ajouter `--revision=N`.
  ```bash
  kubectl annotate deployment/myapp-deployment \
    kubernetes.io/change-cause="update image to nginx:1.21" --overwrite
  ```
- **Stratégie par défaut = `RollingUpdate`** (l'autre étant `Recreate`). La stratégie par défaut est `RollingUpdate` avec `maxSurge`: 25% et `maxUnavailable`: 25%.
- **Arrondis `maxSurge` / `maxUnavailable`** (piège classique d'examen) : `maxSurge` est la quantité de Pods supplémentaires au-delà du nombre désiré pendant la mise à jour, défaut 25 %, pourcentage arrondi au supérieur ; `maxUnavailable` est la quantité de Pods indisponibles pendant la mise à jour, défaut 25 %, pourcentage arrondi à l'inférieur.
- **Pattern zéro-downtime** : commencer avec maxSurge: 25% et maxUnavailable: 0 ; ajouter une `readinessProbe` pour ne router le trafic que vers des Pods prêts. Utiliser **`Recreate`** quand deux versions de l'application ne peuvent pas tourner en même temps (au prix d'une interruption).
- **`revisionHistoryLimit`** : on règle le champ `.spec.revisionHistoryLimit` pour indiquer combien d'anciens ReplicaSets conserver ; le reste est nettoyé en arrière-plan, et la valeur par défaut est 10. Le mettre à **0** supprime tout historique → **plus aucun rollback possible**.
- **Piège après un `rollout undo`** : un `kubectl apply -f` du fichier inchangé **réapplique l'ancienne image** (ton manifeste « gagne » à la prochaine application), donc il faut aussi corriger le YAML. Après un undo, un simple kubectl apply -f du fichier inchangé ramène l'image défectueuse.
- **Format de sortie de kubectl** : les messages incluent désormais le groupe d'API (`deployment.apps/myapp-deployment created`) et non plus `deployment "myapp-deployment" created`.
- **`kubectl rollout restart deployment/<nom>`** : relance progressivement tous les Pods sans modifier l'image (utile après un changement de ConfigMap/Secret).
- **`kubectl rollout history deployment/<nom> --revision=N`** : affiche le détail d'une révision ; **`kubectl rollout undo … --to-revision=N`** : revient à une révision précise.
- **`progressDeadlineSeconds`** (défaut **600 s**) : au-delà de ce délai sans progression, le rollout reçoit la condition `Progressing=False` (raison `ProgressDeadlineExceeded`) et `kubectl rollout status` renvoie une erreur. Il n'y a **pas de rollback automatique**.
- **Note d'écosystème** (hors Deployment mais utile) : le Kubernetes Dashboard a été archivé par son propriétaire le 21 janvier 2026, son README orientant vers Headlamp ([https://headlamp.dev/](https://headlamp.dev/)).

### À retenir

- **Hiérarchie fondamentale** : `Deployment → ReplicaSet → Pods`. Le Deployment ne gère pas les Pods directement.
- Le Deployment ajoute au ReplicaSet ce qui compte en prod : **rolling updates, rollbacks, pause/resume**.
- **Règle d'or** (comme pour le ReplicaSet) : `spec.selector.matchLabels` **doit** correspondre à `spec.template.metadata.labels`.
- `apiVersion: apps/v1`, `kind: Deployment` ; le selector est **obligatoire**.
- Cycle de mise à jour : `set image` → `rollout status` → `rollout undo` si échec.
- **Nouveautés vs leçon** : `--record` **déprécié** → utiliser l'annotation `kubernetes.io/change-cause` ; défaut `RollingUpdate` 25 %/25 % (maxSurge arrondi **haut**, maxUnavailable arrondi **bas**) ; `revisionHistoryLimit` défaut **10** ; pour zéro-downtime, `maxUnavailable: 0` + `maxSurge: 1`.
- `kubectl get all` pour une vue d'ensemble rapide (mais partielle) du namespace.

### Liens utiles

- Deployments (concepts Kubernetes) : https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
- kubectl cheat sheet : https://kubernetes.io/docs/reference/kubectl/cheatsheet/
- `kubectl set image` : https://kubernetes.io/docs/reference/kubectl/generated/kubectl_set/kubectl_set_image/
