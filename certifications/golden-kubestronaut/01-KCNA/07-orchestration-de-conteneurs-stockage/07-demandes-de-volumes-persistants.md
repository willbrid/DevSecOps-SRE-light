# Demandes de volumes persistants

Ce contenu explique la création et la gestion des **Persistent Volume Claims (PVC)**, leur relation avec les **Persistent Volumes (PV)**, et l'impact des **reclaim policies**.

**Répartition des rôles** :
- Les **administrateurs** créent les **PV** ;
- Les **utilisateurs** créent les **PVC** pour **demander et utiliser** ce stockage.

**Le processus de binding** :
- Une fois un PVC défini, Kubernetes le **lie automatiquement (bind)** à un PV disponible qui répond à certains critères : **capacité, access modes, volume modes, storage class**, et autres paramètres ;
- **Chaque PVC est lié exclusivement à UN SEUL PV** (relation 1-à-1) ;
- Si **aucun PV compatible** n'existe à la création, le PVC reste à l'état **`Pending`** jusqu'à ce qu'un PV compatible devienne disponible.

> **Points importants** :
- Si **plusieurs PV** correspondent aux critères, on peut utiliser des **labels et selectors** pour garantir le bon volume ;
- Même si le PVC demande **moins** que la capacité du PV (ex. 500Mi sur 1Gi), la **capacité excédentaire n'est PAS allouée** à d'autres claims (elle est « perdue »).

### Créer un PVC

Exemple de PVC nommé `myclaim`, demandant **500Mi** en mode **ReadWriteOnce** (`pvc-definition.yaml`) :
```yaml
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

Déployer :
```bash
kubectl create -f pvc-definition.yaml
```

Vérifier le statut :
```bash
kubectl get persistentvolumeclaim
```

Sortie initiale (avant binding) :
```
NAME      STATUS    VOLUME   CAPACITY   ACCESS MODES
myclaim   Pending
```

> Même si un PVC demande une **portion** du stockage d'un PV (ex. 500Mi sur 1Gi), Kubernetes le **lie** à ce PV si l'**access mode** et les autres conditions correspondent.

Exemple de PV pouvant satisfaire ce PVC :
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-vol
spec:
  accessModes:
    - ReadWriteOnce
  capacity:
    storage: 1Gi
  csi:                          # ancien champ awsElasticBlockStore supprimé en v1.27
    driver: ebs.csi.aws.com
    volumeHandle: <volume-id>
    fsType: ext4
```

Si **aucun PV compatible** n'existe à la création, le PVC reste en **`Pending`** jusqu'à provisionnement d'un PV adapté.

### Supprimer un PVC et les Reclaim Policies

Supprimer un PVC :
```bash
kubectl delete persistentvolumeclaim myclaim
# persistentvolumeclaim "myclaim" deleted
```

**Point crucial** : par défaut, supprimer un PVC **ne supprime PAS automatiquement** le PV associé. Le comportement du PV est déterminé par sa **reclaim policy**.

Les **trois reclaim policies** :

| Reclaim Policy | Description | YAML |
|----------------|-------------|------|
| **Retain** | Le PV est **conservé** même après suppression du PVC. **Nettoyage manuel** par un admin requis. | `persistentVolumeReclaimPolicy: Retain` |
| **Delete** | Le PV est **automatiquement supprimé** quand le PVC est retiré, libérant le stockage sous-jacent. | `persistentVolumeReclaimPolicy: Delete` |
| **Recycle** *(dépréciée)* | Le PV est **nettoyé (scrubbed)** de ses données (`rm -rf`) et rendu **disponible pour réutilisation** par d'autres PVC. Uniquement pour `nfs` et `hostPath` ; la documentation recommande le **provisionnement dynamique** à la place. | `persistentVolumeReclaimPolicy: Recycle` |

Choisir la bonne **reclaim policy** est essentiel pour gérer le **cycle de vie du stockage** : décider si la ressource doit **persister** après la suppression du PVC ou être **supprimée automatiquement**.

### Mises à jour par rapport à la documentation officielle

- **`Recycle` est dépréciée** : la documentation recommande le **provisionnement dynamique** ; `Recycle` ne fonctionne qu'avec `nfs` et `hostPath`. Les PV créés dynamiquement héritent de la politique de la StorageClass (`Delete` par défaut).
- **Exemple de PV mis à jour** : le champ `awsElasticBlockStore` a été supprimé (v1.27) au profit du pilote CSI `ebs.csi.aws.com`.
- **StorageClass par défaut** : si le cluster a une StorageClass par défaut, un PVC sans `storageClassName` déclenche un **provisionnement dynamique** au lieu d'attendre un PV statique. Pour lier un PV statique, utiliser `storageClassName: ""` (et éventuellement `volumeName`).
- **Mode `WaitForFirstConsumer`** : avec cette option de la StorageClass, le PVC reste `Pending` jusqu'à la création d'un Pod qui l'utilise ; c'est normal.
- **Protection contre la suppression** : un PVC utilisé par un Pod n'est pas supprimé immédiatement (finalizer `kubernetes.io/pvc-protection`, statut `Terminating`) ; de même pour un PV lié (`kubernetes.io/pv-protection`).
- **Extension de volume** : si la StorageClass a `allowVolumeExpansion: true`, on peut augmenter `resources.requests.storage` d'un PVC existant (pas le réduire).
- **Format de sortie** : `kubectl delete pvc myclaim` affiche `persistentvolumeclaim "myclaim" deleted`, et `kubectl get pvc` inclut désormais les colonnes `STORAGECLASS`, `VOLUMEATTRIBUTESCLASS` et `AGE`.

### À retenir

- **Répartition** : l'**admin** crée les **PV**, l'**utilisateur** crée les **PVC** pour réclamer du stockage.
- **Binding** : Kubernetes lie automatiquement un PVC à un PV compatible (capacité, access modes, volume modes, storage class) ; relation **1-à-1**.
- Un PVC sans PV compatible reste en **`Pending`** ; la capacité excédentaire d'un PV lié n'est **pas récupérable** par d'autres claims.
- Utiliser **labels et selectors** pour cibler un PV précis quand plusieurs correspondent.
- Un PVC se définit avec `kind: PersistentVolumeClaim`, `accessModes` et `resources.requests.storage`.
- **Reclaim policies** (comportement du PV à la suppression du PVC) : **Retain** (conservé, nettoyage manuel), **Delete** (supprimé auto), **Recycle** (nettoyé et réutilisable, **dépréciée**).

### Liens utiles

- Documentation officielle Kubernetes : https://kubernetes.io/docs/
