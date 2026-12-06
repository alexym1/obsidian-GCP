---
type: concept
aliases: ["Fonctionnement de Kubernetes", "Composants de Kubernetes", "Kubernetes master", "Control plane", "kube-apiserver", "etcd", "kubelet"]
verifie: 2026-11
---
## En bref
Kubernetes est un orchestrateur de conteneurs **déclaratif** : on lui décrit le **desired state** (« 3 replicas de cette image, exposées sur le port 80 ») et des **control loops** rapprochent en permanence l'**actual state** de ce desired state. Un cluster se divise en deux parties :
- le **Kubernetes master**, qui stocke le desired state et prend les décisions (la documentation officielle parle aujourd'hui de **control plane**) ;
- les **nodes** (*worker nodes*), des machines qui exécutent réellement les conteneurs, regroupés en **pods**.

Tous les composants communiquent uniquement par l'API du cluster : aucun ne parle directement à un autre.

## Vue d'ensemble
```mermaid
flowchart LR
    user["kubectl / CI-CD"] --> api

    subgraph cp["Kubernetes master"]
        api["kube-apiserver"]
        etcd[("etcd")]
        sched["kube-scheduler"]
        cm["kube-controller-manager"]
        ccm["cloud-controller-manager"]
        api <--> etcd
        sched <--> api
        cm <--> api
        ccm <--> api
    end

    subgraph node["Node (× N)"]
        kubelet["kubelet"]
        proxy["kube-proxy"]
        runtime["Container runtime (containerd)"]
        pods["Pods"]
        kubelet --> runtime --> pods
    end

    kubelet <--> api
    proxy <--> api
```

## Kubernetes master
| Composant | Rôle |
|---|---|
| **kube-apiserver** | Porte d'entrée unique du cluster (API REST). Authentifie, vérifie les droits (RBAC), applique les **admission controllers**, valide les objets puis les enregistre dans etcd. C'est le **seul** composant qui lit et écrit dans etcd. Les autres composants s'abonnent à ses changements (*watch*). |
| **etcd** | Base clé-valeur distribuée qui contient tout l'état du cluster (objets, configuration, secrets). Les membres se mettent d'accord par le consensus Raft : on en déploie un nombre impair (3 ou 5) et le cluster reste disponible tant qu'une majorité (**quorum**) répond. Perdre etcd sans sauvegarde, c'est perdre le cluster. |
| **kube-scheduler** | Surveille les pods qui n'ont pas encore de node. Élimine les nodes incompatibles (resource requests, *taints*, *affinity*, *node selectors*), note les nodes restants et inscrit le meilleur choix dans le pod. Il **décide** du placement mais ne lance rien. |
| **kube-controller-manager** | Exécute les **controllers** intégrés : chacun est une control loop « observer → comparer au desired state → corriger ». Exemples : Deployment controller (crée les ReplicaSets), ReplicaSet controller (maintient le nombre de pods), Node controller (détecte les nodes en panne), Job controller, EndpointSlice controller. |
| **cloud-controller-manager** | Fait le lien avec le fournisseur cloud : crée les load balancers pour les Services de type `LoadBalancer`, configure les routes, retire les nodes dont la VM a disparu. Absent d'un cluster hors cloud. |

## Composants d'un node
| Composant | Rôle |
|---|---|
| **kubelet** | Agent présent sur chaque node. Récupère auprès de l'API les pods affectés à son node, demande au container runtime de les démarrer, exécute les **probes** (*liveness*, *readiness*) et remonte le statut des pods et du node. |
| **Container runtime** | Télécharge les images et exécute les conteneurs (containerd, CRI-O). Le kubelet le pilote via l'interface standard CRI (*Container Runtime Interface*). |
| **kube-proxy** | Traduit les objets Service en règles réseau (iptables, IPVS) sur le node, pour qu'une IP de Service soit répartie entre les pods correspondants. Certains **CNI plugins** eBPF (Cilium) le remplacent. |

Add-ons courants : le **cluster DNS** (CoreDNS ou kube-dns), qui résout `<service>.<namespace>.svc.cluster.local`, et le **CNI plugin** (*Container Network Interface*), qui donne une IP à chaque pod et relie les pods entre nodes.

## Ce qui se passe lors d'un `kubectl apply`
Exemple : déployer un Deployment de 3 replicas.
1. `kubectl` envoie le manifest à **kube-apiserver**, qui l'authentifie, l'autorise, le valide et l'enregistre dans **etcd**.
2. Le Deployment controller voit le nouvel objet et crée un **ReplicaSet** ; le ReplicaSet controller crée **3 pods** sans node attribué.
3. Le **kube-scheduler** voit ces pods en `Pending`, choisit un node pour chacun et l'inscrit dans le pod via l'API (*binding*).
4. Sur chaque node choisi, le **kubelet** voit le pod qui lui revient, demande au **container runtime** de télécharger l'image et de démarrer les conteneurs, puis remonte le statut `Running`.
5. Si un Service sélectionne ces pods, l'EndpointSlice controller enregistre leurs IP et **kube-proxy** met à jour les règles réseau de chaque node.
6. Si un pod meurt ensuite, le ReplicaSet controller constate qu'il n'en reste que 2 et en recrée un : c'est la **reconciliation**.

## Kubernetes objects de base
| Objet | Rôle |
|---|---|
| Pod | Plus petite unité déployable : un ou plusieurs conteneurs qui partagent réseau et volumes |
| ReplicaSet | Maintient un nombre donné de replicas identiques d'un pod |
| Deployment | Gère les ReplicaSets pour faire des *rolling updates* et des *rollbacks* |
| Service | IP et nom DNS stables devant un ensemble de pods |
| Namespace | Cloisonnement logique des objets d'un cluster |
| ConfigMap / Secret | Configuration et données sensibles injectées dans les pods |

## Chez Google Cloud Platform
| | [[GCP Google Kubernetes Engine]] |
|---|---|
| Kubernetes master (apiserver, etcd, scheduler, controllers) | Géré par Google, invisible : on n'accède qu'à l'API |
| Sauvegarde et haute disponibilité d'etcd | Assurées par Google (control plane régional sur un cluster régional) |
| Nodes | Mode Standard : **node pools** gérés par le client ; mode Autopilot : gérés par Google |
| cloud-controller-manager | Crée les load balancers Google (voir [[Choisir un load balancer]]) et les routes du VPC |
| Réseau des pods | Adresses IP du VPC (voir [[Adresses IP et réseaux VPC]]) ; GKE Dataplane V2 (eBPF) remplace kube-proxy |

## À retenir
- Tout passe par **kube-apiserver**, et tout l'état vit dans **etcd**.
- Le **scheduler** décide où, le **kubelet** exécute, les **controllers** corrigent les écarts.
- On ne crée pas des conteneurs, on déclare un desired state : Kubernetes le maintient dans la durée.
- Sur un service managé comme GKE, on ne gère plus le Kubernetes master, mais il faut comprendre son fonctionnement pour diagnostiquer un pod bloqué en `Pending` (scheduler) ou en `CrashLoopBackOff` (kubelet et application).

## Liens
- [[00 Accueil]]
- Catégorie : [[Conteneurs et Kubernetes]]
- Service : [[GCP Google Kubernetes Engine]]
- Concept : [[IaaS, PaaS, SaaS et serverless]]
- Documentation : https://kubernetes.io/docs/concepts/overview/components/
