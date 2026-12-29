# Taints and Tolerations vs Node Affinity

> Comment **combiner** taints/tolerations **et** node affinity pour obtenir des **nœuds dédiés** : chaque mécanisme seul est insuffisant pour une affectation exclusive.

### Le scénario

- Un cluster avec de nombreux nœuds et Pods de **plusieurs équipes**.
- 3 nœuds « couleur » (bleu, rouge, vert) et 3 Pods (bleu, rouge, vert).
- **Objectif** : placer le Pod bleu sur le nœud bleu, le rouge sur le rouge, le vert sur le vert.
- **Exigence supplémentaire** : empêcher les Pods des autres équipes d'atterrir sur nos nœuds couleur, **et** empêcher nos Pods d'atterrir sur les autres nœuds (non colorés).

### 1ère approche — Taints & Tolerations

```bash
kubectl taint nodes node-blue color=blue:NoSchedule
```

```yaml
spec:
  tolerations:
  - key: "color"
    operator: "Equal"
    value: "blue"
    effect: "NoSchedule"
```

**Comportement et limites :**
- Le Pod bleu **peut** aller sur le nœud bleu (il tolère le taint).
- Mais une toleration **autorise** sans **forcer** : le Pod bleu **peut aussi** atterrir sur n'importe quel **autre nœud** (notamment non taché) satisfaisant les contraintes.
- → Taints + tolerations **seuls ne garantissent pas** que nos Pods restent sur les nœuds prévus.

### 2ème approche — Node Affinity

```bash
kubectl label node node-blue color=blue
kubectl label node node-red  color=red
kubectl label node node-green color=green
```

```yaml
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: color
            operator: In
            values:
            - blue
```

**Comportement et limites :**
- L'affinity **requise** force le Pod à n'aller **que** sur les nœuds labellisés `color=blue`.
- Mais elle **n'empêche pas** les Pods des **autres équipes** d'atterrir sur le nœud bleu → **pas d'exclusivité**.

### Approche recommandée — Combiner les deux

Pour des nœuds **effectivement dédiés** :
- **Taint** chaque nœud couleur → repousse tous les Pods sans toleration.
- **Label** chaque nœud avec sa couleur.
- **Toleration** uniquement sur le Pod de la bonne couleur → l'autorise sur le nœud taché.
- **Node affinity requise** → force le Pod sur le nœud correctement labellisé.

```bash
kubectl taint nodes node-blue color=blue:NoSchedule
kubectl label node node-blue color=blue
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-blue
spec:
  containers:
  - name: nginx
    image: nginx
  tolerations:
  - key: "color"
    operator: "Equal"
    value: "blue"
    effect: "NoSchedule"
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: color
            operator: In
            values:
            - blue
```

**Résultat :** le **taint** écarte les Pods étrangers ; la **toleration** laisse passer le Pod bleu ; l'**affinity** le force sur le bon nœud → **nœud dédié** (répéter pour rouge et vert).

### Comparaison en un coup d'œil

| Mécanisme | Force le Pod sur le bon nœud ? | Empêche les autres Pods d'y venir ? | Usage |
| --------- | :----------------------------: | :---------------------------------: | ----- |
| **Taints + Tolerations** | Non (autorise, ne restreint pas) | **Oui** (si taint + les autres ne tolèrent pas) | Écarter les Pods indésirables |
| **Node Affinity (required)** | **Oui** (force vers les labels) | Non (ne repousse personne) | Contraindre à un ensemble de nœuds |
| **Combiné (Taint + Toleration + Affinity)** | **Oui** | **Oui** | Affectation **exclusive / dédiée** |

> Mémo directionnel : **affinity = attirer** (côté Pod → nœud), **taint = repousser** (côté nœud). L'un sans l'autre laisse une faille ; ensemble = placement **prévisible + exclusif**.

### Mises à jour par rapport à la documentation officielle

Compléments utiles (concepts stables, non couverts par la leçon) :

- **Clé de taint sans valeur** : on peut simplifier avec `operator: Exists` côté toleration et un taint sans valeur (`kubectl taint nodes node-blue dedicated=:NoSchedule` ou juste une clé) — pratique quand seule l'appartenance compte.
- **Attention `NoSchedule` ≠ éviction** : avec `NoSchedule`, les Pods **déjà présents** (sans toleration) **restent**. Pour vraiment vider un nœud lors de la mise en place de la dédicace, utiliser `NoExecute` (évince les non-tolérants) — à manier avec prudence.
- **Alternative managée : `ExtendedResourceToleration` + device plugins** : pour les nœuds à ressources spéciales (GPU), le combo classique reste taint + toleration, mais l'admission controller `ExtendedResourceToleration` (à activer explicitement) ajoute **automatiquement** les tolerations aux Pods demandant la ressource étendue, si le taint du nœud a pour **clé le nom de cette ressource** (ex. `nvidia.com/gpu`) → moins de YAML manuel.
- **Pod anti-affinity** : pour l'exclusivité **entre Pods** (pas entre Pod et nœud) — par ex. « un seul Pod de cette app par nœud » — c'est la **pod anti-affinity** (`topologyKey: kubernetes.io/hostname`), complémentaire de ce chapitre.
- **Vraie isolation multi-tenant ?** : rappel important — taints/tolerations et affinity sont des **contrôles de scheduling**, **pas de la sécurité**. Pour empêcher réellement une équipe d'utiliser des nœuds, il faut des mécanismes de **politique/admission** (RBAC, `PodNodeSelector` admission plugin, quotas, Kyverno/Gatekeeper), pas seulement des taints.
- **`preferred` pour la souplesse** : si l'exclusivité stricte n'est pas requise, `preferredDuringSchedulingIgnoredDuringExecution` (pondéré) donne une préférence sans bloquer le scheduling — mais **pas d'exclusivité**.

### À retenir

- **Problème des nœuds dédiés** = deux besoins distincts : *nos Pods ne vont que là* (affinity) **et** *les autres Pods n'y vont pas* (taint).
- **Taints/tolerations seuls** : repoussent les autres, mais **ne retiennent pas** nos Pods (ils peuvent partir ailleurs).
- **Node affinity seule** : retient nos Pods, mais **n'écarte pas** les autres.
- **La combinaison des deux = la méthode de référence** pour obtenir un nœud **exclusif/dédié**. Réflexe d'examen à mémoriser.
- **Mémo** : affinity **attire**, taint **repousse**.
- **Nouveautés vs leçon** : `NoSchedule` n'évince pas les Pods déjà là (sinon `NoExecute`) ; `ExtendedResourceToleration` auto-ajoute des tolerations (GPU) ; **pod anti-affinity** pour l'exclusivité entre Pods ; pour une vraie **isolation** multi-tenant, recourir à RBAC/admission, pas aux seuls taints.

### Liens utiles

- Concepts Kubernetes (accueil) : https://kubernetes.io/docs/concepts
- Taints and Tolerations : https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/
- Node Affinity : https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#node-affinity
