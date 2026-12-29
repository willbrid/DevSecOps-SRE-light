# ETCD dans Kubernetes

> Rôle d'etcd dans Kubernetes : stockage de l'état du cluster, méthodes de déploiement (manuel vs kubeadm) et considérations de haute disponibilité (HA).

### Le rôle d'etcd dans Kubernetes

**etcd** est un magasin clé-valeur distribué qui conserve les **données de configuration, l'état et les métadonnées** du cluster. **Chaque objet de l'API** — nœuds, pods, ConfigMaps, secrets, ServiceAccounts, rôles, *role bindings* — y est stocké. Quand on exécute une commande comme `kubectl get`, c'est l'**API Server** qui répond, à partir des données d'etcd (directement ou via son cache).

Point fondamental : **tout changement** (ajout de nœud, déploiement de pod, configuration de ReplicaSet…) passe par l'API Server et est **enregistré dans etcd**. L'API Server ne confirme une écriture qu'**une fois etcd mis à jour** ; les contrôleurs et les kubelets font ensuite converger l'état réel.

> Le serveur etcd écoute généralement sur le **port `2379`** pour les requêtes clients. L'URL cliente annoncée (option `--advertise-client-urls`) doit être **correctement configurée** pour la communication entre le **Kube API Server** et **etcd**.

### Les méthodes de déploiement

Deux approches principales :
- **Manuel (from scratch)** → plus de **contrôle** sur la configuration (notamment les certificats TLS), meilleure compréhension.
- **Automatique avec kubeadm** → déploiement **simplifié**.

### Déployer etcd manuellement (from scratch)

Il faut télécharger les binaires etcd, les installer et configurer etcd **comme un service** sur le nœud maître. Le mode manuel donne le contrôle des options, en particulier la mise en place des **certificats TLS**.

Extrait de configuration du service (paramètres clés) :
```bash
ExecStart=/usr/local/bin/etcd \
  --name ${ETCD_NAME} \
  --cert-file=/etc/etcd/kubernetes.pem \
  --key-file=/etc/etcd/kubernetes-key.pem \
  --peer-cert-file=/etc/etcd/kubernetes.pem \
  --peer-key-file=/etc/etcd/kubernetes-key.pem \
  --trusted-ca-file=/etc/etcd/ca.pem \
  --peer-trusted-ca-file=/etc/etcd/ca.pem \
  --peer-client-cert-auth \
  --client-cert-auth \
  --initial-advertise-peer-urls https://${INTERNAL_IP}:2380 \
  --listen-peer-urls https://${INTERNAL_IP}:2380 \
  --listen-client-urls https://${INTERNAL_IP}:2379,https://127.0.0.1:2379 \
  --advertise-client-urls https://${INTERNAL_IP}:2379 \
  --initial-cluster-token etcd-cluster-0 \
  --initial-cluster controller-0=https://${CONTROLLER0_IP}:2380,controller-1=https://${CONTROLLER1_IP}:2380,controller-2=https://${CONTROLLER2_IP}:2380 \
  --initial-cluster-state new \
  --data-dir=/var/lib/etcd
```

Voici la signification de chaque option du binaire `etcd` utilisée dans cette configuration de service.

| Option | Signification |
| ------ | ------------- |
| `--name ${ETCD_NAME}` | Nom **unique** de ce membre etcd au sein du cluster (doit correspondre au nom utilisé dans `--initial-cluster`). |
| `--cert-file=/etc/etcd/kubernetes.pem` | Certificat TLS **serveur** présenté aux clients (ex. le Kube API Server) pour sécuriser la communication client. |
| `--key-file=/etc/etcd/kubernetes-key.pem` | **Clé privée** associée au certificat serveur ci-dessus. |
| `--peer-cert-file=/etc/etcd/kubernetes.pem` | Certificat TLS utilisé pour la communication **entre pairs** (peer-to-peer, entre membres etcd). |
| `--peer-key-file=/etc/etcd/kubernetes-key.pem` | **Clé privée** associée au certificat de pair ci-dessus. |
| `--trusted-ca-file=/etc/etcd/ca.pem` | Certificat de l'**autorité de certification (CA)** servant à valider les certificats des **clients**. |
| `--peer-trusted-ca-file=/etc/etcd/ca.pem` | Certificat de la **CA** servant à valider les certificats des **pairs** (membres du cluster). |
| `--peer-client-cert-auth` | **Active l'authentification par certificat** pour les connexions entre pairs (un pair doit présenter un certificat valide). |
| `--client-cert-auth` | **Active l'authentification par certificat** pour les connexions **clientes** (le client doit présenter un certificat valide signé par la CA). |
| `--initial-advertise-peer-urls https://${INTERNAL_IP}:2380` | URL(s) **annoncée(s)** aux autres membres pour que ceux-ci contactent ce pair (port **2380**). |
| `--listen-peer-urls https://${INTERNAL_IP}:2380` | URL(s) sur lesquelles ce membre **écoute** le trafic **entre pairs** (port **2380**). |
| `--listen-client-urls https://${INTERNAL_IP}:2379,https://127.0.0.1:2379` | URL(s) sur lesquelles ce membre **écoute les requêtes clientes** (port **2379**) ; ici l'IP interne **et** la loopback locale. |
| `--advertise-client-urls https://${INTERNAL_IP}:2379` | URL cliente **annoncée** aux clients (notamment au Kube API Server) pour joindre etcd (port **2379**). |
| `--initial-cluster-token etcd-cluster-0` | **Jeton** identifiant le cluster lors de l'amorçage (*bootstrap*) ; isole les membres d'un même cluster et évite les collisions entre clusters distincts. |
| `--initial-cluster controller-0=https://${CONTROLLER0_IP}:2380,controller-1=https://${CONTROLLER1_IP}:2380,controller-2=https://${CONTROLLER2_IP}:2380` | **Liste initiale de tous les membres** du cluster (nom=URL de pair) ; c'est ce qui permet la **haute disponibilité** en faisant connaître les pairs entre eux. |
| `--initial-cluster-state new` | État initial lors du démarrage : **`new`** = création d'un nouveau cluster (on utilise `existing` pour rejoindre un cluster déjà en place). |
| `--data-dir=/var/lib/etcd` | **Répertoire de données** où etcd stocke sa base (données du cluster, WAL/logs). |

À noter sur les ports :
- **`2380`** → communication **entre pairs** (peer-to-peer, `--listen-peer-urls`).
- **`2379`** → communication **client** (`--listen-client-urls` / `--advertise-client-urls`).
- **`--data-dir=/var/lib/etcd`** → répertoire de stockage des données.
- Le mot **`peer`** dans une option concerne toujours la communication **entre membres etcd** (port **2380**) ; sans lui, il s'agit de la communication **client ↔ etcd** (port **2379**).
- **`listen-*`** = « où j'écoute » (adresses locales de bind) ; **`advertise-*`** / **`initial-advertise-*`** = « quelle adresse j'annonce aux autres pour me joindre ».
- Le trio **cert-file / key-file / trusted-ca-file** met en place le **TLS mutuel** ; les flags **`*-cert-auth`** rendent cette authentification par certificat **obligatoire**.
- Pour un cluster HA, les paramètres décisifs sont **`--initial-cluster`** (liste des pairs), **`--initial-cluster-token`** et **`--initial-cluster-state`**.

### Considérations de haute disponibilité (HA)

En production, la **HA est primordiale** : on exécute **plusieurs nœuds du plan de contrôle** et un **nombre impair** de membres etcd (au moins 3) → le cluster reste **résilient** même si un nœud tombe.

Pour activer la HA, **chaque instance etcd doit connaître ses pairs**, via le paramètre **`--initial-cluster`** qui liste tous les membres :
```bash
  --initial-cluster controller-0=https://${CONTROLLER0_IP}:2380,controller-1=https://${CONTROLLER1_IP}:2380,controller-2=https://${CONTROLLER2_IP}:2380
```

> Certains déploiements utilisent des **certificats séparés** pour la communication entre pairs (ex. `/etc/etcd/peer.pem` et `/etc/etcd/peer-key.pem`). À adapter selon la posture de sécurité voulue.

### Déployer etcd avec kubeadm

Avec **kubeadm**, etcd est configuré **automatiquement** et s'exécute comme un **pod** dans le namespace **`kube-system`** (les détails du setup manuel sont masqués).

Lister les pods du namespace kube-system (dont etcd) :
```bash
kubectl get pods -n kube-system
# ... etcd-controlplane   1/1   Running ...
```

Examiner les clés stockées dans etcd (organisées sous le préfixe **`/registry`**) :
```bash
kubectl exec etcd-controlplane -n kube-system -- etcdctl get / --prefix --keys-only \
  --cacert /etc/kubernetes/pki/etcd/ca.crt \
  --cert /etc/kubernetes/pki/etcd/server.crt \
  --key /etc/kubernetes/pki/etcd/server.key
```

Exemple de sortie :
```text
/registry/apiregistration.k8s.io/apiservices/v1
/registry/apiregistration.k8s.io/apiservices/v1.apps
...
```

L'espace de clés d'etcd v3 est **plat** : il n'y a pas de vrais répertoires. Sous le préfixe `/registry`, les clés sont regroupées par type de ressource : **nodes (`minions`), pods, replicasets, deployments**, etc.

### Mises à jour par rapport à la documentation officielle

- **Commande d'inspection** : **`--prefix`** sélectionne toutes les clés commençant par `/`, et **`--keys-only`** n'affiche que les clés. Avec kubeadm, etcd impose le **TLS mutuel** : il faut aussi passer `--cacert`, `--cert` et `--key` (fichiers sous `/etc/kubernetes/pki/etcd/`).
- **`ETCDCTL_API=3` est superflu** avec les images etcd utilisées par Kubernetes (etcd ≥ 3.5) : l'API v3 est utilisée par défaut. Le laisser ne pose aucun problème.
- **Nom du pod etcd** : avec kubeadm, il s'appelle `etcd-<nom-du-nœud>` (ex. `etcd-controlplane`).
- **Valeurs stockées** : la plupart des objets sont enregistrés au format **protobuf** (et non en JSON) sous `/registry/...`. Les **Secrets** ne sont chiffrés au repos que si `--encryption-provider-config` est configuré sur l'API Server (le provider **KMS v2** est recommandé).
- **Topologies HA** (documentation kubeadm) : etcd **empilé** (*stacked*, un membre etcd par nœud du plan de contrôle) ou etcd **externe** (cluster etcd dédié). Prévoir un **nombre impair** de membres (3 ou 5) pour le quorum : 3 membres tolèrent 1 panne, 5 membres en tolèrent 2, alors qu'un cluster de 2 membres n'en tolère aucune.
- **Sauvegarde/restauration** : `etcdctl snapshot save` pour la sauvegarde ; restauration avec **`etcdutl snapshot restore`** (etcd ≥ 3.5 ; seule option à partir de la v3.6).

### À retenir

- etcd = **source de vérité** de Kubernetes : tout objet de l'API y est stocké ; `kubectl get` y accède **via l'API Server**.
- **Règle d'or** : une écriture n'est confirmée par l'API Server que lorsqu'elle est **enregistrée dans etcd**.
- **Deux ports clés** : `2379` (clients) et `2380` (communication entre pairs).
- **Deux modes de déploiement** :
  - *Manuel* → contrôle total (TLS, options) ; etcd tourne comme **service systemd**.
  - *kubeadm* → automatique ; etcd tourne comme **pod** dans `kube-system`.
- **HA** = plusieurs masters + instances etcd qui se connaissent via **`--initial-cluster`**.
- Les données de Kubernetes sont organisées sous le préfixe **`/registry`** dans etcd.
- Commande utile pour inspecter les clés : `etcdctl get / --prefix --keys-only`.

### Liens utiles

- Exploiter etcd pour Kubernetes : https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/
- Sécurité et TLS d'etcd : https://etcd.io/docs/v3.6/op-guide/security/
- Documentation Kubernetes : https://kubernetes.io/docs/
- Qu'est-ce que Kubernetes (bases) : https://kubernetes.io/docs/concepts/overview/what-is-kubernetes/
- Docker Hub : https://hub.docker.com/
- Terraform Registry : https://registry.terraform.io/
