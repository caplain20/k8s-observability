# k8s-observability

Migration de ma plateforme d'observabilité ([Projet-telemetrie](https://github.com/caplain20/Projet-telemetrie)) de Docker Compose vers Kubernetes, sur un cluster **k3s** local à un seul nœud (Fedora 45, 16 Go de RAM, budget 0 €).

## Avancement

- [x] **Semaine 1** : cluster k3s + kube-prometheus-stack (Prometheus, Grafana, Alertmanager) installé avec Helm
- [ ] **Semaine 2** : manifests du service FastAPI, limites de ressources, Secrets, 28 règles d'alerte en PrometheusRule, ServiceMonitor
- [ ] **Semaine 3** : Ingress (Traefik), mise à jour progressive et retour arrière, 3 pannes provoquées, durcissement sécurité

## Versions

| Composant | Version |
|---|---|
| k3s | v1.37.3+k3s1 |
| Helm | v4.2.2 |
| Grafana | v13.4.0 |

## Installation

```bash
# 1. Installer k3s (télécharger le script, le lire, puis le lancer)
curl -sfL https://get.k3s.io -o install-k3s.sh
sh install-k3s.sh

# 2. Donner l'accès au cluster à mon utilisateur
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER:$USER ~/.kube/config
chmod 600 ~/.kube/config
export KUBECONFIG=$HOME/.kube/config

# 3. Installer la stack de supervision
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace

# 4. Ouvrir Grafana sur http://localhost:3000
kubectl get pods -n monitoring
kubectl port-forward -n monitoring <nom-du-pod-grafana> 3000:3000
```

## Notes d'apprentissage

Notions, commandes et problèmes rencontrés : [NOTES.md](NOTES.md).

## Résultat de la semaine 1

Métriques du nœud collectées par Prometheus (node-exporter) et affichées dans Grafana :

![Tableau de bord Node Exporter](docs/img/grafana-node-exporter.png)
