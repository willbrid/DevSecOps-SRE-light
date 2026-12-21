# CNI dans Kubernetes

Ce contenu explique comment Kubernetes utilise le **CNI (Container Network Interface)** pour configurer les **plugins réseau** des conteneurs.

### « Le CNI définit les responsabilités des container runtimes »

Le **CNI** n'est pas un logiciel, c'est une **norme (une spécification)** — un ensemble de règles écrites. Cette norme dit essentiellement : *« Voici ce qu'un système qui gère des conteneurs doit faire pour configurer le réseau, et voici comment il doit dialoguer avec les plugins. »*

Autrement dit, le CNI **répartit les rôles** : <br>
--- **Ce que le runtime doit faire** : créer le conteneur, créer son network namespace, puis appeler un plugin.<br>
--- **Ce que le plugin doit faire** : configurer concrètement le réseau (IP, interfaces, routes).

C'est un **contrat** entre les deux parties. Tant que chacun respecte le contrat, n'importe quel plugin (Calico, Flannel, Weave…) fonctionne avec n'importe quel runtime.

- **Kubernetes crée les network namespaces des conteneurs**

Un **network namespace** est un **espace réseau isolé** fourni par le noyau Linux. Chaque conteneur reçoit le sien : c'est comme lui donner sa propre « pile réseau » privée (ses propres interfaces, sa propre table de routage, sa propre IP), séparée de celle des autres.

→ Kubernetes (via le runtime) crée cette « bulle réseau vide » pour chaque conteneur. Mais à ce stade, elle est **vide** : pas encore d'IP, pas encore de connectivité.

- **Kubernetes relie les network namespaces aux plugins réseau appropriés**

C'est ici qu'intervient le **plugin CNI**. La bulle réseau étant vide, il faut la **connecter** au réseau du cluster. Le plugin s'en charge :<br>
--- il crée une **paire veth** (le câble virtuel) reliant le namespace au bridge du nœud ;<br>
--- il **assigne une IP** au conteneur ;<br>
--- il configure les **routes**.

→ « Relier au plugin » = confier au bon plugin la tâche de **remplir et connecter** cette bulle réseau.

- **Un composant dédié crée d'abord les conteneurs, puis invoque le plugin CNI**

C'est la **chronologie (l'ordre des opérations)**, point important :

1. **D'abord** : le composant (le container runtime, ex. **containerd**) crée le **conteneur** et son **network namespace** vide ;
2. **Ensuite** : il **invoque (appelle)** le plugin CNI indiqué dans le fichier de configuration (ex. `10-bridge.conf`), en lui passant les infos du conteneur (nom, namespace) ;
3. Le plugin fait alors le travail réseau (IP, veth, routes).

→ **Le réseau est configuré APRÈS la création du conteneur, pas pendant.** Le runtime ne configure jamais le réseau lui-même : il **délègue** systématiquement cette tâche au plugin.

- **Une analogie pour tout relier**

Imaginons la construction d'un appartement dans un immeuble :<br>
--- Le **CNI** = le **règlement de copropriété** qui dit qui fait quoi (« le promoteur construit l'appartement vide, l'électricien branche l'électricité »).<br>
--- Le **container runtime** = le **promoteur** : il construit l'appartement (le conteneur) avec des **pièces vides mais sans électricité** (le network namespace vide).<br>
--- Le **plugin CNI** = l'**électricien** : une fois l'appartement construit, on **l'appelle** pour tirer les câbles et brancher le courant (assigner l'IP, créer la veth, poser les routes).<br>
--- L'**ordre** compte : on construit d'abord, on branche ensuite.

### Configuration du CNI (kubelet avant 1.24, container runtime aujourd'hui)

Avant Kubernetes **1.24**, c'était le **kubelet** qui configurait le plugin CNI (options `--network-plugin=cni`, `--cni-bin-dir`, `--cni-conf-dir`). Ces options ont été **supprimées avec le dockershim en v1.24** : aujourd'hui, c'est le **container runtime** (containerd, CRI-O) qui lit la configuration CNI et invoque le plugin lorsque le kubelet lui demande de créer le sandbox du Pod (appel CRI `RunPodSandbox`).

Le kubelet se contente désormais de parler au runtime via le CRI :

```plaintext
ExecStart=/usr/local/bin/kubelet \
    --config=/var/lib/kubelet/kubelet-config.yaml \
    --container-runtime-endpoint=unix:///var/run/containerd/containerd.sock \
    --kubeconfig=/var/lib/kubelet/kubeconfig \
    --v=2
```

Les répertoires CNI sont définis dans la configuration du runtime. Exemple pour **containerd 2.x** (`/etc/containerd/config.toml`) :

```toml
[plugins."io.containerd.cri.v1.runtime".cni]
  bin_dirs = ["/opt/cni/bin"]
  conf_dir = "/etc/cni/net.d"
```

Les valeurs par défaut restent :
- **`/opt/cni/bin`** : répertoire des **binaires** (exécutables) des plugins supportés (ex. **bridge, host-local, loopback, flannel**) ;
- **`/etc/cni/net.d`** : répertoire des **fichiers de configuration**, lus par le runtime pour déterminer quel plugin utiliser.

Commandes utiles :

```bash
ls /opt/cni/bin                               # lister les exécutables des plugins CNI
ls /etc/cni/net.d                             # lister les fichiers de configuration CNI
grep -A3 "cni" /etc/containerd/config.toml    # voir les répertoires CNI de containerd
```

> **Point important** : si **plusieurs fichiers** de configuration existent dans le répertoire, le runtime sélectionne le **premier par ordre alphabétique**. Un fichier courant est **`10-bridge.conf`** (ou `10-calico.conflist`, `05-cilium.conflist`…).

### Exemple de configuration bridge

Exemple de fichier de configuration bridge (`10-bridge.conf`) conforme au standard CNI :

```json
{
  "cniVersion": "0.2.0",
  "name": "mynet",
  "type": "bridge",
  "bridge": "cni0",
  "isGateway": true,
  "ipMasq": true,
  "ipam": {
    "type": "host-local",
    "subnet": "10.22.0.0/16",
    "routes": [
      { "dst": "0.0.0.0/0" }
    ]
  }
}
```

Afficher son contenu :

```bash
cat /etc/cni/net.d/10-bridge.conf
```

**Composants clés du fichier (point essentiel)** :
- **`"bridge"`** : nom de l'interface bridge (ici **`cni0`**) ;
- **`"isGateway"`** : détermine si le bridge doit avoir une IP pour servir de **passerelle (gateway)** ;
- **`"ipMasq"`** : configure l'**IP masquerading** (règles NAT) pour le trafic sortant ;
- **`"ipam"`** : gestion des adresses IP (**IP Address Management**) :
  - **`"type": "host-local"`** : gestion locale des IP ;
  - **`"subnet"`** : plage IP allouée aux pods (ex. `10.22.0.0/16`) ;
  - **`"routes"`** : définit le routage par défaut.

> **Attention** : modifier les paramètres **IPAM** avec prudence — une mauvaise configuration peut provoquer des **conflits réseau** ou rendre les pods **inaccessibles**.

> **Alternative** : on peut basculer le type IPAM sur **`"dhcp"`** pour utiliser un serveur DHCP externe pour l'allocation des IP (au lieu de `host-local`).

### Mises à jour par rapport à la documentation officielle

- **Options du kubelet supprimées** : `--network-plugin`, `--cni-bin-dir` et `--cni-conf-dir` ont été retirées en **v1.24** avec le dockershim ; `--container-runtime=remote` (supprimée en v1.27) et `--image-pull-progress-deadline` ont aussi disparu. La configuration CNI relève désormais du **container runtime** (la section a été réécrite).
- **Version de la spécification** : les configurations actuelles utilisent **`cniVersion: "1.0.0"`** (ou `1.1.0`) et le format **`.conflist`** (liste de plugins chaînés, ex. `bridge` + `portmap` + `bandwidth`). La version `0.2.0` de l'exemple est ancienne mais encore acceptée par la plupart des plugins.
- **Installation des plugins** : la plupart des CNI (Calico, Cilium, Flannel) sont déployés comme **DaemonSet**, qui copient eux-mêmes leurs binaires dans `/opt/cni/bin` et leur fichier dans `/etc/cni/net.d`.
- **Nœud `NotReady`** : tant qu'aucune configuration CNI n'est présente, le runtime signale `NetworkReady=false` et le nœud reste `NotReady` (`container runtime network not ready: cni plugin not initialized`).
- **Plugin `dhcp`** : il nécessite un démon `dhcp` en cours d'exécution sur le nœud ; il est rarement utilisé dans Kubernetes.

### À retenir

- Le **CNI** définit les responsabilités du runtime ; Kubernetes crée les namespaces et **invoque le plugin** CNI selon la config (JSON).
- Depuis la v1.24, c'est le **container runtime** (containerd, CRI-O) qui invoque le plugin CNI, avec les répertoires **`/opt/cni/bin`** (binaires) et **`/etc/cni/net.d`** (configs). Les anciennes options du kubelet (`--network-plugin`, `--cni-bin-dir`, `--cni-conf-dir`) ont été supprimées.
- Si plusieurs configs existent, le runtime prend la **première par ordre alphabétique** (ex. `10-bridge.conf`).
- Un fichier CNI définit : le **type** de plugin (`bridge`), le nom du bridge (`cni0`), `isGateway`, `ipMasq` (NAT), et la section **`ipam`** (`host-local` ou `dhcp`, `subnet`, `routes`).
- Prudence avec l'**IPAM** : erreurs = conflits ou pods inaccessibles.

### Liens utiles

- Documentation officielle Kubernetes : https://kubernetes.io/docs/
