# Validating & Mutating Admission Webhooks

> Les admission controllers **mutating** et **validating**, comment l'API server appelle des **webhooks externes**, et comment implémenter/configurer/sécuriser son propre serveur de webhook.

### Mutating vs Validating

- **Mutating** : peut **modifier** l'objet entrant avant stockage. Ex. `DefaultStorageClass` ajoute un `storageClassName` à un PVC qui n'en a pas.
- **Validating** : peut seulement **accepter ou rejeter** ; ne modifie rien. Ex. `NamespaceLifecycle` rejette une opération sur un namespace inexistant.

> **Les mutating s'exécutent d'abord, les validating ensuite** → les validateurs voient l'objet **final** (déjà muté). Si **un seul** contrôleur rejette, l'API server renvoie une erreur.

Les contrôleurs **intégrés** tournent dans le binaire de l'API server ; pour une logique **custom**, Kubernetes appelle des webhooks externes via `MutatingWebhookConfiguration` et `ValidatingWebhookConfiguration`.

### Comparaison

| Aspect | MutatingAdmissionWebhook | ValidatingAdmissionWebhook |
| ------ | ------------------------ | -------------------------- |
| Modifie l'objet ? | Oui (renvoie un patch) | Non |
| Renvoie `allowed` | Oui | Oui |
| Encodage du patch | Tableau `JSONPatch` encodé en Base64 | N/A |
| Usages | Défauts, labels/sidecars | Application de politiques, validation |

### Comment l'API server appelle un webhook

1. Les contrôleurs **intégrés** traitent la requête d'abord.
2. Si des webhooks **externes** correspondent, l'API server envoie une requête **`AdmissionReview`** (JSON) à l'endpoint (Service ou URL).
3. Le webhook renvoie un `AdmissionReview` avec **le même `uid`**, un booléen **`allowed`**, et — pour un mutating — un **`patch`** Base64 + **`patchType`**.

Requête (simplifiée) :
```json
{
  "apiVersion": "admission.k8s.io/v1",
  "kind": "AdmissionReview",
  "request": { "uid": "705ab4f5-...", "resource": {...} }
}
```
Réponse :
```json
{
  "apiVersion": "admission.k8s.io/v1",
  "kind": "AdmissionReview",
  "response": { "uid": "705ab4f5-...", "allowed": true }
}
```

### Mettre en place un webhook

1. **Déployer** le serveur de webhook (in-cluster via Deployment + Service, ou externe en HTTPS).
2. Créer un **`MutatingWebhookConfiguration`** ou **`ValidatingWebhookConfiguration`** pour dire à l'API server :
   - **quand** l'appeler (`apiGroups`, `apiVersions`, `resources`, `operations`, `scope`),
   - **où** l'appeler (Service du cluster ou URL externe),
   - **quelle CA** valide le certificat du serveur (`caBundle`).
3. **TLS obligatoire** : l'API server se connecte en HTTPS et valide le cert contre le `caBundle` fourni.

Le serveur doit : accepter des **POST HTTPS** (corps JSON) ; décoder l'`AdmissionReview` ; appliquer sa logique ; renvoyer un `AdmissionReview` avec le même `uid`, `allowed`, et éventuellement `patch`/`patchType`.

### Les patches (mutating)

- Le patch est un tableau **`JSONPatch`** (RFC 6902) : `add`, `remove`, `replace`, `move`, `copy`, `test`.
- La réponse doit **Base64-encoder** le JSON et poser **`"patchType": "JSONPatch"`**.

Exemple (Flask) — un validating qui refuse un objet portant le nom de l'utilisateur, et un mutating qui ajoute un label :
```python
# validate : allowed=False si object_name == user_name
# mutate   : patch = [{"op":"add","path":"/metadata/labels/users","value": user_name}]
#            puis base64 + "patchType": "JSONPatch"
```

### Configuration du webhook (exemple)

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingWebhookConfiguration
metadata:
  name: pod-policy.example.com
webhooks:
- name: pod-policy.example.com
  clientConfig:
    service:
      namespace: webhook-namespace
      name: webhook-service
      # path: "/validate"
    caBundle: Ci0tLS0tQk......tLS0K
  rules:
  - apiGroups: [""]
    apiVersions: ["v1"]
    operations: ["CREATE"]
    resources: ["pods"]
    scope: "Namespaced"
```

Champs clés : `clientConfig.service` (namespace + nom), `caBundle` (CA en base64), `rules` (quelles opérations/ressources déclenchent le webhook).

### Mises à jour par rapport à la documentation officielle

- **Champs obligatoires depuis `admissionregistration.k8s.io/v1`** : chaque webhook doit déclarer **`admissionReviewVersions`** (ex. `["v1"]`), **`sideEffects`** (ex. `None`) et un **`failurePolicy`** (`Fail` = fail-closed, défaut ; `Ignore` = fail-open). Sans eux, la création de la configuration est refusée. L'exemple minimal de la leçon s'enrichit donc ainsi :
  ```yaml
  webhooks:
  - name: pod-policy.example.com
    admissionReviewVersions: ["v1"]
    sideEffects: None
    failurePolicy: Fail
    timeoutSeconds: 10
    # clientConfig / rules ...
  ```
- **Portée et sécurité du déclenchement** : `namespaceSelector` et `objectSelector` limitent les objets concernés. **Bonne pratique** : exclure les namespaces système (ex. `kube-system`) pour qu'un webhook en panne, avec `failurePolicy: Fail`, ne bloque pas le control-plane.
- **`matchPolicy: Equivalent`** (défaut) fait intercepter aussi les versions d'API équivalentes de la ressource, pas seulement celle listée — à connaître pour ne pas « rater » des requêtes.
- **`reinvocationPolicy`** (mutating) : `IfNeeded` permet de **ré-invoquer** un mutating webhook si un autre mutating a modifié l'objet après lui — utile quand l'ordre des mutations compte.
- **Alternative sans serveur** : pour la **validation**, la **`ValidatingAdmissionPolicy`** (CEL, GA 1.30) évite de déployer/maintenir un serveur + TLS ; son pendant **MutatingAdmissionPolicy** (CEL) couvre une partie des besoins de mutation. À privilégier quand la logique s'exprime en CEL.
- **JSONPatch vs `application/apply-patch`** : le patch d'un mutating webhook est bien du **JSONPatch** (RFC 6902) encodé en Base64 — inchangé ; côté `kubectl`, le Server-Side Apply est un mécanisme distinct et sans rapport avec la réponse du webhook.

### À retenir

- **Pipeline** : intégrés → **mutating webhooks** → **validating webhooks** → etcd. Les validateurs voient toujours l'objet **muté**.
- Échange via **`AdmissionReview`** : renvoyer le **même `uid`**, `allowed`, et (mutating) un **patch JSONPatch en Base64** + `patchType`.
- Config = `MutatingWebhookConfiguration` / `ValidatingWebhookConfiguration` (`admissionregistration.k8s.io/v1`) : `rules` (quand), `clientConfig` (où), `caBundle` (confiance TLS).
- **Obligatoires en v1** : `admissionReviewVersions`, `sideEffects`, et penser `failurePolicy` (`Fail`/`Ignore`) + `timeoutSeconds`.
- **Sécurité opérationnelle** : TLS validé par `caBundle` ; exclure les namespaces système via `namespaceSelector` pour ne pas se verrouiller.
- **Vision moderne** : **ValidatingAdmissionPolicy (CEL)** remplace avantageusement un validating webhook quand c'est possible ; `reinvocationPolicy` et `matchPolicy` affinent le comportement.

### Liens utiles

- Concepts Kubernetes (accueil) : https://kubernetes.io/docs/concepts
- Dynamic Admission Control (webhooks) : https://kubernetes.io/docs/reference/access-authn-authz/extensible-admission-controllers/
- Validating Admission Policy (CEL) : https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/
- Admission Controllers (liste) : https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/
- RFC 6902 (JSON Patch) : https://datatracker.ietf.org/doc/html/rfc6902
