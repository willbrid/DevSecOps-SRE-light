# Services ClusterIP

> Le Service de type **ClusterIP** : fournit une IP interne **stable** et un nom DNS pour load-balancer le trafic vers un groupe de Pods à l'intérieur du cluster.

### Pourquoi ClusterIP ?

Une application full-stack fait tourner **plusieurs ensembles de Pods** : front-end web, back-end, cache mémoire (Redis), base de données persistante (MySQL). Chaque Pod reçoit une IP, mais **ces IP sont éphémères** → s'appuyer sur l'IP d'un Pod individuel est fragile.

**Le problème** : un Pod front-end en `10.244.0.3` doit appeler le back-end. Quel Pod back-end cibler ? Qui décide ? → Le **Service** regroupe un ensemble de Pods et expose une **interface stable** (une ClusterIP + un nom DNS) que les autres Pods utilisent pour joindre ce groupe de façon fiable.

Principe : on crée un Service pour le back-end, un pour Redis, un pour la base, etc. Les requêtes vers un Service sont **load-balancées** entre les Pods correspondants (les *endpoints*) par **kube-proxy**. Cela permet aux microservices de **scaler, bouger ou être remplacés** sans casser la communication interne.

> **ClusterIP est le type par défaut** et n'est joignable **que depuis l'intérieur** du cluster. On peut donc **omettre `type: ClusterIP`** dans le manifeste.

### Manifeste ClusterIP

```yaml
apiVersion: v1
kind: Service
metadata:
  name: back-end
spec:
  type: ClusterIP          # optionnel ; ClusterIP est le défaut
  ports:
    - port: 80             # port exposé par le Service dans le cluster
      targetPort: 80       # port du pod/conteneur
  selector:
    app: myapp
    type: back-end
```

Le Pod ciblé doit porter des **labels correspondants** au `selector` :
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
  labels:
    app: myapp
    type: back-end
spec:
  containers:
    - name: nginx-container
      image: nginx
      ports:
        - containerPort: 80
```

### Appliquer et vérifier

```bash
kubectl apply -f pod.yaml
kubectl apply -f service.yaml
kubectl get services
kubectl describe service back-end
```

**Résolution DNS** : depuis n'importe quel Pod du **même namespace**, on joint le Service par son **nom court** `back-end`. Pour le nom pleinement qualifié (**FQDN**) :
`back-end.<namespace>.svc.cluster.local` → pour `default` : `back-end.default.svc.cluster.local`.

### Champs du manifeste (en un coup d'œil)

| Champ | Rôle | Exemple |
| ----- | ---- | ------- |
| `spec.type` | Type de Service (exposition) | `ClusterIP` |
| `spec.ports.port` | Port exposé par le Service dans le cluster | `80` |
| `spec.ports.targetPort` | Port du pod/conteneur qui reçoit le trafic | `80` |
| `spec.selector` | Labels des Pods qui « backent » le Service | `app: myapp`, `type: back-end` |

### Comment le trafic atteint les Pods

- Le Service définit une **ClusterIP stable** + un **nom DNS**.
- **kube-proxy** configure les règles réseau sur les nœuds pour rediriger le trafic du Service vers l'un des **endpoints** (Pods correspondants).
- kube-proxy gère la **répartition de charge** ; l'algorithme dépend de son **mode**.

### Mises à jour par rapport à la documentation officielle

- **Le mode `userspace` n'existe plus** : le mode --proxy-mode=userspace a été déprécié il y a une décennie et entièrement supprimé en 1.26. Aujourd'hui, kube-proxy est un générateur de règles : il observe l'API server pour les Services et EndpointSlices, puis programme le noyau — chaînes iptables, tables IPVS, ou désormais sets nftables — et sort du chemin des données.
- **Nouveau mode `nftables`** (le plus moderne) : le mode nftables est GA depuis la v1.33 et nécessite un noyau Linux 5.13 ou plus récent. Quand aucun mode n'est défini, kube-proxy utilise le défaut recommandé, qui est iptables en v1.38 (dernière version, décembre 2026), et la documentation indique qu'une future version fera de nftables le défaut.
- **IPVS en voie de disparition** : le mode ipvs de kube-proxy est déprécié depuis la v1.35 (KEP-5495) — désactivé par défaut en v1.40 et supprimé en v1.43 ; le remplacement recommandé est le mode nftables. Si vous êtes en Kubernetes 1.36+ avec un noyau 5.13+ et le mode ipvs, Kubernetes recommande de passer au mode nftables de kube-proxy.
- **Conseil pratique** : définir le mode explicitement sur chaque cluster, pour qu'une mise à niveau ne change pas le backend sans que vous le remarquiez.
- **EndpointSlices** : les endpoints d'un Service sont gérés en interne par les **EndpointSlices** (plus scalables que les anciens objets `Endpoints`, dont l'API est **dépréciée depuis la v1.33** mais toujours utilisable) → `kubectl get endpointslices -l kubernetes.io/service-name=back-end`.
- **Plage des ClusterIP** : les IP viennent de `--service-cluster-ip-range` (API Server). Depuis la v1.33 (GA), cette plage peut être **étendue à chaud** grâce aux objets **`ServiceCIDR`** (`kubectl get servicecidrs`) et `IPAddress`.
- **Dual-stack** : `spec.ipFamilyPolicy` (`SingleStack`, `PreferDualStack`, `RequireDualStack`) et `spec.ipFamilies` permettent d'attribuer une ClusterIP IPv4 et/ou IPv6.
- **Headless** : pour obtenir directement les IP des Pods **sans** ClusterIP (utile avec Redis/StatefulSets), mettre `clusterIP: None` (Service *headless*). Ce n'est pas un type à part : c'est une variante de `ClusterIP`.
- **`clusterIP` immuable** : on peut choisir une IP précise dans `spec.clusterIP` (elle doit appartenir à la plage du Service), mais elle **ne peut plus être modifiée** après la création, sauf en recréant le Service.
- **`targetPort` nommé** : `targetPort` accepte aussi le **nom** d'un port du conteneur (ex. `targetPort: http` avec `ports: - name: http, containerPort: 80`). On peut ainsi changer le port du Pod sans toucher au Service.
- **Création impérative** (gain de temps à l'examen) : `kubectl expose pod myapp-pod --name back-end --port 80 --target-port 80`, ou `kubectl create service clusterip back-end --tcp=80:80`. Attention : cette seconde commande utilise le selector `app=back-end`, à ajuster si les labels sont différents.
- **Routage interne** : `spec.internalTrafficPolicy: Local` limite le trafic aux endpoints du **même nœud** que le client. `spec.trafficDistribution` (`PreferSameZone`, `PreferSameNode` GA en v1.35 ; `PreferClose` est un alias déprécié) privilégie les endpoints proches, avec repli sur tout le cluster.
- **Affinité de session** : `spec.sessionAffinity: ClientIP` (défaut `None`), avec `sessionAffinityConfig.clientIP.timeoutSeconds` (défaut **10800 s**, soit 3 h).
- **DNS** : le suffixe `cluster.local` est la valeur **par défaut** du domaine du cluster (configurable via `clusterDomain` dans la configuration du kubelet et dans CoreDNS). Pour tester depuis un Pod : `kubectl run tmp --rm -it --image busybox -- nslookup back-end`.

### À retenir

- **ClusterIP = type par défaut**, joignable **uniquement dans le cluster** → `type: ClusterIP` est optionnel.
- Un Service offre une **IP stable + nom DNS** devant un groupe de Pods sélectionnés par **labels** ; les endpoints se mettent à jour automatiquement.
- **Toujours joindre un groupe de Pods par le nom du Service**, jamais par l'IP d'un Pod individuel (éphémère).
- **DNS** : nom court dans le même namespace (`back-end`), sinon FQDN `back-end.<ns>.svc.cluster.local`.
- `port` = port du Service ; `targetPort` = port du Pod (si omis, `targetPort` = `port`).
- **kube-proxy** programme le réseau (il ne « proxifie » plus vraiment).
- **Nouveautés vs leçon** : mode `userspace` **supprimé** (depuis 1.26) ; **nftables** GA (1.33, noyau 5.13+) et futur défaut ; **IPVS** déprécié (désactivé en 1.40, supprimé en 1.43) → migrer vers nftables ; penser **EndpointSlices** (API `Endpoints` dépréciée en 1.33), **ServiceCIDR** (1.33), Service **headless** et `clusterIP` **immuable**.

### Liens utiles

- Services (doc Kubernetes) : https://kubernetes.io/docs/concepts/services-networking/service/
- DNS pour Services et Pods : https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/
- Blog — Retrait du backend IPVS de kube-proxy : https://kubernetes.io/blog/2026/11/16/ipvs-removal/
- Virtual IPs et modes de kube-proxy : https://kubernetes.io/docs/reference/networking/virtual-ips/
