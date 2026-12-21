# Volumes

Les conteneurs Docker sont **transitoires (transient)** : conçus pour s'exécuter temporairement, traiter des données, puis être détruits. **Par défaut, toute donnée générée dans un conteneur est perdue** à son arrêt. Pour y remédier, Docker permet d'**attacher un volume** à la création du conteneur, garantissant la **persistance des données** même après sa terminaison.

**Le parallèle avec Kubernetes** : les pods Kubernetes sont également **éphémères**. Quand un pod traite des données puis est supprimé, ses données sont **perdues** sauf si un **volume est attaché**. Les volumes garantissent que les données essentielles restent disponibles après la fin de vie du pod.

### Exemple simple de volume dans Kubernetes (hostPath)

**Scénario** : sur un cluster mono-nœud, un pod génère un nombre aléatoire entre 0 et 100 et l'écrit dans `/opt/number.out`. Sans volume, ce fichier serait perdu à la suppression du pod. On crée donc un volume pour **conserver** le nombre généré.

Ici, on utilise un **répertoire de l'hôte** comme support de stockage : le volume utilise le répertoire **`/data`** du nœud, monté vers **`/opt`** dans le conteneur.

```yaml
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
    hostPath:
      path: /data
      type: Directory
```

**Décomposition (point essentiel)** :
- Le conteneur exécute une image **Alpine** qui lance la commande `shuf` pour générer un nombre aléatoire, ajouté à `/opt/number.out` ;
- **`volumeMounts`** : monte le `data-volume` à **`/opt`** dans le conteneur (où le fichier est écrit) ;
- **`volumes`** : définit le `data-volume` via le répertoire **`/data`** de l'hôte (`hostPath`).

> Même si le pod est supprimé, le fichier contenant le nombre aléatoire **reste stocké sur l'hôte** → les données sont préservées.

### Considérations pour les clusters multi-nœuds

Le volume **`hostPath`** fonctionne bien en environnement **mono-nœud**, mais **n'est PAS recommandé** pour les clusters **multi-nœuds** :
- Les pods planifiés sur **différents nœuds** référenceraient chacun leur **propre répertoire `/data` local** → **incohérence des données (data inconsistency)**.
- Pour un stockage **cohérent et partagé** entre nœuds, il faut utiliser une **solution de stockage externe et répliquée**.

> Utiliser `hostPath` en multi-nœuds mène à l'incohérence des données. Toujours privilégier une **solution de stockage externe** pour les environnements nécessitant un stockage partagé.

### Les options de stockage supportées

Kubernetes supporte de nombreuses options :
- **Types intégrés encore disponibles** : NFS (Network File System), iSCSI, Fibre Channel, `hostPath`, `local`, `emptyDir`, `configMap`, `secret`… ;
- **Via des pilotes CSI** : CephFS / Ceph RBD, OpenEBS, Longhorn, Portworx, NetApp… et le **stockage cloud public** : AWS EBS, Azure Disk/File, Google Persistent Disk.

> Les anciens plugins intégrés (*in-tree*) GlusterFS, Flocker, ScaleIO, et les plugins cloud `awsElasticBlockStore`, `azureDisk`, `gcePersistentDisk`… ont été **supprimés** au profit des pilotes **CSI**.

#### Exemple avec AWS EBS

Pour utiliser un volume **AWS Elastic Block Store** au lieu de `hostPath`, on passe aujourd'hui par le **pilote CSI** `ebs.csi.aws.com` (le champ intégré `awsElasticBlockStore` a été **supprimé en v1.27**). Le volume EBS existant est décrit dans un **PersistentVolume** (voir les leçons suivantes) :
```yaml
csi:
  driver: ebs.csi.aws.com
  volumeHandle: <volume-id>
  fsType: ext4
```

On spécifie le **pilote CSI**, l'**ID du volume** (`volumeHandle`) et le **type de système de fichiers** (`ext4`). Le Pod référence ensuite ce stockage via un **PersistentVolumeClaim**, ce qui permet à Kubernetes de gérer le stockage sur **AWS EBS**, une solution externe **scalable et fiable**.

### Mises à jour par rapport à la documentation officielle

- **Plugins intégrés supprimés** : `awsElasticBlockStore` (v1.27), `azureDisk` (v1.27), `gcePersistentDisk` (v1.28), `cinder` (v1.26), `glusterfs` (v1.26), `flocker` et `scaleIO`, ainsi que les plugins intégrés `cephfs` et `rbd` (v1.31). Il faut utiliser les **pilotes CSI** correspondants (l'exemple EBS a été mis à jour).
- **`hostPath` et sécurité** : la documentation recommande d'éviter `hostPath` (accès au système de fichiers du nœud, risque d'évasion) ; le niveau **`baseline`** des Pod Security Standards l'interdit. Pour un stockage local au nœud, préférer les volumes **`local`** via un PV.
- **Valeurs de `type`** pour `hostPath` : `""`, `DirectoryOrCreate`, `Directory`, `FileOrCreate`, `File`, `Socket`, `CharDevice`, `BlockDevice`. Avec `type: Directory`, le Pod échoue si `/data` n'existe pas.
- **Volumes éphémères** : `emptyDir` (y compris `medium: Memory`), volumes **projetés** (`projected`), volumes éphémères **génériques** (PVC créé avec le Pod) et volumes **image** (`image`, monter le contenu d'une image OCI en lecture seule, bêta).
- **Utiliser plutôt un PVC** : la pratique recommandée est de référencer un **PersistentVolumeClaim** dans le Pod plutôt que de décrire le stockage directement.

### À retenir

- Les pods sont **éphémères** : sans volume, les données sont **perdues** à la suppression → le **volume** assure la **persistance** (même principe que Docker).
- Un volume se définit dans `spec.volumes` et se monte dans le conteneur via **`volumeMounts`** (`mountPath` + `name`).
- **`hostPath`** utilise un répertoire du **nœud** → OK en **mono-nœud**, mais **déconseillé en multi-nœuds** (incohérence des données entre nœuds).
- Pour du stockage **partagé et cohérent** en multi-nœuds : solutions **externes/répliquées** (NFS, GlusterFS, CephFS…) ou **cloud** (AWS EBS, Azure Disk, Google Persistent Disk).
- Exemple cloud : pilote **CSI** `ebs.csi.aws.com` avec `volumeHandle` et `fsType` (l'ancien champ `awsElasticBlockStore` est supprimé).

### Liens utiles

- Documentation officielle Kubernetes (options de stockage) : https://kubernetes.io/docs/
