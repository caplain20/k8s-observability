# Notes d'apprentissage Kubernetes

## Semaine 1 : cluster k3s et stack de supervision

### Notions

- **Cluster** : un groupe de machines gérées comme une seule. Ici, un seul nœud : mon PC Fedora.
- **Nœud (node)** : une machine du cluster, qui fait tourner les Pods.
- **Plan de contrôle** : le cerveau. Serveur d'API (seule porte d'entrée, port 6443), planificateur (choisit le nœud de chaque Pod), base de données de l'état voulu (SQLite dans k3s).
- **kubelet** : l'agent de chaque nœud, qui lance les conteneurs avec containerd.
- **Pod** : la plus petite unité gérée par Kubernetes. Un ou plusieurs conteneurs qui partagent la même IP et les mêmes volumes.
- **Sidecar** : conteneur assistant dans le même Pod (Grafana en a 2 pour charger ses tableaux de bord).
- **k3s** : Kubernetes allégé en un seul programme, certifié conforme par la CNCF.
- **kubeconfig** : fichier avec l'adresse du cluster et mon certificat. Qui l'a contrôle le cluster : chmod 600, jamais dans git.
- **Namespace** : dossier logique dans le cluster, comme une OU d'Active Directory.
- **Helm** : gestionnaire de paquets de Kubernetes. Chart = paquet, values = réglages, release = une installation avec des révisions.
- **Prometheus Operator** : robot qui configure Prometheus à partir d'objets Kubernetes.
- **Secret** : objet pour les données sensibles. Encodé en base64, PAS chiffré. Pour chiffrer : SOPS ou Sealed Secrets.
- **port-forward** : tunnel entre un port local et un Pod, comme `ssh -L`. Il s'arrête avec la commande.

### Commandes

| Commande | Rôle |
|---|---|
| `kubectl get nodes` | Liste les nœuds |
| `kubectl get pods -A` | Liste les Pods de tous les namespaces |
| `kubectl get pods -n monitoring -w` | Suit les Pods en direct (Ctrl+C pour sortir) |
| `kubectl top node` | CPU (en millicœurs) et RAM du nœud |
| `kubectl logs <pod> -c <conteneur> --tail=20` | 20 dernières lignes de journal |
| `kubectl port-forward -n <ns> <pod> 3000:3000` | Tunnel vers le Pod |
| `helm install <release> <chart> -n <ns> --create-namespace` | Installe un chart |

### Problèmes rencontrés

- **Port 6443 déjà ouvert** : la zone FedoraWorkstation ouvre les ports 1025 à 65535 par défaut. Trop large pour un serveur, à revoir en semaine 3.
- **`sudo k3s` introuvable** : sudo ne cherche pas dans /usr/local/bin. Solution : chemin complet.
- **Grafana « Unknown error »** : le tunnel avait été coupé par Ctrl+C. Un mauvais mot de passe aurait affiché « Invalid username or password ». Leçon : lire l'erreur exacte, puis remonter navigateur, tunnel, Pod.
- **Espace invisible dans user.email** : repéré avec `cat -A`.

### Observations

- k3s vide : environ 1,3 Go de RAM.
- La stack de supervision ajoute environ 1,8 Go (55 % puis 66 % de 16 Go).
