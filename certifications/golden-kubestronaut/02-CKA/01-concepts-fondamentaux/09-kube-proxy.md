# Kube Proxy

> Rôle de Kube Proxy dans le réseau Kubernetes : assurer une communication fiable entre les pods et permettre le fonctionnement des **Services** à travers le cluster.

### Le réseau des pods dans Kubernetes

Kubernetes s'appuie sur un **plugin réseau (CNI)**, à installer dans le cluster, qui fournit un **réseau de pods** couvrant tous les nœuds et connectant tous les pods entre eux.

**Le problème des IP de pods** : une application web sur un nœud peut joindre une base de données sur un autre nœud via son **IP de pod**… mais ces IP sont **éphémères** et peuvent changer.

**La solution : le Service.** En exposant la base via un Service (ex. nommé « DB »), l'application web garde une **connexion stable** sans dépendre des IP fluctuantes. Chaque Service reçoit une **IP stable**, et le trafic qui lui est destiné est **automatiquement redirigé** vers le bon pod backend.

> Un **Service** est une **entité virtuelle** : il ne correspond à **aucun conteneur ni interface réseau**. C'est un **objet de l'API** (stocké dans etcd) qui définit un point d'accès stable aux pods sous-jacents.

### Comment fonctionne Kube Proxy

Kube Proxy est un **processus léger** qui tourne sur **chaque nœud** du cluster. Sa fonction clé :
- **Surveiller** les Services et les EndpointSlices,
- **Configurer les règles réseau** qui redirigent le trafic vers les pods correspondants.

Méthode courante : les **règles iptables**.

**Exemple** : si un Service reçoit l'IP `10.96.0.12`, Kube Proxy configure les iptables de chaque nœud pour que **le trafic vers cette IP, sur les ports du Service**, soit **transféré vers l'IP réelle du pod** (ex. `10.32.0.15`). Cette redirection rend les Services **transparents** dans tout le cluster, quel que soit le nœud émetteur.

### Installation de Kube Proxy

1. Télécharger le binaire depuis la page des releases.
2. L'extraire et le lancer comme **service** sur les nœuds.

> Avec **kubeadm**, Kube Proxy est déployé comme **DaemonSet** → garantit **une instance de Kube Proxy sur chaque nœud**, automatiquement.

Exemple de configuration de service :
```bash
wget https://dl.k8s.io/v1.37.4/bin/linux/amd64/kube-proxy

# kube-proxy.service
ExecStart=/usr/local/bin/kube-proxy \
    --config=/var/lib/kube-proxy/config.conf \
    --hostname-override=control # hostname du noeud
```

### Vérifier le déploiement

```bash
kubectl get pods -n kube-system
kubectl get daemonset -n kube-system
```
Ces commandes confirment que Kube Proxy est déployé et fonctionne.

Vérifier le processus et ses options actives :
```bash
ps -aux | grep kube-proxy
```

### Mises à jour par rapport à la documentation officielle

- **Modes de kube-proxy sous Linux** (`--proxy-mode` ou champ `mode` du fichier `KubeProxyConfiguration`) :
  - **`iptables`** : mode **par défaut** en v1.38 lorsqu'aucun mode n'est défini.
  - **`nftables`** : **GA depuis la v1.33**, nécessite un noyau Linux **≥ 5.13**. C'est le successeur recommandé, et une future version doit en faire le défaut (KEP-5343).
  - **`ipvs`** : **déprécié** depuis la v1.35. Il sera **désactivé par défaut en v1.40** (réactivable via la feature gate `KubeProxyIPVS`) et **supprimé en v1.43**. Migrer vers `nftables`.
  - **`userspace`** : **supprimé** (v1.26), à ne plus utiliser.
  - Sous Windows : mode **`kernelspace`**.
- **Définir le mode explicitement** dans la ConfigMap `kube-proxy` (namespace `kube-system`) pour qu'une montée de version ne change pas le backend sans qu'on le remarque.
- **kube-proxy ne « proxifie » plus le trafic** : il observe les **Services** et les **EndpointSlices** via l'API Server, programme le noyau (iptables/nftables/IPVS), puis sort du chemin des données.
- **Configuration par fichier** : la plupart des flags (`--proxy-mode`, `--cluster-cidr`…) sont à remplacer par le fichier `--config` (`KubeProxyConfiguration`, API `kubeproxy.config.k8s.io/v1alpha1`).
- **kube-proxy est optionnel** : certains CNI (ex. Cilium avec eBPF) le remplacent entièrement ; kubeadm permet alors de sauter son installation (`--skip-phases=addon/kube-proxy`).
- **Version des binaires** : les exemples utilisent la **v1.37.4**. La branche 1.37 est maintenue jusqu'au 28 octobre 2027 ; les versions supportées sont listées sur https://kubernetes.io/releases/.

### À retenir

- **Service = IP stable ; Pod = IP éphémère.** Kube Proxy fait le lien entre les deux.
- Un **Service** est une abstraction virtuelle (point d'accès stable), **pas** un conteneur ni une interface réseau.
- **Kube Proxy tourne sur chaque nœud** : il observe les Services et programme les **règles réseau** (**iptables** par défaut, **nftables** recommandé, **IPVS** déprécié) pour rediriger `IP de Service → IP de pod`.
- Avec **kubeadm**, il est déployé en **DaemonSet** dans `kube-system` → un pod par nœud, garanti.
- Vérification : `kubectl get pods -n kube-system` et `kubectl get daemonset -n kube-system`.
- À ne pas confondre : le **DNS du cluster** (CoreDNS) résout le *nom* du Service en IP ; **Kube Proxy** route ensuite cette IP vers le pod.

### Liens utiles

- Page des releases Kubernetes : https://github.com/kubernetes/kubernetes/releases
- Page de téléchargement des releases Kubernetes : https://kubernetes.io/releases/download/, https://dl.k8s.io/
- Référence des flags kube-proxy : https://kubernetes.io/docs/reference/command-line-tools-reference/kube-proxy/
- Concept des Services : https://kubernetes.io/docs/concepts/services-networking/service/
