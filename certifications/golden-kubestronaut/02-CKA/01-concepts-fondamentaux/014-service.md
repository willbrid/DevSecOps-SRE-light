# Services

> Les Services Kubernetes : abstraction qui fournit un **endpoint réseau stable** devant des Pods éphémères, avec load balancing et découverte par **label selectors**. Types : ClusterIP, NodePort, LoadBalancer.

### Pourquoi un Service ?

Un Service **découple les clients des IP de Pods**, qui sont éphémères : les Pods peuvent être scalés, remplacés ou replanifiés sans casser la connectivité.

**Cas d'usage** — exposer un serveur web externe :
- IP du nœud : `192.168.1.2` ; IP du laptop : `192.168.1.10` ; réseau des pods : `10.244.0.0/16` ; IP du pod : `10.244.0.2`.
- L'IP du pod `10.244.0.2` **n'est pas joignable** depuis le laptop (réseau interne). Depuis le nœud, `curl http://10.244.0.2` fonctionne.
- Plutôt que de faire un SSH sur le nœud à chaque fois, on **expose le Pod via un Service** qui mappe un port du Nœud vers le Pod → c'est le rôle de **NodePort**.

### Les types de Services

| Type | Cas d'usage | Comportement |
| ---- | ----------- | ------------ |
| **ClusterIP** *(défaut)* | Communication **interne** service-à-service | IP interne au cluster, joignable **seulement** dans le cluster |
| **NodePort** | Exposer l'app **en externe** sur un port statique de chaque nœud | Ouvre un port (plage `30000-32767`) sur **chaque** nœud, qui redirige vers le Service |
| **LoadBalancer** | LB externe géré par le **cloud provider** | Provisionne un load balancer cloud qui redirige vers le Service (si le provider le supporte) |

### NodePort en détail — les 3 ports

| Champ | S'applique à | Description |
| ----- | ------------ | ----------- |
| **`targetPort`** | Pod | Port du conteneur où l'app écoute (ex. `80`) |
| **`port`** | Service | Port **virtuel** interne au cluster, utilisé par les autres Services/Pods |
| **`nodePort`** | Nœud | Port ouvert sur **chaque** nœud (plage `30000-32767`) → redirige vers `port` puis `targetPort` |

Exemple : `nodePort: 30008` → le trafic vers `NODE_IP:30008` est transféré vers le `port` du Service, puis vers le `targetPort` du Pod (ex. `80`).

### Manifestes d'exemple

Pod avec labels :
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
  labels:
    app: myapp
    type: front-end
spec:
  containers:
  - name: nginx-container
    image: nginx
    ports:
    - containerPort: 80
```

Service NodePort (le `selector` relie le Service aux Pods via leurs labels) :
```yaml
apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  type: NodePort
  ports:
  - targetPort: 80
    port: 80
    nodePort: 30008
  selector:
    app: myapp
    type: front-end
```

> Règles sur les champs de port :
> - `ports` est un **tableau** (le `-` marque le 1er élément) → un Service peut exposer plusieurs mappings.
> - Seul **`port`** est obligatoire. Si `targetPort` est omis, il prend la valeur de `port`. Si `nodePort` est omis, Kubernetes **alloue automatiquement** un port libre entre `30000` et `32767`.

### Créer et vérifier

```bash
kubectl create -f service-definition.yml
kubectl get services
# myapp-service  NodePort  10.106.127.123  <none>  80:30008/TCP  5m
```

Accès depuis le laptop via n'importe quelle IP de nœud + le `nodePort` :
```bash
curl http://192.168.1.2:30008   # → page nginx
```

### Plusieurs Pods, plusieurs nœuds

- **Load balancing** : quand plusieurs Pods partagent les labels du selector, le Service les inclut **tous** comme endpoints et répartit le trafic. Le comportement dépend du mode de **kube-proxy** :
  - **iptables** : sélection **probabiliste** (apparence aléatoire).
  - **IPVS** : plusieurs algorithmes (round-robin, least-connection…). Mode **déprécié** (désactivé par défaut en v1.40, supprimé en v1.43).
  - **nftables** : sélection probabiliste comme iptables, mais plus performant (GA en v1.33).
- **Sticky sessions** : `sessionAffinity: ClientIP` (défaut : `None`).
- **Multi-nœuds** : le `nodePort` est ouvert sur **tous** les nœuds ; le trafic est routé vers n'importe quel Pod correspondant, où qu'il tourne → `curl` sur `192.168.1.2:30008`, `.3:30008`, `.4:30008` atteint tous le Service.

### Mises à jour par rapport à la documentation officielle

- **Plage NodePort configurable** : si le type est NodePort, le control plane alloue un port dans une plage spécifiée par le flag `--service-node-port-range` (défaut : 30000-32767) — modifiable dans la config du `kube-apiserver`.
- **Un 4e type existe : ExternalName** (mappe le Service vers un nom DNS externe via un enregistrement CNAME, sans proxy ni selector). La documentation officielle compte **4 types** : `ClusterIP`, `NodePort`, `LoadBalancer`, `ExternalName`. Le Service **Headless** (`clusterIP: None`, qui renvoie directement les IP des Pods, utile pour les StatefulSets) n'est **pas un type** à part : c'est une variante de `ClusterIP`.
- **`trafficDistribution`** (routage *topology-aware*, moderne) : `PreferSameZone` garde le trafic dans la zone du client quand un Pod y est disponible, et retombe sur l'ensemble du cluster sinon. `PreferSameNode` (GA en v1.35) privilégie un endpoint du **même nœud**. `PreferClose` est un **alias déprécié** de `PreferSameZone`, conservé pour compatibilité. C'est l'approche recommandée à la place des anciennes *Topology Aware Hints*.
- **3 backends de proxy sous Linux** : **iptables** (défaut en v1.38), **nftables** (GA en v1.33, noyau ≥ 5.13, futur défaut) et **IPVS** (**déprécié** depuis la v1.35, désactivé par défaut en v1.40, supprimé en v1.43). Le mode `userspace` a été supprimé en v1.26.
- **`internalTrafficPolicy` / `externalTrafficPolicy`** : réglables sur `Local` pour ne router que vers les Pods du **nœud local**, ce qui réduit les sauts réseau. `externalTrafficPolicy: Local` préserve en plus l'IP source du client. Sans endpoint local, le trafic est abandonné.
- **EndpointSlices** : les `Endpoints` classiques sont remplacés en interne par les **EndpointSlices** (plus scalables). L'API **`Endpoints` est dépréciée depuis la v1.33** : elle reste utilisable, mais affiche un avertissement. À l'inspection, préférer `kubectl get endpointslices` à `kubectl get endpoints`.
- **LoadBalancer sur site** : sans fournisseur cloud, `EXTERNAL-IP` reste `<pending>` tant qu'aucune implémentation (ex. MetalLB) n'est installée. Le champ `spec.loadBalancerIP` est **déprécié** (utiliser les annotations du fournisseur). `spec.loadBalancerClass` permet de choisir l'implémentation.

### À retenir

- **Service = endpoint stable** devant des Pods éphémères ; découverte par **label selector**, endpoints mis à jour automatiquement.
- **3 types de base** : **ClusterIP** (interne, défaut) ⊂ **NodePort** (port statique sur chaque nœud) ⊂ **LoadBalancer** (LB cloud). Chaque niveau **englobe** le précédent (NodePort crée un ClusterIP ; LoadBalancer alloue aussi un NodePort par défaut, sauf avec `allocateLoadBalancerNodePorts: false`).
- **Trio de ports NodePort** (piège d'examen) : `targetPort` (Pod) ← `port` (Service) ← `nodePort` (Nœud, `30000-32767`). Seul `port` est obligatoire.
- Load balancing selon kube-proxy : **iptables** (probabiliste, défaut) vs **IPVS** (algorithmes, déprécié) — et désormais **nftables** (recommandé).
- **Sticky sessions** : `sessionAffinity: ClientIP`.
- **Nouveautés vs leçon** : plage NodePort configurable via `--service-node-port-range` ; type **ExternalName** (4 types officiels) et variante **Headless** de ClusterIP ; `trafficDistribution: PreferSameZone` pour le routage par zone ; `externalTrafficPolicy: Local` pour préserver l'IP client ; **EndpointSlices** à la place d'Endpoints.

### Liens utiles

- Services (doc Kubernetes) : https://kubernetes.io/docs/concepts/services-networking/service/
- Modes de kube-proxy (iptables, nftables, IPVS) : https://kubernetes.io/docs/reference/networking/virtual-ips/
- Détails NodePort et plages de ports : https://kubernetes.io/docs/concepts/services-networking/service/#nodeport
