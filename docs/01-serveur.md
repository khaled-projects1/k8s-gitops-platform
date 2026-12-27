# Étape 1 : un serveur k3s configuré avec Ansible

De zéro jusqu’à un nœud Kubernetes prêt, sur un PC Windows.

```
WSL (Ansible) → SSH :2222 → Windows → VirtualBox (NAT) → VM Ubuntu :22 → k3s
```

## 1. Outils sur Windows

1. **VirtualBox** : https://www.virtualbox.org/wiki/Downloads
2. **WSL avec Ubuntu**, dans PowerShell en administrateur, puis redémarrer :
   ```powershell
   wsl --install -d Ubuntu
   ```
3. **Visual Studio Code** (facultatif) : https://code.visualstudio.com, avec l’extension « WSL ». `code .` ouvre le dossier courant.
4. **ISO Ubuntu Server** : https://ubuntu.com/download/server

## 2. Créer la VM

Dans VirtualBox : nouvelle machine, ISO Ubuntu Server, 2 CPU, environ 4 Go de RAM, disque d’au moins 25 Go, réseau **NAT**.

## 3. Installer Ubuntu Server (26.04.1 LTS)

On se déplace avec les flèches ou Tab, on valide avec Entrée, on coche avec Espace.

- Type : Ubuntu Server
- Disque : « Use an entire disk »
- Profil : nom d’utilisateur en minuscules, serveur `k8s`
- Cocher **Install OpenSSH server**
- Terminer avec **Reboot Now**

## 4. Vérifier le réseau et SSH (dans la VM)

```bash
ip -4 a
sudo systemctl enable --now ssh
```

`enp0s3` doit avoir l’adresse `10.0.2.15`. Sinon :

```bash
sudo netplan set ethernets.enp0s3.dhcp4=true
sudo netplan apply
```

## 5. Redirection de port

VirtualBox → Réseau → Avancé → Redirection de ports : TCP, port hôte **2222**, port invité **22**, champs IP vides. Avec une IP hôte vide, éviter les Wi-Fi publics.

## 6. Connexion par clé SSH (dans WSL)

```bash
ip route show default      # l’adresse de Windows, ex. 172.22.16.1
ssh-keygen -t ed25519
ssh-copy-id -p 2222 khaled@172.22.16.1
ssh -p 2222 khaled@172.22.16.1
```

Remplacer `khaled` et l’adresse par les vôtres.

## 7. Ansible (dans WSL)

Ansible décrit l’état voulu du serveur dans un fichier. Il se connecte par SSH, sans agent à installer, et exécute ses modules avec Python sur le serveur.

```bash
sudo apt update && sudo apt install -y ansible
eval "$(ssh-agent -s)" && ssh-add
cd ~/k8s-gitops-platform/ansible
ansible -i inventory.yml all -m ping
ansible-playbook -i inventory.yml site.yml -K
```

`-K` demande le mot de passe `sudo` du serveur.

### Rôle des fichiers

| Fichier | Rôle |
|---|---|
| [inventory.yml](../ansible/inventory.yml) | Indique quel serveur gérer et comment s’y connecter |
| [site.yml](../ansible/site.yml) | Le playbook : décrit l’état voulu du serveur |

### Contenu de inventory.yml

| Élément | Signification |
|---|---|
| `k8s` | Nom du serveur dans Ansible |
| `ansible_host` | Adresse de Windows vue depuis WSL, trouvée automatiquement |
| `ansible_port: 2222` | Port redirigé vers le SSH de la VM |
| `ansible_user` | Utilisateur du serveur |

### Structure de site.yml

| Mot-clé | Signification |
|---|---|
| `hosts: all` | Tous les serveurs de l’inventaire |
| `become: true` | Exécuter avec les droits sudo |
| `tasks` | Liste des actions, dans l’ordre |
| `loop` | Répéter une tâche pour plusieurs valeurs |
| `creates` | Ignorer la commande si le fichier existe déjà |
| `changed_when: false` | Une vérification ne compte pas comme un changement |
| `until` / `retries` | Réessayer jusqu’à la réussite |

### Ce que fait le playbook

| Tâche | Rôle |
|---|---|
| Installer ufw | Installe le pare-feu, attend si apt est occupé |
| Autoriser SSH | Ouvre le port 22 avant d’activer le pare-feu |
| Réseaux k3s | Autorise les pods et les services |
| Activer le pare-feu | Bloque les autres connexions entrantes |
| Télécharger le script | Récupère l’installateur k3s |
| Installer k3s | Installe une version fixée, seulement si k3s est absent |
| Vérifier le nœud | Attend l’état `Ready`, avec plusieurs essais |

Le playbook est **idempotent** : relancé sur un serveur déjà configuré, il affiche `changed=0`.

![Playbook relancé : changed=0](images/ansible-ok.png)

## 8. Vérifications (dans la VM)

```bash
sudo k3s kubectl get nodes
sudo ufw status
```

![Nœud Ready](images/noeud-ready.png)

![Pare-feu actif](images/pare-feu.png)

## Problèmes rencontrés

| Symptôme | Cause | Solution |
|---|---|---|
| `No route to host` en mode pont | La VM n’était pas joignable depuis WSL | NAT et redirection de port |
| Seule l’interface `lo` apparaît | `enp0s3` non configurée | `netplan set` puis `netplan apply` |
| `Login incorrect` | Identifiant ou mot de passe erroné (majuscule, clavier) | Utilisateur en minuscules, vérifier le clavier |
| `apt` attend un verrou | Mises à jour automatiques en cours | Attendre, ou `lock_timeout` dans Ansible |
| `ssh_askpass` avec Ansible | Clé protégée, agent SSH sans la clé | `ssh-agent` et `ssh-add` |
| Playbook bloqué au pare-feu | Cause non identifiée | Réussi après redémarrage du serveur |
| Push refusé (GH007) | E-mail privé dans le commit | Adresse `noreply` de GitHub |
