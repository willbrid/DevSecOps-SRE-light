# Services LoadBalancer

> Le Service de type **LoadBalancer** : obtenir une **IP (ou un hostname) externe unique** via le cloud provider, avec le contraste NodePort et les alternatives bare-metal (MetalLB, reverse proxy).

### Le problème que résout LoadBalancer

Avec un Service **NodePort**, chaque Service est exposé sur un port haut de **chaque** nœud. Pour un cluster de 4 nœuds exposant deux front-ends, on obtient une **multitude de combinaisons `IP:port`** :
```text
http://192.168.56.70:30035   http://192.168.56.70:31061
http://192.168.56.71:30035   http://192.168.56.71:31061
http://192.168.56.72:30035   ...
http://192.168.56.73:30035
```

> Même si un Pod ne tourne que sur 2 nœuds, le NodePort est ouvert sur **tous** les nœuds : chaque IP de nœud accepte et transfère le trafic.

Or les utilisateurs attendent **une seule URL** (`http://example-vote.com`). Deux approches :
1. **Provisionner soi-même** un load balancer externe (VM avec HAProxy/NGINX), pointer le DNS dessus → il redirige vers les `nodeIP:nodePort`.
2. **Laisser Kubernetes demander un LB géré par le cloud** via `type: LoadBalancer` → l'option la plus simple sur un cloud supporté.

### Sur un cloud supporté

Sur GCP, AWS, Azure…, Kubernetes demande au **cloud controller** de provisionner et configurer un load balancer externe. Celui-ci reçoit **une IP (ou hostname) externe unique** et transfère le trafic vers les nœuds et Services du cluster.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: voting-service
spec:
  type: LoadBalancer
  selector:
    app: voting
  ports:
    - port: 80
      targetPort: 80
```
```bash
kubectl get svc voting-service
# NAME            TYPE           CLUSTER-IP    EXTERNAL-IP    PORT(S)        AGE
# voting-service  LoadBalancer   10.0.0.123    34.68.123.45   80:30035/TCP   5m
```

→ L'app est joignable via l'**EXTERNAL-IP** (ou un nom DNS qui pointe dessus), au lieu d'une liste de `nodeIP:port`.

### Sur bare-metal / plateforme non supportée

Sans cloud controller (VirtualBox, bare-metal, certains outils locaux), `type: LoadBalancer` **ne provisionne rien** automatiquement et **retombe généralement sur un comportement NodePort**. Alternatives :
- **Reverse proxy dédié** (HAProxy, NGINX) devant le cluster.
- **MetalLB** → apporte la sémantique LoadBalancer aux clusters bare-metal (https://metallb.universe.tf).
- Solutions **spécifiques à la plateforme** : minikube et kind ont des mécanismes/plugins pour simuler un LoadBalancer.

### Comparaison NodePort vs LoadBalancer

| Critère | NodePort | LoadBalancer |
| ------- | -------- | ------------ |
| IP/hostname externe unique | Non — multiples `nodeIP:port` | Oui — IP/hostname unique fournie par le cloud |
| Nécessite un proxy externe pour un endpoint unique | Oui | Non (si supporté par le cloud) |
| Fonctionne sur bare-metal/local sans composant en plus | Oui | Seulement avec une implémentation de LB (MetalLB, proxy…) |
| Cas d'usage typique | Tests, petits clusters, outillage interne | Services publics sur le cloud |

### Mises à jour par rapport à la documentation officielle

- **Comment c'est câblé** : pour implémenter un Service type: LoadBalancer, Kubernetes commence par faire l'équivalent d'un Service type: NodePort, puis le composant cloud-controller-manager configure le load balancer externe pour transférer le trafic vers ce node port (stable depuis la v1.24). Autrement dit : **LoadBalancer = ClusterIP + NodePort + LB externe**.
- **`loadBalancerClass`** (champ moderne, à connaître) : pour un Service type: LoadBalancer, le champ .spec.loadBalancerClass permet d'utiliser une implémentation de load balancer autre que celle par défaut du cloud provider. Si spec.loadBalancerClass n'est pas défini, le cloud provider existant prend la propriété du Service, afin de ne pas casser les clusters existants. Exemple AWS : `loadBalancerClass: service.k8s.aws/nlb`.
- **Les intégrations cloud sont « out-of-tree »** : la logique spécifique au cloud vit dans le **cloud-controller-manager** (ou un contrôleur de LB dédié comme l'AWS Load Balancer Controller), plus dans le cœur de Kubernetes. Un Service LoadBalancer avec spec.loadBalancerClass est pris en charge par un contrôleur configuré pour surveiller cette classe ; l'implémentation par défaut l'ignore.
- **Gateway API = la direction d'avenir** : le projet Gateway API est la nouvelle génération des API Ingress, Load Balancing et Service Mesh de Kubernetes. Pour les plateformes multi-équipes, Gateway API est le modèle long terme le plus propre, tandis que MetalLB rend le pattern LoadBalancer viable en bare-metal et hybride. Les grands clouds l'adoptent : AWS a livré le support GA de Gateway API dans son Load Balancer Controller, abandonnant la configuration par annotations au profit de CRD typés et validés.
- **Astuce `externalIPs` retirée** : le champ `spec.externalIPs` a été déprécié/retiré (v1.36) ; l'alternative recommandée est justement un Service LoadBalancer (éventuellement avec une `loadBalancerClass` bidon pour le gérer manuellement).

### À retenir

- **LoadBalancer = IP/hostname externe unique**, provisionné par le **cloud provider** → idéal pour exposer des services publics.
- Mécanique en couches : **ClusterIP → NodePort → LB externe** (LoadBalancer englobe les deux autres).
- **Hors cloud supporté**, `type: LoadBalancer` ne fait rien tout seul → utiliser **MetalLB**, un **reverse proxy**, ou les plugins minikube/kind.
- **NodePort** reste utile pour tests/clusters simples ; **LoadBalancer** pour la prod publique sur cloud.
- **Nouveautés vs leçon** : la logique cloud est dans le **cloud-controller-manager** (out-of-tree) ; le champ **`loadBalancerClass`** choisit l'implémentation (ex. AWS NLB) ; **Gateway API** est le successeur moderne d'Ingress/LB pour les plateformes multi-équipes ; `externalIPs` est retiré.

### Liens utiles

- Services (doc Kubernetes) : https://kubernetes.io/docs/concepts/services-networking/service/
- MetalLB : https://metallb.universe.tf
- Doc LoadBalancer de minikube : https://minikube.sigs.k8s.io/docs/handbook/loadbalancer/
- HAProxy : https://www.haproxy.org — NGINX : https://www.nginx.com
- Blog — Retrait de Service ExternalIPs (v1.36) : https://kubernetes.io/blog/2026/05/14/kubernetes-v1-36-deprecation-and-removal-of-service-externalips/
