# IOT — Inception of Things

## Description

Projet d'infrastructure as code combinant Vagrant, K3S, K3D, Docker et Kubernetes pour déployer des environnements virtualisés légers.

## Stack technique

- **Vagrant** — provisionnement des VMs
- **QEMU / libvirt** — hyperviseur
- **K3S** — distribution Kubernetes légère pour VMs
- **K3D** — K3S dans Docker
- **Docker** — conteneurisation
- **K8S** — orchestration de conteneurs


## Plugin

- vagrant plugin install vagrant-libvirt
- vagrant plugin install vagrant-nixos-plugin
## Structure du projet

```
.
├── install_tools.sh       # Script d'installation des dépendances
├── p1/                    # Part 1 — Cluster K3s avec Vagrant
├── p2/                    # Part 2 — Cluster K3s et 3 simple app
├── p3/                    # Part 3 — Cluster K3d avec Argo CD
└── bonus/                 # Bonus — Gitlab
```

## Lancement

```bash
# Installer les dépendances
./install_tools.sh

# Démarrer les VMs
vagrant up
```

## Commandes utiles

```bash
# Statut global des VMs
vagrant global-status --prune

# Se connecter à une VM
vagrant ssh <hostname>

# Vérifier les nœuds K3S depuis le serveur
vagrant ssh kdurouxS -c "sudo kubectl get nodes"

# Redémarrer et reprovisionner une VM
vagrant reload kdurouxS --provision

# Supprimer toutes les VMs
vagrant destroy -f

# Supprimer les domaines libvirt manuellement
sudo virsh undefine p1_kdurouxS
sudo virsh undefine p1_kdurouxSW
sudo virsh list --all --managed-save
```
