# Resource Requirements

> Les **requests** (garanties) et **limits** (plafonds) de CPU/mémoire : comment le scheduler et le kubelet les appliquent, leur effet sur la QoS et le runtime, et l'usage de **LimitRange** et **ResourceQuota**.

### À savoir d'emblée

- Chaque nœud expose un **pool fini** de CPU et mémoire.
- Les Pods **demandent** des ressources **par conteneur** ; le scheduler utilise ces requests pour trouver un nœud avec assez de capacité.
- Si **aucun nœud** ne satisfait les requests, le Pod reste en **`Pending`** → `kubectl describe pod` montre `Insufficient cpu` / `Insufficient memory`.

> **Réflexe de debug** : `kubectl describe pod <nom>` → section **Events** pour voir `Insufficient cpu/memory`.

### Comment le scheduler utilise les requests

Le scheduler **somme** les requests des conteneurs et les compare à la capacité **allocatable** du nœud ; seuls les nœuds capables sont candidats.
```yaml
spec:
  containers:
  - name: simple-webapp-color
    image: simple-webapp-color
    resources:
      requests:
        memory: "4Gi"
        cpu: "2"
```

→ Planifié uniquement sur un nœud ayant **≥ 2 CPU et 4 GiB non encore réservés** par les requests des autres Pods (l'usage réel n'est pas pris en compte).

### Unités CPU et suffixes mémoire

- **CPU** = en cœurs. `1` = 1 vCPU/cœur ; fractions possibles : `0.1` = `100m` (milli-CPU) ; plus petit incrément = `1m`.
- **Mémoire** = suffixes **binaires** (`Ki`, `Mi`, `Gi`) ou **décimaux** (`k` minuscule, `M`, `G`). Attention à la casse : `400m` de mémoire = 0,4 octet, et non 400 Mo. `Gi` = 1024³ octets, `G` = 1000³ octets.

| Ressource | Notation | Signification |
| --------- | -------- | ------------- |
| CPU | `1` / `1000m` | 1 cœur |
| CPU | `250m` | 0,25 CPU |
| Mémoire | `512Mi` | 512 mébioctets |
| Mémoire | `1Gi` | 1 gibioctet |

### Limits : empêcher les conteneurs fous

**Requests = garanties ; limits = plafonds.** Sans limits, un conteneur peut consommer plus que sa request s'il reste de la capacité.
- **CPU** : le runtime **throttle** (bride) l'usage au limit.
- **Mémoire** : **non throttlable** → dépassement = **OOMKilled** (tué par le kernel).

```yaml
    resources:
      requests:
        memory: "1Gi"
        cpu: "1"
      limits:
        memory: "2Gi"
        cpu: "1"
```

→ Garanti 1 CPU / 1 GiB ; peut monter jusqu'à 1 CPU (bridé) et 2 GiB mémoire ; au-delà de 2 GiB de façon persistante → **OOMKilled** puis redémarrage selon la `restartPolicy`.

### Comportement au dépassement

- **CPU** : dépassement → **throttling** (le conteneur est ralenti, jamais tué pour cette raison).
- **Mémoire** : dépassement → **`OOMKilled`**. Vérifier via `kubectl describe pod` (raison (last state -> Reason) de terminaison du conteneur).

#### Le temps CPU

Le **temps CPU** est la durée pendant laquelle les threads d'un conteneur **s'exécutent réellement** sur un cœur. Il diffère du **temps réel** (celui de l'horloge) :

| Situation | Temps réel | Temps CPU consommé |
| --------- | ---------- | ------------------ |
| 1 thread calcule sans pause | 1 s | 1 s |
| 1 thread attend une réponse réseau | 1 s | ≈ 0 s |
| 4 threads calculent en parallèle sur 4 cœurs | 1 s | 4 s |

Une valeur CPU Kubernetes s'interprète donc comme du **temps CPU par unité de temps réel** : `500m` = 0,5 s de temps CPU par seconde, `2` = 2 s par seconde (réparties sur au moins 2 cœurs). C'est une quantité **absolue** : `500m` représente à peu près la même puissance sur une machine de 1, 2 ou 48 cœurs.

Requests et limits agissent différemment sur ce temps CPU :

- **Request = poids** : quand plusieurs conteneurs se disputent le CPU du nœud, ceux qui ont la plus grande request reçoivent **plus de temps CPU**. Sans contention, un conteneur peut dépasser sa request.
- **Limit = plafond strict** : il s'applique **même si le nœud a du CPU libre**.

#### Le throttling

Le **throttling** (bridage) est le mécanisme par lequel le noyau Linux applique la limit CPU, via les **cgroups**. À chaque intervalle, le noyau vérifie si la limit est atteinte ; si oui, il **attend avant de laisser le conteneur reprendre son exécution**.

Le noyau raisonne avec deux valeurs :

- la **période** : `100ms` par défaut (champ `cpuCFSQuotaPeriod` du kubelet) ;
- le **quota** : le temps CPU autorisé par période, soit `limit × période`.

| Limit CPU | Quota par période de 100 ms |
| --------- | --------------------------- |
| `250m` | 25 ms |
| `500m` | 50 ms |
| `1` | 100 ms |
| `2` | 200 ms (sur plusieurs cœurs) |

Quota épuisé → les threads sont suspendus jusqu'à la période suivante, où le quota est rechargé.

**Exemple 1 : un thread, limit `500m`.** Une requête HTTP demande 200 ms de temps CPU :

```text
Période     0-100 ms      100-200 ms    200-300 ms    300-400 ms
Exécution   50 ms         50 ms         50 ms         50 ms → terminé à 350 ms
Suspendu    50 ms         50 ms         50 ms         -
```

→ La réponse arrive en **350 ms au lieu de 200 ms**. Aucune erreur, aucun redémarrage : le symptôme est la **latence**.

**Exemple 2 : 4 threads, limit `1`, nœud d'au moins 4 cœurs libres.** Les 4 threads consomment ensemble 4 ms de temps CPU par milliseconde : le quota de 100 ms est épuisé en **25 ms**, puis le conteneur est suspendu **75 ms**, à chaque période. Une application multithread peut donc être fortement bridée alors que le nœud est peu chargé.

> Ces deux calculs sont simplifiés : ils supposent des cœurs disponibles et ignorent la granularité fine de l'ordonnanceur.

**Exemple 3 : celui de la documentation officielle.** Le conteneur tente d'utiliser 2 CPU avec une limit de 1 :

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: cpu-demo
  namespace: cpu-example
spec:
  containers:
  - name: cpu-demo-ctr
    image: vish/stress
    resources:
      limits:
        cpu: "1"
      requests:
        cpu: "0.5"
    args:
    - -cpus
    - "2"
```

```bash
kubectl create namespace cpu-example
kubectl apply -f https://k8s.io/examples/pods/resource/cpu-request-limit.yaml
kubectl top pod cpu-demo -n cpu-example   # nécessite metrics-server
```

```text
NAME       CPU(cores)   MEMORY(bytes)
cpu-demo   974m         <something>
```

→ Environ 1 CPU utilisé au lieu de 2 : le conteneur est **bridé**, mais reste `Running`.

#### Analogie : le chantier et ses ouvriers

Tu gères un chantier. Chaque journée dure **8 h**, et tu disposes d'un **budget d'heures-homme** par journée. Avec `limits.cpu: "2"`, ce budget équivaut à 2 personnes travaillant toute la journée : 2 × 8 h = **16 heures-homme**.

| Chantier | Kubernetes |
| -------- | ---------- |
| Le chantier | Le conteneur |
| Un ouvrier | Un thread |
| Un poste de travail (un seul ouvrier à la fois) | Un cœur CPU |
| La journée de 8 h | La **période** (100 ms) |
| Le budget d'heures-homme par journée | Le **quota** (`limit × période`) |
| Le total des heures travaillées par **tous** les ouvriers | Le **temps CPU** |
| Budget épuisé : tout le monde s'arrête jusqu'au lendemain | Le **throttling** |

**1. Le temps CPU : on additionne les heures de tous les ouvriers.** On ne compte pas la durée du chantier, mais les heures-homme facturées :

- 1 ouvrier travaille 1 h → **1 heure-homme** ;
- 2 ouvriers travaillent 1 h **en même temps** → **2 heures-homme**, alors qu'il ne s'est écoulé qu'1 h à l'horloge ;
- 1 ouvrier attend une livraison pendant 1 h → **0 heure-homme** (thread en attente du réseau ou du disque).

**2. Le throttling : le budget est épuisé avant la fin de la journée.** Avec la même limit de `2` (16 heures-homme par jour) et assez de postes libres :

| Ouvriers actifs | Budget épuisé après | Arrêt forcé | En CPU (période de 100 ms) |
| --------------- | ------------------- | ----------- | -------------------------- |
| 1 | Jamais (8 heures-homme utilisées) | Aucun | Pas de throttling |
| 2 | 8 h, soit la fin de la journée | Aucun | Pas de throttling |
| 4 | 4 h | **4 h** | 50 ms actif, **50 ms bridé** |
| 8 | 2 h | **6 h** | 25 ms actif, **75 ms bridé** |

→ Plus il y a d'ouvriers, plus le budget fond vite. Ajouter des threads **n'augmente pas** le quota.

**Pourquoi 4 h avec 4 ouvriers et 2 h avec 8 ouvriers ?** Ces durées ne sont pas des règles fixées d'avance : elles résultent d'une division. Le budget est le même (16 heures-homme), mais il est dépensé plus ou moins vite. À chaque heure d'horloge, **chaque ouvrier actif dépense 1 heure-homme** :

| Heure d'horloge | Budget restant avec 4 ouvriers (-4 par heure) | Budget restant avec 8 ouvriers (-8 par heure) |
| --------------- | --------------------------------------------- | --------------------------------------------- |
| Début | 16 | 16 |
| Après 1 h | 12 | 8 |
| Après 2 h | 8 | **0 → arrêt** |
| Après 3 h | 4 | 0 (arrêt) |
| Après 4 h | **0 → arrêt** | 0 (arrêt) |
| De 4 h à 8 h | 0 (arrêt) | 0 (arrêt) |

```text
durée active = budget ÷ nombre d'ouvriers actifs
arrêt forcé  = durée de la journée - durée active

4 ouvriers : 16 ÷ 4 = 4 h actives → 8 - 4 = 4 h d'arrêt
8 ouvriers : 16 ÷ 8 = 2 h actives → 8 - 2 = 6 h d'arrêt
```

**D'où viennent « 50 ms actif, 50 ms bridé » et « 25 ms actif, 75 ms bridé » ?** C'est le même calcul avec les valeurs du noyau : la journée de 8 h devient la période de **100 ms**, et le budget de 16 heures-homme devient le quota de 2 × 100 ms = **200 ms de temps CPU**.

```text
4 threads : 200 ÷ 4 = 50 ms actives → 100 - 50 = 50 ms bridées
8 threads : 200 ÷ 8 = 25 ms actives → 100 - 25 = 75 ms bridées
```

Vu sur l'horloge, période après période (1 caractère = 5 ms, `█` = les threads s'exécutent, `░` = ils sont bridés) :

```text
             0 ms                100 ms               200 ms
2 threads    |████████████████████|████████████████████|
4 threads    |██████████░░░░░░░░░░|██████████░░░░░░░░░░|
8 threads    |█████░░░░░░░░░░░░░░░|█████░░░░░░░░░░░░░░░|
```

- **Actif** : durée d'horloge pendant laquelle les threads s'exécutent, tous **en même temps**.
- **Bridé** : durée d'horloge pendant laquelle ils sont **tous suspendus**, en attendant la recharge du quota.

Dans les trois cas, le temps CPU consommé par période est **identique** : 2 × 100 = 4 × 50 = 8 × 25 = **200 ms**, soit exactement 2 CPU en moyenne. La limit ne fixe donc pas le nombre de threads qui tournent à un instant donné, mais le **total** consommé par période.

> **Conséquence concrète** : avec 8 threads, une requête qui arrive juste après l'épuisement du quota attend environ **75 ms** avant d'être traitée, même si elle ne demande que 1 ms de calcul.

> Ces durées supposent que tous les threads calculent sans pause et que chacun dispose de son cœur. Avec 8 threads sur **4 cœurs** seulement, 4 threads au plus s'exécutent à la fois : le quota dure alors 50 ms, et non 25 ms. De même, si des threads attendent le réseau, le quota s'épuise plus lentement, voire jamais.

**3. Chaque matin, le budget est rechargé.** Il repart à 16 heures-homme ; par défaut, les heures non utilisées la veille **ne sont pas reportées**.

**Retour aux exemples précédents :**

- **Exemple 1** (1 thread, limit `500m`) : le budget est de 4 heures-homme par jour. L'unique ouvrier travaille 4 h, puis s'arrête 4 h. Une tâche de 16 heures-homme se termine au milieu du 4e jour, soit **3,5 journées au lieu de 2** (350 ms au lieu de 200 ms).
- **Exemple 2** (4 threads, limit `1`) : le budget est de 8 heures-homme par jour. Les 4 ouvriers l'épuisent en **2 h**, puis s'arrêtent **6 h** (25 ms actifs, 75 ms bridés).

Trois points à retenir :

- L'arrêt a lieu **même si des postes de travail sont libres** : c'est le budget qui bloque, pas le manque de place.
- Les ouvriers ne sont **pas renvoyés** : ils reprennent le lendemain là où ils s'étaient arrêtés. Le conteneur est ralenti, pas tué.
- La **request** n'est pas ce budget : elle sert à répartir les postes quand **plusieurs chantiers** se les disputent.

#### Plus de threads que de cœurs : contention ou throttling ?

Un cœur n'exécute qu'**un seul thread à la fois**. S'il y a plus de threads que de cœurs, le noyau les fait se relayer très vite : ils **semblent** tourner ensemble, mais chacun avance plus lentement. Sur le chantier, ce sont 4 ouvriers qui se partagent 1 ou 2 postes de travail.

Les deux cas ci-dessous supposent des threads qui calculent sans pause, sur un nœud sans autre charge.

**Cas 1 : 4 threads, 1 cœur.** Le nœud fournit au maximum **100 ms** de temps CPU par période de 100 ms, soit environ 25 ms par thread sans throttling.

| Limit | Quota | Résultat par période |
| ----- | ----- | -------------------- |
| Aucune ou `2` | Aucun ou 200 ms | Quota jamais atteint : **pas de throttling** |
| `1` | 100 ms | Quota atteint en fin de période : pratiquement pas de throttling |
| `500m` | 50 ms | 50 ÷ 1 = 50 ms actif, **50 ms bridé** |

**Cas 2 : 4 threads, 2 cœurs.** Le nœud fournit au maximum **200 ms** de temps CPU par période, soit environ 50 ms par thread sans throttling.

| Limit | Quota | Résultat par période |
| ----- | ----- | -------------------- |
| Aucune ou `2` | Aucun ou 200 ms | Quota atteint au plus tôt en fin de période : pratiquement **pas de throttling** |
| `1` | 100 ms | 100 ÷ 2 = 50 ms actif, **50 ms bridé** |
| `500m` | 50 ms | 50 ÷ 2 = 25 ms actif, **75 ms bridé** |

**Règle générale :**

```text
threads réellement en parallèle = min(threads, cœurs)
durée active = quota ÷ threads réellement en parallèle   (100 ms au maximum)

throttling si limit < min(threads, cœurs)
```

Un thread prêt à calculer peut donc attendre pour deux raisons différentes :

| | Contention | Throttling |
| --- | ---------- | ---------- |
| Le thread attend | Qu'un **cœur se libère** | La **recharge du quota** |
| Sur le chantier | Tous les postes sont occupés | Le budget d'heures est épuisé |
| Un cœur peut-il être libre pendant l'attente ? | Non | **Oui** |
| Augmenter la limit CPU aide ? | Non | **Oui** |
| Autres remèdes | Plus de cœurs, moins de threads | Moins de threads actifs, code moins gourmand |

> **Piège** : une limit de `2` est acceptée sur un nœud à 1 cœur, car le scheduler ne vérifie que les **requests**. Mais sans request définie (ni défaut de LimitRange), Kubernetes y copie la limit : la request vaut alors `2`, et le Pod reste **`Pending`** (`Insufficient cpu`) si aucun autre nœud ne convient.

#### Détecter le throttling

Le throttling n'apparaît **ni dans le statut ni dans les Events** du Pod. `kubectl top` donne un indice (usage proche de la limit), mais c'est une moyenne : de courts pics bridés peuvent passer inaperçus. La preuve se trouve dans les compteurs du cgroup (nœud en **cgroup v2**, image contenant `cat`) :

```bash
kubectl exec <pod> -- cat /sys/fs/cgroup/cpu.max    # "<quota> <période>" en µs, ex. 50000 100000 pour 500m
kubectl exec <pod> -- cat /sys/fs/cgroup/cpu.stat
```

- `nr_periods` : nombre de périodes écoulées ;
- `nr_throttled` : nombre de fois où le conteneur a été bridé ;
- `throttled_usec` : durée totale de bridage, en µs.

Un ratio `nr_throttled / nr_periods` élevé signale une limit trop basse pour la charge. Remèdes : **augmenter ou retirer la limit CPU**, ou réduire le nombre de threads.

#### Et la mémoire ?

Une page mémoire déjà utilisée ne peut pas être « mise en pause » comme un thread. La limit mémoire est donc appliquée **de façon réactive** : si le conteneur cherche à allouer au-delà, le noyau intervient par un OOM kill. En **cgroup v2**, tous les processus du conteneur sont tués ensemble par défaut (`singleProcessOOMKill: false` dans la configuration du kubelet) ; en cgroup v1, un seul processus est visé. Si le **PID 1** est tué et que le conteneur est redémarrable, Kubernetes le redémarre.

| | CPU | Mémoire |
| --- | --- | ------- |
| Dépassement de la **request** | Autorisé si du CPU est libre | Autorisé si de la mémoire est libre, mais le Pod devient **candidat à l'éviction** si le nœud en manque |
| Atteinte de la **limit** | **Throttling** : ralentissement | **OOM kill** : arrêt, puis redémarrage éventuel |
| Symptôme | Latence, Pod toujours `Running` | `OOMKilled`, code de sortie `137` |

> Par défaut, la mémoire **ne se throttle pas** (exception : la fonctionnalité *Memory QoS*, cgroup v2, à configurer explicitement sur le kubelet). Sans limit mémoire, un Pod peut consommer sans borne → instabilité du nœud / évictions. Prudence en multi-tenant.

### Comportement par défaut et patterns recommandés

Kubernetes **ne met aucune** request/limit automatiquement (sauf défauts de namespace via LimitRange). Un Pod sans request/limit peut tout consommer et **affamer** les autres.

| Pattern | Effet | Quand |
| ------- | ----- | ----- |
| Ni requests ni limits | Peut tout consommer ; risqué en cluster partagé | Single-tenant/contrôlé |
| Pas de requests, limits définis | Kubernetes copie la limit dans la request (request = limit), sauf défaut de LimitRange | Capacité réservée au maximum : à choisir **en connaissance de cause** |
| Requests **et** limits | Garanti `request`, bridé au `limit` | Bornes **prévisibles** |
| Requests, **pas** de limits | Garanti une base, peut **burster** sur la capacité libre | Workloads de confiance (souvent recommandé) |

- **Multi-tenant/non fiable** : imposer **requests + limits** (ou politiques de namespace) → évite les abus (ex. crypto-mining).
- **Workloads de confiance** qui doivent burster : requests **sans** limits.

### Enforcer défauts et contraintes

Deux objets **namespacés** :
- **LimitRange** : **défauts** par conteneur + **min/max** par conteneur, Pod ou PersistentVolumeClaim, évalué **à la création** du Pod (nouveaux objets seulement).
- **ResourceQuota** : plafonne le **total** du namespace (requests et limits CPU/mémoire agrégées, stockage, nombre d'objets).

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: cpu-resource-constraint
spec:
  limits:
  - default:          # limit par défaut
      cpu: 500m
    defaultRequest:   # request par défaut
      cpu: 500m
    max:
      cpu: "1"
    min:
      cpu: 100m
    type: Container
```

### Les 3 classes de QoS

Kubernetes attribue à chaque Pod une classe de **Quality of Service**, **déduite** de ses requests et limits CPU/mémoire : on ne la déclare pas soi-même. Elle indique quels Pods risquent le plus d'être sacrifiés quand le nœud manque de ressources.

| Classe | Critères | Risque d'éviction |
| ------ | -------- | ----------------- |
| **Guaranteed** | **Chaque** conteneur a une request **et** une limit, pour le CPU **et** la mémoire, non nulles, avec request = limit | Le plus faible |
| **Burstable** | Pas Guaranteed, mais **au moins un** conteneur a une request ou une limit CPU ou mémoire | Intermédiaire |
| **BestEffort** | **Aucun** conteneur n'a de request ni de limit CPU ou mémoire | Le plus élevé |

Les init containers comptent aussi. Si le Pod définit CPU ou mémoire au niveau du Pod (`spec.resources`, activé par défaut depuis la v1.34), ce sont ces valeurs qui servent de base au critère Guaranteed.

#### Guaranteed

```yaml
    resources:
      requests:
        memory: "200Mi"
        cpu: "700m"
      limits:
        memory: "200Mi"
        cpu: "700m"
```

- Ressources réservées, mais **aucun burst** au-delà des limits.
- Peut obtenir des **cœurs CPU exclusifs** avec la politique CPU `static` du kubelet (il faut alors une request CPU entière).
- **Pas une immunité** : le conteneur est toujours bridé à sa limit CPU, et tué s'il dépasse sa limit mémoire.
- Usage type : bases de données, composants critiques.

> **Piège** : si l'on ne définit que les **limits**, Kubernetes copie leur valeur dans les requests. Un Pod avec seulement des limits CPU **et** mémoire sur chaque conteneur est donc **Guaranteed**.

#### Burstable

```yaml
    resources:
      requests:
        memory: "100Mi"
      limits:
        memory: "200Mi"
```

- Minimum garanti par la request, avec possibilité d'utiliser davantage si le nœud a des ressources libres.
- Sans limit, le conteneur peut consommer jusqu'à la capacité du nœud.
- Usage type : la plupart des applications web et API.

> **Piège** : un Pod de 2 conteneurs, dont un seul a une request mémoire et l'autre rien du tout, est **Burstable**. Un seul conteneur suffit à faire perdre Guaranteed ou BestEffort.

#### BestEffort

```yaml
spec:
  containers:
  - name: app
    image: nginx      # aucun bloc resources
```

- N'utilise que les ressources non affectées aux autres Pods. Exemple : sur un nœud de 16 CPU dont 4 sont attribués à un Pod Guaranteed, il peut tenter d'utiliser les 12 restants.
- Demander uniquement d'autres ressources que CPU et mémoire ne change pas la classe : le Pod reste BestEffort.
- Usage type : tâches non critiques, tests.

#### Vérifier la classe d'un Pod

```bash
kubectl get pod <pod> -o jsonpath='{.status.qosClass}{"\n"}'
kubectl describe pod <pod> | grep "QoS Class"
```

#### QoS et manque de mémoire sur le nœud

Deux mécanismes distincts peuvent intervenir.

**1. Éviction par le kubelet.** L'ordre BestEffort → Burstable → Guaranteed est une bonne **estimation**, mais le kubelet n'utilise pas directement la classe QoS. Il classe les Pods selon :

1. le dépassement ou non de la **request** ;
2. la **priorité** du Pod (`priorityClassName`) ;
3. l'**ampleur du dépassement** par rapport à la request.

En pratique :

- **évincés en premier** : les Pods BestEffort ou Burstable qui **dépassent** leur request ;
- **évincés en dernier** : les Pods Guaranteed et les Burstable **sous** leur request, par priorité croissante.

Exemple, à priorité égale :

| Pod | Request mémoire | Usage | Ordre |
| --- | --------------- | ----- | ----- |
| `batch` (BestEffort) | aucune | 800Mi | 1er (dépasse de 800Mi) |
| `api` (Burstable) | 500Mi | 700Mi | 2e (dépasse de 200Mi) |
| `web` (Burstable) | 500Mi | 300Mi | En dernier (sous sa request) |
| `db` (Guaranteed) | 1Gi | 900Mi | En dernier (sous sa request) |

**2. OOM killer du noyau.** Si la mémoire s'épuise avant que le kubelet ait pu réagir, le noyau tue le conteneur au score le plus élevé. Ici, la classe QoS compte **directement**, car le kubelet fixe un `oom_score_adj` par conteneur :

| Classe | `oom_score_adj` |
| ------ | --------------- |
| Guaranteed | `-997` (très protégé) |
| Burstable | `min(max(2, 1000 - (1000 × request mémoire) / mémoire du nœud), 999)` |
| BestEffort | `1000` (première cible) |

Exemple : un conteneur Burstable demandant 4 GiB sur un nœud de 16 GiB obtient `1000 - 250 = 750`. Plus la request est grande, plus il est protégé.

> **Différence clé** : un conteneur tué par **OOM** peut être redémarré sur place selon la `restartPolicy`. Une **éviction** arrête **tout le Pod** ; un remplaçant n'est créé que si un contrôleur (Deployment, etc.) le gère.

#### Ce que la QoS ne fait pas

- Elle n'intervient **pas** dans la **préemption** : le scheduler se base sur la priorité, pas sur la QoS.
- Elle ne s'applique pas à l'`ephemeral-storage` : l'ordre ci-dessus ne vaut pas en cas de `DiskPressure`.
- Elle est **fixée à la création** : un resize in-place qui changerait la classe est **rejeté**.

### Mises à jour par rapport à la documentation officielle

- **Les 3 classes de QoS** (essentiel pour l'examen et l'éviction) : voir la section [Les 3 classes de QoS](#les-3-classes-de-qos).
- **CPU « compressible » vs mémoire « incompressible »** : le vocabulaire officiel. CPU = compressible (throttling, pas de kill) ; mémoire = incompressible (pas de throttling → OOMKill). C'est *la* distinction à retenir.
- **In-place Pod resize** : activé par défaut depuis la v1.33 (beta), **GA en v1.35**, on peut **modifier requests/limits d'un Pod en marche sans le recréer** (via la sous-ressource `resize` : `kubectl edit pod <pod> --subresource resize` ; le champ `resizePolicy` indique si le conteneur doit redémarrer) — une nouveauté majeure par rapport à l'ancien dogme « les ressources d'un Pod sont immuables ».
- **`ephemeral-storage`** : en plus de `cpu`/`memory`, on peut poser des requests/limits sur le **stockage éphémère** (logs, emptyDir, couche écriture du conteneur) → si la limit est dépassée, c'est le **Pod** qui est **évincé**.
- **`maxLimitRequestRatio`** : le LimitRange peut aussi imposer un **ratio max limit/request** (empêche de demander 100m mais plafonner à 16 CPU, par ex.).
- **ResourceQuota force la cohérence** : si un ResourceQuota impose `requests.cpu`/`limits.memory`, **tout Pod sans ces valeurs est rejeté** à l'admission — sauf si un LimitRange fournit des défauts. D'où l'intérêt de combiner les deux.
- **Extended/scalar resources** : on peut demander des ressources personnalisées (GPU : `nvidia.com/gpu`) de la même manière ; pour celles-ci, request = limit obligatoirement.

### À retenir

- **Request = garantie** (utilisée par le scheduler) ; **limit = plafond** (appliqué au runtime).
- **CPU** : dépassement → **throttling** ; **mémoire** : dépassement → **OOMKilled** (la mémoire ne se bride pas).
- Pod en `Pending` + `Insufficient cpu/memory` = requests trop élevées pour les nœuds → `describe pod`.
- Pattern souvent conseillé : **requests sans limits** (burst) pour les workloads de confiance ; **requests + limits** en multi-tenant.
- **LimitRange** (défauts + min/max par conteneur) vs **ResourceQuota** (total du namespace) → souvent combinés.
- **Nouveautés vs leçon** : les **3 classes de QoS** (Guaranteed/Burstable/BestEffort) et leur **ordre d'éviction** probable (dépassement de la request, puis priorité) ; **in-place resize** (beta 1.33, GA 1.35) ; `ephemeral-storage` ; `maxLimitRequestRatio` ; un ResourceQuota rend requests/limits **obligatoires** (sauf défauts LimitRange).

### Liens utiles

- Concepts Kubernetes (accueil) : https://kubernetes.io/docs/concepts
- Gérer les ressources des conteneurs : https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/
- LimitRange : https://kubernetes.io/docs/concepts/policy/limit-range/
- ResourceQuota : https://kubernetes.io/docs/concepts/policy/resource-quotas/
- Classes de QoS des Pods : https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/
- Configurer la QoS d'un Pod : https://kubernetes.io/docs/tasks/configure-pod-container/quality-service-pod/
- Assigner des ressources CPU (exemple de throttling) : https://kubernetes.io/docs/tasks/configure-pod-container/assign-cpu-resource/
- Éviction sous pression du nœud : https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/
- Quota et période CPU (noyau Linux) : https://docs.kernel.org/scheduler/sched-bwc.html
- Configuration du kubelet : https://kubernetes.io/docs/reference/config-api/kubelet-config.v1beta1/
- Options du kubelet (**option --cpu-cfs-quota-period**) : https://kubernetes.io/docs/reference/command-line-tools-reference/kubelet/