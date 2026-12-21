# Classe de stockage

Ce contenu explore les **classes de stockage** dans Kubernetes, en s'appuyant sur les concepts de **PV**, **PVC** et leur utilisation dans les pods. Comprendre le **provisioning statique** et **dynamique** est essentiel pour une gestion efficace du stockage.

> Les classes de stockage **simplifient la gestion du stockage** en **automatisant le provisioning**. Les concepts restent similaires entre statique et dynamique, mais le **provisioning dynamique** offre la **création automatique de PV**.

### Provisionnement statique — le problème

Le provisionnement statique exige une **configuration manuelle** :
1. Créer d'abord le **disque persistant** sur le cloud provider (ex. Google Cloud) ;
2. Créer **manuellement** la définition du **PV** en utilisant **exactement le même nom de disque**.

→ Chaque application nécessitant du stockage impose de **pré-provisionner le disque** et de créer la config PV correspondante.

Créer d'abord le disque sous-jacent (ex. sur GCP) :
```bash
gcloud compute disks create pd-disk \
  --size 10GB \
  --zone us-east1-b
```

Les 3 fichiers (PV, PVC, Pod) en provisioning statique :
```yaml
# pv-definition.yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-vol1
spec:
  accessModes:
    - ReadWriteOnce
  capacity:
    storage: 500Mi
  csi:                          # ancien champ gcePersistentDisk supprimé en v1.28
    driver: pd.csi.storage.gke.io
    volumeHandle: projects/<projet>/zones/us-east1-b/disks/pd-disk
    fsType: ext4
```

```yaml
# pvc-definition.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: myclaim
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 500Mi
```

```yaml
# pod-definition.yaml
apiVersion: v1
kind: Pod
metadata:
  name: random-number-generator
spec:
  containers:
    - image: alpine
      name: alpine
      command: ["/bin/sh", "-c"]
      args: ["shuf -i 0-100 -n 1 >> /opt/number.out;"]
      volumeMounts:
        - mountPath: /opt
          name: data-volume
  volumes:
    - name: data-volume
      persistentVolumeClaim:
        claimName: myclaim
```

> Le pod référence le PVC via `persistentVolumeClaim.claimName`.

### Provisionnement dynamique Provisioning avec une classe de stockage (la solution)

Le provisionnement dynamique **automatise** la création du stockage. Au lieu de créer les PV manuellement, on utilise une **classe de stockage** qui définit un **provisionneur** (ex. le provisionneur de disque persistant de Google Cloud) pour **créer et attacher automatiquement** un disque à la demande.

**Workflow du provisionnement dynamique** :
1. Créer un objet **StorageClass** (API `storage.k8s.io/v1`) en spécifiant le champ **`provisioner`** (ex. `pd.csi.storage.gke.io`, le pilote CSI de Google qui remplace l'ancien `kubernetes.io/gce-pd`) et d'éventuels paramètres ;
2. Dans le PVC, **référencer la classe de stockage** via le champ **`storageClassName`** ;
3. À la création du PVC, le provisionneur de la classe de stockage **crée dynamiquement un disque**, **génère automatiquement le PV correspondant**, et **lie** le PVC à ce PV.

```yaml
# sc-definition.yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: google-storage
provisioner: pd.csi.storage.gke.io   # remplace l'ancien kubernetes.io/gce-pd
```

```yaml
# pvc-definition.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: myclaim
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: google-storage   # référence la storage class
  resources:
    requests:
      storage: 500Mi
```

```yaml
# pod-definition.yaml
apiVersion: v1
kind: Pod
metadata:
  name: random-number-generator
spec:
  containers:
    - image: alpine
      name: alpine
      command: ["/bin/sh", "-c"]
      args: ["shuf -i 0-100 -n 1 >> /opt/output.txt"]
      volumeMounts:
        - mountPath: /opt
          name: data-volume
  volumes:
    - name: data-volume
      persistentVolumeClaim:
        claimName: myclaim
```

> **Point clé** : avec le provisionnement dynamique, **pas besoin de créer des PV à l'avance** → la classe de stockage s'occupe **automatiquement** de la création du PV quand le PVC est soumis.

### Statique vs dynamique (distinction clé)

| Aspect | provisionnement **statique** | provisionnement **dynamique** |
|--------|---------------------------|----------------------------|
| Création du disque | **Manuelle** (avant) | **Automatique** (par le provisionneur) |
| Création du PV | **Manuelle** | **Automatique** |
| Outil | PV créé à la main | **StorageClass** + `storageClassName` |
| Effort | Élevé, répétitif | Faible, automatisé |

### Multiples classes de stockage (plusieurs niveaux de service)

Un avantage clé : définir différents **niveaux de service (service levels)** selon les besoins de performance et de réplication. Exemple :

| Storage Class | Description |
|---------------|-------------|
| **Silver** | Disques persistants **standard** |
| **Gold** | Disques persistants **SSD** |
| **Platinum** | Disques persistants **SSD** avec **réplication régionale** |

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: silver
provisioner: pd.csi.storage.gke.io   # remplace l'ancien kubernetes.io/gce-pd
parameters:
  type: pd-standard
  replication-type: none
```

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gold
provisioner: pd.csi.storage.gke.io   # remplace l'ancien kubernetes.io/gce-pd
parameters:
  type: pd-ssd
  replication-type: none
```

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: platinum
provisioner: pd.csi.storage.gke.io   # remplace l'ancien kubernetes.io/gce-pd
parameters:
  type: pd-ssd
  replication-type: regional-pd
```

Il suffit ensuite de **spécifier le nom de la classe de stockage** voulue dans le PVC, et Kubernetes provisionne dynamiquement le volume avec les caractéristiques définies.

### Mises à jour par rapport à la documentation officielle

- **Provisionneurs intégrés supprimés** : `kubernetes.io/gce-pd`, `kubernetes.io/aws-ebs`, `kubernetes.io/azure-disk`… ne sont plus implémentés dans Kubernetes (suppression des plugins *in-tree* entre v1.26 et v1.28). On utilise les **pilotes CSI** : `pd.csi.storage.gke.io` (GCE PD), `ebs.csi.aws.com` (AWS), `disk.csi.azure.com` (Azure). Les exemples ont été mis à jour, et les paramètres `type` et `replication-type` restent valables avec le pilote GCE PD.
- **Disque GCP** : un disque `pd-standard` fait au minimum **10 Go**, et un disque zonal se crée avec `--zone` (`--region` sert aux disques régionaux avec `--replica-zones`).
- **StorageClass par défaut** : annotation `storageclass.kubernetes.io/is-default-class: "true"` ; un PVC sans `storageClassName` l'utilise automatiquement.
- **Champs importants** : `reclaimPolicy` (`Delete` par défaut, ou `Retain`), **`volumeBindingMode`** (`Immediate` ou `WaitForFirstConsumer`, recommandé pour respecter la zone du Pod), `allowVolumeExpansion`, `allowedTopologies`.
- **VolumeAttributesClass** (GA en v1.34) : permet de modifier les caractéristiques d'un volume existant (IOPS, débit) sans le recréer, via `volumeAttributesClassName` dans le PVC.
- **Correction** : dans l'exemple de Pod dynamique, le fichier est écrit dans `/opt/output.txt`, car le volume est monté sur `/opt`.

### À retenir

- **provisionnement statique** : disque **et** PV créés **manuellement** avant usage → lourd et répétitif.
- **provisionnement dynamique** : une **classe de stockage** (avec un **provisionneur**) crée **automatiquement** le disque **et** le PV quand un PVC est soumis → pas de PV pré-créés.
- Le PVC référence la classe de stockage via **`storageClassName`**.
- Une objet **StorageClass** utilise `apiVersion: storage.k8s.io/v1`, un champ **`provisioner`** (ex. `pd.csi.storage.gke.io`) et des **`parameters`** (type de disque, réplication).
- **Plusieurs classes de stockage** = plusieurs **niveaux de service** (ex. `Silver/standard`, `Gold/SSD`, `Platinum/SSD régional`).
