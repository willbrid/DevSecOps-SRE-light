# Managing Application Logs

> Comment les applications conteneurisées émettent des logs, comment le runtime les capture, et comment les consulter avec `docker logs` / `kubectl logs`, y compris pour les Pods multi-conteneurs.

### Docker : logger vers stdout/stderr

- **Bonne pratique** : une app conteneurisée écrit ses logs sur **`stdout`** et **`stderr`**. Le runtime capture ces flux et les expose via ses outils.
```shell
$ docker run event-simulator
2018-10-06 15:57:15,937 - root - INFO - USER1 logged in
...
```

- En mode détaché (`-d`), les logs ne s'affichent plus → utiliser `docker logs` :
```shell
$ docker run -d event-simulator      # affiche un container ID
$ docker logs -f <container-id-or-name>        # -f = suivre (tail)
```

### Kubernetes : `kubectl logs`

Même principe : l'app écrit sur `stdout`/`stderr`, le **kubelet (via le runtime)** capture et expose avec `kubectl logs`.
```shell
$ kubectl create -f event-simulator.yaml
$ kubectl logs -f event-simulator-pod          # -f pour streamer
```

Pod minimal :
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: event-simulator-pod
spec:
  containers:
    - name: event-simulator
      image: event-simulator
```

### Pods multi-conteneurs

Avec plusieurs conteneurs, `kubectl logs` a besoin du **nom du conteneur** via `-c` / `--container` :
```shell
$ kubectl logs -f event-simulator-pod -c event-simulator
```

> Sans `-c` sur un Pod multi-conteneurs, `kubectl` renvoie une **erreur** demandant de préciser le conteneur.

```yaml
spec:
  containers:
    - name: event-simulator
      image: event-simulator
    - name: image-processor
      image: some-image-processor
```

### Référence rapide

| But | Commande |
| --- | -------- |
| Conteneur interactif + logs | `docker run event-simulator` |
| Conteneur détaché | `docker run -d event-simulator` |
| Streamer les logs Docker | `docker logs -f <id/nom>` |
| Créer un Pod | `kubectl create -f event-simulator.yaml` |
| Logs d'un Pod mono-conteneur | `kubectl logs -f event-simulator-pod` |
| Logs d'un conteneur précis | `kubectl logs -f event-simulator-pod -c event-simulator` |

### Vers la production

En dev/debug, `docker logs` et `kubectl logs` suffisent. En production, on déploie des **collecteurs cluster-wide** (Fluentd / Fluent Bit → Elasticsearch + Kibana, ou SaaS) pour centraliser, indexer et conserver les logs (recherche, alerting, long terme). Étapes suivantes : **logs structurés (JSON)**, **sidecar** de traitement, intégration Fluentd/Fluent Bit.

### Mises à jour par rapport à la documentation officielle

- **Pourquoi stdout/stderr** : le kubelet redirige ces flux vers des fichiers sur le nœud (`/var/log/pods/...`, liés depuis `/var/log/containers/`) ; c'est **ces fichiers** que `kubectl logs` relit et que les collecteurs (DaemonSet) montent. Une app qui écrit dans un fichier **interne** au conteneur échappe donc à `kubectl logs` et à l'agrégation — d'où la règle `stdout/stderr`.
- **Options utiles de `kubectl logs`** (au-delà de `-f` et `-c`) : `--previous`/`-p` (logs du conteneur **précédent**, essentiel pour un `CrashLoopBackOff`), `--tail=N`, `--since=1h`, `--timestamps`, `-l app=...` (logs par **label**, multi-Pods), et `--all-containers=true` pour tous les conteneurs d'un Pod d'un coup.
- **Rotation gérée par le kubelet** : le kubelet fait tourner les logs (`containerLogMaxSize`, défaut 10Mi, et `containerLogMaxFiles`, défaut 5) → `kubectl logs` ne montre pas forcément tout l'historique. Pour l'historique complet, passer par un backend d'agrégation.
- **Fin de dockershim** : `docker logs` ne concerne plus Kubernetes sur les clusters récents (le runtime est containerd/CRI-O). Pour inspecter un conteneur au niveau nœud, l'équivalent est **`crictl logs <container-id>`**, pas `docker logs`.
- **Sidecar de logs — approche native** : le pattern sidecar est désormais mieux servi par les **native sidecar containers** (init container avec `restartPolicy: Always`, stable récemment), qui gèrent proprement le cycle de vie d'un conteneur de collecte de logs à côté de l'app.
- **Modèle d'architecture recommandé** : la doc décrit le **node-level logging agent** (un collecteur en **DaemonSet** sur chaque nœud) comme l'approche privilégiée, plutôt qu'un sidecar par Pod, car plus simple et sans modifier les applications.

### À retenir

- **Règle d'or** : logger sur **stdout/stderr** → compatible runtime + `kubectl logs` + agrégation. Logger dans un fichier interne = invisible pour l'outillage standard.
- **`kubectl logs`** = équivalent de `docker logs` ; `-f` pour streamer, `-c <conteneur>` **obligatoire** sur un Pod multi-conteneurs.
- Options à connaître : **`-p`** (conteneur précédent, pour les crashs), `--tail`, `--since`, `--timestamps`, `-l <label>`.
- Les logs vivent dans des fichiers du nœud **rotés par le kubelet** → pas d'historique illimité via `kubectl logs`.
- **Au niveau nœud**, c'est **`crictl logs`** (plus `docker logs`) sur les clusters récents.
- **Production** : collecteur en **DaemonSet** (Fluent Bit/Fluentd) → Elasticsearch/Loki → Kibana/Grafana ; logs **structurés** ; **native sidecar** si besoin d'un collecteur par Pod.

### Liens utiles

- Concepts Kubernetes (accueil) : https://kubernetes.io/docs/concepts
- Logging Architecture (doc officielle) : https://kubernetes.io/docs/concepts/cluster-administration/logging/
- `kubectl logs` (référence) : https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#logs
- Fluentd : https://www.fluentd.org/ — Fluent Bit : https://fluentbit.io
- Elasticsearch : https://www.elastic.co/elasticsearch/ — Kibana : https://www.elastic.co/kibana/
