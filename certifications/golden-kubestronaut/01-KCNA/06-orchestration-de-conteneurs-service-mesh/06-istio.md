# Istio

### Qu'est-ce qu'Istio ?

**Istio** est un **service mesh gratuit et open-source** qui offre un moyen **efficace** de **sécuriser, connecter et monitorer** les services.

Caractéristiques :
- Fonctionne avec **Kubernetes** et les **workloads traditionnels** ;
- Apporte : le **gestion du trafic**, la **telemetrie** et la **securité** aux déploiements complexes ;
- Est **supporté et implémenté** par les principaux **cloud providers et consultants**.

### Rappel : le proxy sidecar et le data plane

Le **proxy sidecar** s'occupe de toutes les tâches à **externaliser** du microservice. Ces proxies, et la **communication entre eux**, forment le **data plane**.

**Istio** implémente ces proxies via un **proxy open-source haute performance appelé Envoy**. Les proxies communiquent avec un composant **côté serveur** appelé **control plane**.

### L'architecture historique du Control Plane (3 composants)

À l'origine, le **control plane** se composait de **trois composants** :

| Composant | Rôle |
|-----------|------|
| **Citadel** | Gérait la **génération des certificats** (sécurité / mTLS) |
| **Pilot** | S'occupait du **service discovery** |
| **Galley** | Aidait à **valider les fichiers de configuration** |

### L'évolution : istiod (architecture actuelle)

Ces **trois composants ont ensuite été combinés en un seul daemon** appelé **istiod**.

Côté **data plane** :
- Chaque **service (ou pod)** contient un **composant distinct**, **en plus du proxy Envoy**, appelé **Istio agent** ;
- L'**Istio agent** est responsable de **transmettre les configurations et secrets** (configuration secrets) aux **proxies Envoy**.

### Schéma récapitulatif de l'architecture

```
CONTROL PLANE
   └── istiod  (fusion de Citadel + Pilot + Galley)
        │  distribue config, certificats, service discovery
        ▼
DATA PLANE (dans chaque Pod)
   ┌─────────────────────────────────────┐
   │  Pod                                 │
   │   ├── Container applicatif           │
   │   ├── Istio agent  ← reçoit config/secrets d'istiod
   │   └── Proxy Envoy  ← reçoit config de l'Istio agent
   └─────────────────────────────────────┘
```

### Mises à jour par rapport à la documentation officielle

- **Istio agent et Envoy dans le même conteneur** : l'**Istio agent** (`pilot-agent`) et **Envoy** s'exécutent dans le **même conteneur** `istio-proxy` injecté dans le Pod ; ce ne sont pas deux conteneurs distincts. L'agent gère le bootstrap d'Envoy et lui fournit les certificats via l'API **SDS**.
- **Mode ambient** (GA depuis Istio 1.24) : alternative sans sidecar, avec **ztunnel** (DaemonSet, niveau 4, mTLS) et des **waypoint proxies** (Envoy, niveau 7) optionnels.
- **Statut CNCF** : Istio a rejoint la CNCF en 2022 et est **gradué** depuis juillet 2023.
- **Gateway API** : Istio implémente la Gateway API de Kubernetes, recommandée pour configurer les passerelles d'entrée et, via GAMMA, le trafic interne au mesh, à la place des seules ressources `Gateway`/`VirtualService` d'Istio.
- **Composants hérités** : Mixer (télémétrie et politiques) a été supprimé dès Istio 1.8 ; Citadel, Pilot et Galley n'existent plus qu'en tant que fonctions internes d'**istiod**.

### À retenir

- **Istio** = **service mesh** open-source et gratuit pour **sécuriser, connecter et monitorer** les services ; fonctionne avec Kubernetes et les workloads traditionnels (traffic management, telemetry, security).
- **Data plane** = les proxies **Envoy** (haute performance) qui échangent entre eux.
- **Control plane** = historiquement **3 composants** : **Citadel** (certificats), **Pilot** (service discovery), **Galley** (validation de config).
- **Évolution majeure** : ces 3 composants ont fusionné en un **seul daemon**, **istiod**.
- Dans chaque Pod, en plus du proxy **Envoy**, il y a un **Istio agent** chargé de transmettre les **configurations et secrets** aux proxies Envoy.

Dans une architecture maillée de services (istio), quel est le rôle du plan de contrôle ? il gère tout le trafic entrant et sortant des services via des proxys.

Pourquoi Istio est-il connu en matière de déploiements complexes ?
- permettant la télémétrie et la surveillance
- renforcer la sécurité
- assurer une gestion universelle du trafic

### Liens utiles

- Documentation officielle Istio : https://istio.io/latest/docs/

