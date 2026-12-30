# Admission Controllers

> Les **admission controllers** : où ils interviennent dans le cycle de vie d'une requête API, leurs cas d'usage, les contrôleurs intégrés, et comment les lister/activer/désactiver sur l'API server.

### Que se passe-t-il quand on lance `kubectl` ?

1. `kubectl` envoie une requête **HTTPS** à l'API server.
2. L'API server **authentifie** la requête (ex. certificats client du kubeconfig).
3. L'API server **autorise** l'action (ex. via RBAC).
4. Les **admission controllers** valident ou **mutent** la requête.
5. Si acceptée, l'objet est **persisté dans etcd**.

> **Ordre : Authentification → Autorisation (RBAC) → Admission controllers → Persistance etcd.**

### Authentification vs Autorisation

- **Authentification** = *qui* envoie la requête.
- **Autorisation** = cette identité a-t-elle le **droit** de faire l'action. **RBAC** est le mécanisme standard.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: developer
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["list", "get", "create", "update", "delete"]
```

On peut même restreindre à des **noms de ressources** précis :
```yaml
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["create"]
  resourceNames: ["blue", "orange"]
```

### Pourquoi des admission controllers ?

RBAC contrôle **quelles opérations** un utilisateur peut appeler, mais **n'inspecte ni ne modifie le contenu** de l'objet. Les admission controllers s'exécutent **après** authn/authz, **avant** la persistance, et peuvent :
- **Valider** (accepter/rejeter) ;
- **Muter** (modifier l'objet avant persistance) ;
- Avoir d'autres **effets de bord** (ex. auto-provisionner un Namespace).

**Cas d'usage courants** : bloquer les images Docker Hub (n'autoriser qu'un registre interne) ; refuser le tag `latest` ; refuser les conteneurs en root ; imposer des labels ; injecter des sidecars ou des variables d'env par défaut.

### Contrôleurs intégrés (exemples)

| Contrôleur | Rôle |
| ---------- | ---- |
| `AlwaysPullImages` | Force `imagePullPolicy: Always` |
| `DefaultStorageClass` | Pose la StorageClass par défaut sur les PVC sans classe |
| `EventRateLimit` | Limite le débit d'events pour protéger l'API server |
| `NamespaceAutoProvision` | *(désactivé par défaut)* Crée le namespace s'il n'existe pas |

### Exemple — NamespaceExists vs NamespaceAutoProvision

Namespace inexistant + `NamespaceExists` actif → **rejet** :
```bash
$ kubectl run nginx --image nginx --namespace blue
Error from server (NotFound): namespaces "blue" not found
```

Avec `NamespaceAutoProvision` → le namespace est **créé automatiquement** et le Pod passe.

> `NamespaceExists` et `NamespaceAutoProvision` sont **remplacés par `NamespaceLifecycle`**, qui rejette les requêtes vers un namespace inexistant **et** empêche la suppression des namespaces critiques (`default`, `kube-system`, `kube-public`). `NamespaceLifecycle` est activé par défaut.

### Lister et modifier les plugins activés

```bash
kube-apiserver -h | grep enable-admission-plugins
```
L'API server tourne souvent en **static Pod** (`/etc/kubernetes/manifests`) ou en service systemd. Éditer le manifeste/l'unité et ajuster :
- Activer : `--enable-admission-plugins=ControllerA,ControllerB,...`
- Désactiver : `--disable-admission-plugins=ControllerX,...`

Exemple (static Pod, kubeadm) :
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: kube-apiserver
  namespace: kube-system
spec:
  containers:
  - name: kube-apiserver
    image: registry.k8s.io/kube-apiserver:v1.35.0
    command:
      - kube-apiserver
      - --authorization-mode=Node,RBAC
      - --advertise-address=172.17.0.107
      - --allow-privileged=true
      - --enable-bootstrap-token-auth=true
      - --enable-admission-plugins=NodeRestriction,NamespaceAutoProvision
```
> Après édition du manifeste, le kubelet **redémarre** le static Pod et prend les nouveaux flags.

### Mises à jour par rapport à la documentation officielle

- **Deux grandes familles** : les admission controllers se divisent en **mutating** (modifient l'objet) et **validating** (acceptent/rejettent). Un plugin peut faire les deux. Les **mutating** s'exécutent **d'abord**, puis les **validating** — un validating ne peut donc jamais être « défait » par une mutation ultérieure.
- **Webhooks dynamiques** : au-delà des plugins compilés, on étend l'admission **sans recompiler** l'API server via `MutatingAdmissionWebhook` et `ValidatingAdmissionWebhook` (eux-mêmes des admission controllers activés par défaut), qui appellent un service HTTP externe (base d'OPA/Gatekeeper, Kyverno…).
- **ValidatingAdmissionPolicy (CEL, in-process)** : alternative **native** aux webhooks de validation, écrite en **CEL** directement dans des objets API (`ValidatingAdmissionPolicy` + `ValidatingAdmissionPolicyBinding`), stable (GA) depuis la v1.30 — pas de serveur externe à maintenir. Son pendant **MutatingAdmissionPolicy** (CEL) est arrivé plus récemment.
- **Pod Security Admission** remplace l'ancienne **PodSecurityPolicy** (retirée en v1.25) : contrôleur intégré qui applique les **Pod Security Standards** (`privileged`/`baseline`/`restricted`) par **label de namespace** (`pod-security.kubernetes.io/enforce`…).
- **Jeu par défaut** : un ensemble d'admission controllers est **activé par défaut** (dont `NamespaceLifecycle`, `NodeRestriction`, `ServiceAccount`, `DefaultStorageClass`, `ResourceQuota`, `LimitRanger`, `PodSecurity`, `MutatingAdmissionWebhook`, `ValidatingAdmissionWebhook`). `--enable-admission-plugins` **ajoute** à ce socle ; `--disable-admission-plugins` en retire.
- **Ordre d'exécution** : l'ordre des plugins **intégrés** est fixé par le code de l'API server, pas par l'ordre dans le flag `--enable-admission-plugins` (contrairement à `--authorization-mode`, lui séquentiel).

### Cas pratiques : ImagePolicyWebhook

 > Configurer l'admission controller **ImagePolicyWebhook** pour que le kube-apiserver consulte un **webhook externe de scan d'images** avant d'autoriser la création de Pods, avec une politique **fail-closed**.

Un scanner d'images est déjà déployé dans le cluster. Il faut compléter la configuration du **control-plane** pour que l'API server puisse le contacter et **refuser** les images non conformes (ex. tag `:latest`, images non signées).

- **Endpoint du webhook** : `https://image-checker-webhook.default.svc:1323/image_policy`
- **Dossier de config** : `/etc/kubernetes/imgvalidation/`
  - `imagepolicy-conf.yaml` — TTL, retry, comportement en cas d'échec
  - `kubeconf.yaml` — comment joindre le webhook (serveur + certs)
  - `admission-configuration.yaml` — relie le plugin à sa config
  - `webhook.crt` / `webhook.key` — TLS
- **Manifeste à éditer** : `/etc/kubernetes/manifests/kube-apiserver.yaml` (static Pod)

#### Comment ça marche

L'ImagePolicyWebhook intercepte la création de Pod et demande à un **webhook externe** si les images sont autorisées. L'API server utilise :
- un **kubeconfig** pour joindre l'endpoint du webhook,
- une **admission configuration** qui pointe vers la config de politique d'image (TTL, backoff, comportement d'échec).

> **`defaultAllow: true`** = politique **fail-open** : si le webhook est injoignable, l'API server **autorise** quand même → faille de sécurité.

#### Étape 1 — Passer en fail-closed

`/etc/kubernetes/imgvalidation/imagepolicy-conf.yaml` :
```yaml
imagePolicy:
  kubeConfigFile: /etc/kubernetes/imgvalidation/kubeconf.yaml
  allowTTL: 50
  denyTTL: 50
  retryBackoff: 500
  defaultAllow: false        # fail-closed : refuse si le webhook est injoignable
```

#### Étape 2 — Corriger l'endpoint du webhook

`/etc/kubernetes/imgvalidation/kubeconf.yaml` → champ `server` :
```yaml
apiVersion: v1
kind: Config
clusters:
- cluster:
    certificate-authority: /etc/kubernetes/imgvalidation/webhook.crt
    server: https://image-checker-webhook.default.svc:1323/image_policy
  name: checker_webhook
contexts:
- context:
    cluster: checker_webhook
    user: api-server
  name: checker_validator
current-context: checker_validator
preferences: {}
users:
- name: api-server
  user:
    client-certificate: /etc/kubernetes/pki/front-proxy-client.crt
    client-key: /etc/kubernetes/pki/front-proxy-client.key
```

#### Étape 3 — Reconfigurer le kube-apiserver (3 changements)

Dans `/etc/kubernetes/manifests/kube-apiserver.yaml` :
1. **Activer le plugin** : `--enable-admission-plugins=NodeRestriction,ImagePolicyWebhook`
2. **Pointer vers la config d'admission** : `--admission-control-config-file=/etc/kubernetes/imgvalidation/admission-configuration.yaml`
3. **Monter le dossier** en `hostPath` **read-only** pour que l'API server lise configs + certs :
```yaml
    volumeMounts:
    - mountPath: /etc/kubernetes/imgvalidation
      name: imgvalidation
      readOnly: true
  volumes:
  - name: imgvalidation
    hostPath:
      path: /etc/kubernetes/imgvalidation
      type: Directory
```

Fichier d'admission (`admission-configuration.yaml`) :
```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: AdmissionConfiguration
plugins:
- name: ImagePolicyWebhook
  path: imagepolicy-conf.yaml
```
> Le `path` (`imagepolicy-conf.yaml`) est **relatif au répertoire du fichier d'admission** ; comme les deux sont dans `/etc/kubernetes/imgvalidation/`, c'est correct. On peut aussi **inliner** la config via le champ `configuration:` à la place de `path:`.

Après sauvegarde, le **kubelet redémarre automatiquement** le static Pod.

#### Étape 4 — Tester

```yaml
apiVersion: v1 
kind: Pod 
metadata: 
  name: nginx-pod 
  namespace: default
  labels: 
    app: nginx
spec: 
  containers:
  - name: nginx
    image: nginx:1.14.0
```

```bash
kubectl apply -f ~/test-deploy.yaml
# Attendu si l'image viole la politique :
# Error from server (Forbidden): ... image policy webhook backend denied one or more images:
# Images using latest tag are not allowed
```

> Si une erreur dans le manifeste empêche l'API server de redémarrer, `kubectl` devient injoignable → inspecter via `crictl ps -a` / `crictl logs` et les logs kubelet (`journalctl -u kubelet`) sur le nœud.

#### Mises à jour par rapport à la documentation officielle

- **`AdmissionConfiguration` est l'API générique** des plugins d'admission configurables par fichier : `apiVersion: apiserver.config.k8s.io/v1`, champ `plugins[]` avec, pour chacun, soit `path:` (fichier externe), soit `configuration:` (config inline). Ce mécanisme sert aussi à d'autres plugins (ex. `PodSecurity`, `EventRateLimit`).
- **ImagePolicyWebhook est un contrôleur historique et de niche** : il n'est **pas activé par défaut**, ne gère que les images et renvoie une décision binaire. L'approche recommandée aujourd'hui pour la validation d'images est un **ValidatingAdmissionWebhook** / une **ValidatingAdmissionPolicy (CEL)**, ou des outils dédiés (Kyverno, Sigstore policy-controller) qui couvrent aussi la **vérification de signature** et l'attestation.
- **`fail-open` vs `fail-closed` est un concept général des webhooks d'admission** : pour les webhooks dynamiques modernes, l'équivalent de `defaultAllow` est le champ **`failurePolicy`** (`Ignore` = fail-open, `Fail` = fail-closed) de l'objet `ValidatingWebhookConfiguration` / `MutatingWebhookConfiguration`. En production, `Fail` est le réglage sûr, à condir avec un **`namespaceSelector`/`objectSelector`** pour ne pas bloquer les namespaces système si le webhook tombe.
- **Images via `registry.k8s.io`** : sur un cluster récent, l'image du kube-apiserver dans le manifeste est `registry.k8s.io/kube-apiserver:<version>` (l'ancien `k8s.gcr.io` est gelé).
- **Les logs du control-plane** peuvent aussi se lire côté runtime (`crictl logs`) quand `kubectl` n'est plus disponible — utile précisément quand une mauvaise config d'admission casse l'API server.

### À retenir

- **Pipeline d'une requête** : Authn → Authz (RBAC) → **Admission** → etcd. RBAC dit *qui peut faire quoi* ; l'admission inspecte/modifie le *contenu*.
- **Mutating avant Validating** ; beaucoup de politiques (registre autorisé, pas de root, labels obligatoires) se font ici.
- `NamespaceLifecycle` (activé par défaut) remplace `NamespaceExists`/`NamespaceAutoProvision` et **protège** `default`/`kube-system`/`kube-public`.
- Configurer via `--enable-admission-plugins` / `--disable-admission-plugins` dans le manifeste du **static Pod** `kube-apiserver` (ou l'unité systemd) → redémarrage automatique.
- **Points modernes** : extension par **webhooks** et surtout **ValidatingAdmissionPolicy (CEL)** native ; **Pod Security Admission** à la place de PodSecurityPolicy ; un socle de plugins **déjà activé** par défaut.

### Liens utiles

- Concepts Kubernetes (accueil) : https://kubernetes.io/docs/concepts
- Admission Controllers : https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/
- Validating Admission Policy (CEL) : https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/
- Pod Security Admission : https://kubernetes.io/docs/concepts/security/pod-security-admission/
- RBAC : https://kubernetes.io/docs/reference/access-authn-authz/rbac/
- Flags du kube-apiserver : https://kubernetes.io/docs/reference/command-line-tools-reference/kube-apiserver/
