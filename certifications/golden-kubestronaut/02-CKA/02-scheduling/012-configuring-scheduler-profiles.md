# Configurer Scheduler Profiles

> Le cycle de vie du scheduler, ses **points d'extension** (plugins), la gestion de la priorité, et le **multi-profile scheduler** : faire cohabiter plusieurs comportements de scheduling dans **un seul** process.

### Rappel : comment un Pod est placé

Quand un Pod est créé, le scheduler suit 4 étapes :
1. Le Pod entre dans la **file de scheduling** ; les Pods sont triés par **priorité**.
2. **Filtering** : écarte les nœuds incapables de faire tourner le Pod (ressources/contraintes).
3. **Scoring** : les nœuds restants sont notés par les plugins de scoring.
4. **Binding** : le scheduler choisit le nœud le mieux noté, le binder effectue le bind.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: simple-webapp-color
spec:
  priorityClassName: high-priority
  containers:
  - name: simple-webapp-color
    image: simple-webapp-color
    resources:
      requests:
        memory: "1Gi"
        cpu: "10"
```

→ Seuls les nœuds avec ≥ 10 CPU passent le **Filter** ; si deux passent, le **scoring** (ex. préférer le nœud avec le plus de CPU restant) départage, puis le **Binder** finalise.

### Priorité et PriorityClass

- L'ordre dans la **file** dépend de la priorité.
- Une **PriorityClass** attribue une priorité numérique.

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 1000000
globalDefault: false
description: "Very high priority for critical pods"
```

### Phases et plugins

Le scheduler est un **framework** exposant des **points d'extension** (phases) auxquels on attache des plugins.

| Groupe de phase | Points d'extension |
| --------------- | ------------------ |
| Queueing | `QueueSort` |
| Pre-filtering & filtering | `PreFilter`, `Filter`, `PostFilter` |
| Scoring & reservation | `PreScore`, `Score`, `Reserve` |
| Admission & binding | `Permit`, `PreBind`, `Bind`, `PostBind` |

Plugins courants :

| Plugin | Point(s) | Rôle |
| ------ | -------- | ---- |
| `PrioritySort` | `QueueSort` | Trie les Pods par priorité dans la file |
| `NodeResourcesFit` | `Filter`, `Score` | Écarte les nœuds sans ressources suffisantes, puis note selon la dispo |
| `NodeName` | `Filter` | Force le nœud indiqué par `nodeName` |
| `NodeUnschedulable` | `Filter` | Écarte les nœuds marqués `Unschedulable` (cordon) |
| `ImageLocality` | `Score` | Préfère les nœuds ayant déjà l'image |
| `DefaultBinder` | `Bind` | Effectue le bind final |

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  nodeName: controlplane      # le plugin NodeName restreint à ce nœud
  containers:
  - name: nginx
    image: nginx:stable
```

Nœud cordonné (`Unschedulable: true`) → le filtre `NodeUnschedulable` empêche tout nouveau Pod d'y atterrir.

> **Les plugins de scoring ne rejettent pas** les nœuds : ils n'influencent que l'**ordre relatif** des candidats. `ImageLocality` préfère un nœud ayant l'image, mais s'il n'y en a pas, le scheduler choisit quand même le meilleur nœud disponible.

### Extensibilité

- Le **Scheduling Framework** expose de nombreux points d'extension → logique custom à presque chaque étape.
- Un plugin peut être enregistré sur **plusieurs** points (ex. `NodeResourcesFit` en `Filter` **et** `Score`).
- On peut **remplacer** des plugins intégrés ou modifier leur config pour ajuster les décisions.

### Multiple schedulers vs multi-profile

- **Historiquement** : plusieurs binaires de scheduler, chacun un process séparé avec son `schedulerName` → surcharge opérationnelle.
- Risque de **race conditions** : deux schedulers évaluent le même Pod et se disputent le bind.

### Multi-profile scheduler (un binaire, plusieurs profils)

Depuis **Kubernetes 1.18**, un **seul** binaire de scheduler supporte **plusieurs profils**. Chaque profil :
- se comporte comme un scheduler indépendant avec son **`schedulerName`** ;
- a sa propre config et son ordre de plugins ;
- tourne dans le **même process** → moins de surcharge, moins de races.

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
- schedulerName: my-scheduler-2
  plugins:
    score:
      disabled:
      - name: TaintToleration
      enabled:
      - name: MyCustomPluginA
      - name: MyCustomPluginB

- schedulerName: my-scheduler-3
  plugins:
    score:
      disabled:
      - name: PreScorePluginA
      - name: ScorePluginB

- schedulerName: default-scheduler
  # les plugins par défaut s'appliquent sauf override
```

**Par profil**, on peut : activer/désactiver des plugins par point d'extension ; remplacer un plugin intégré ; configurer des chaînes de plugins différentes → chaque `schedulerName` applique sa propre politique. (Dans `my-scheduler-2` : `TaintToleration` désactivé en scoring, deux plugins custom activés.)

### Mises à jour par rapport à la documentation officielle

- **`nodeName` court-circuite le scheduler** : la leçon range `NodeName` parmi les plugins `Filter`, mais en pratique un Pod avec `spec.nodeName` renseigné est **assigné directement** sans passer par le cycle filtering/scoring — le kubelet du nœud l'exécute et peut le rejeter si les ressources manquent. Le plugin `NodeName` n'intervient que pour les Pods qui, eux, passent par le scheduler.
- **Disabler tous les plugins d'une phase** : on peut écrire `disabled: - name: "*"` pour couper tous les plugins d'un point d'extension avant d'activer les siens — pratique pour un profil entièrement custom.
- **`pluginConfig` par profil** : au-delà d'activer/désactiver, chaque profil peut **paramétrer** un plugin via la section `pluginConfig` (ex. régler la stratégie de `NodeResourcesFit` : `LeastAllocated`, `MostAllocated`, etc.).
- **Contrainte sur les profils** : tous les profils d'un même binaire doivent garder le **même plugin `QueueSort`** (et sa config) — la file de scheduling est partagée. À connaître quand on compose plusieurs profils.
- **Points d'extension additionnels** : le framework expose aussi `Sort`/`PreEnqueue` et surtout `MultiPoint` (qui active un plugin sur tous ses points d'un coup), simplifiant la config moderne.
- **Version d'API** : `kubescheduler.config.k8s.io/v1` est la version stable (GA depuis 1.25) ; les anciens exemples en `v1beta1`/`v1beta2` sont à migrer.

### À retenir

- **4 phases** : Queueing → Filtering → Scoring → Binding ; chacune expose des **points d'extension** pour des plugins.
- **Filter rejette, Score classe** : un plugin de scoring ne supprime jamais un nœud, il ne fait que pondérer.
- Un plugin peut servir à **plusieurs** phases (`NodeResourcesFit` = Filter + Score).
- **Multi-profile (≥ 1.18)** = plusieurs `schedulerName` dans **un seul** binaire → moins d'overhead et moins de **race conditions** qu'avec des process séparés.
- Par profil : `plugins.<phase>.enabled/disabled` pour composer la chaîne ; `pluginConfig` pour paramétrer ; `QueueSort` **commun** à tous les profils.
- **Points modernes** : `nodeName` contourne le scheduler ; `disabled: "*"` ; `MultiPoint` ; API GA `kubescheduler.config.k8s.io/v1`.

### Liens utiles

- Concepts Kubernetes (accueil) : https://kubernetes.io/docs/concepts
- Scheduling Framework : https://kubernetes.io/docs/concepts/scheduling-eviction/scheduling-framework/
- Configuration du scheduler (profils, KubeSchedulerConfiguration) : https://kubernetes.io/docs/reference/scheduling/config/
- KEP-1451 (multi-scheduling-profiles) : https://github.com/kubernetes/enhancements/tree/master/keps/sig-scheduling/1451-multi-scheduling-profiles
