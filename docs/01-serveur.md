# Du PC Windows à K8s Copilot sur k3s

De zéro jusqu’à une application déployée sur Kubernetes, sur un PC Windows.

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
ip -4 a                           # affiche les adresses IP
sudo systemctl enable --now ssh   # démarre SSH, maintenant et à chaque boot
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
ssh-keygen -t ed25519      # crée la paire de clés
ssh-copy-id -p 2222 khaled@172.22.16.1   # copie la clé publique sur la VM
ssh -p 2222 khaled@172.22.16.1           # se connecte
```

Remplacer `khaled` et l’adresse par les vôtres.

## 7. Ansible (dans WSL)

Ansible décrit l’état voulu du serveur dans un fichier. Il se connecte par SSH, sans agent à installer, et exécute ses modules avec Python sur le serveur.

```bash
sudo apt update && sudo apt install -y ansible
eval "$(ssh-agent -s)" && ssh-add        # charge la clé SSH en mémoire
cd ~/k8s-gitops-platform/ansible
ansible -i inventory.yml all -m ping     # teste la connexion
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

## 9. Pipeline CI : de la validation à l’image

Le fichier `.github/workflows/ci.yml` se trouve dans le dépôt de l’application.

```mermaid
flowchart LR
  S[Gitleaks] --> I[Build, scan, publication]
  L[Lint] --> T[Tests] --> I
  I --> G[GHCR]
  I --> R[Release GitHub, tags v*]
```

| Job | Rôle |
|---|---|
| `secrets` | Gitleaks cherche des secrets dans tout l’historique Git |
| `lint` | black, isort et flake8 sur `src/` et `tests/` |
| `test` | pytest avec couverture, sur Python 3.10, 3.11 et 3.12 |
| `image` | Construit l’image, la scanne avec Trivy, puis la publie |
| `release` | Crée une Release GitHub pour un tag `v*` |

- Un push sur `main`, `develop` ou un tag `v*` publie l’image si les contrôles passent.
- Une pull request vers `main` lance les contrôles sans publier.
- Trivy bloque la publication pour une faille CRITICAL qui a un correctif.
- L’image `ghcr.io/khaled-projects1/k8s-copilot` reçoit deux tags : le SHA du commit et le nom de la branche ou du tag Git.

Un run réussi sur `develop` : les contrôles passent, puis l’image est publiée. « Create Release » est ignoré, car ce n’est pas un tag `v*`.

![Pipeline réussi](images/pipeline.png)

L’image publiée apparaît dans l’onglet **Packages** du compte GitHub, en accès privé.

![Image dans GHCR](images/ghcr.png)

## 10. Préparer le cluster (dans la VM)

Le chart Helm se trouve dans `~/k8s-copilot`.

### Namespace et accès à l’image privée

```bash
kubectl create namespace k8s-copilot   # espace réservé à l’application
read -rp "Utilisateur GitHub : " GH_USER
read -rsp "Token GHCR (read:packages) : " GH_TOKEN; echo   # saisie masquée
kubectl create secret docker-registry ghcr-pull -n k8s-copilot \
  --docker-server=ghcr.io --docker-username="$GH_USER" --docker-password="$GH_TOKEN"
unset GH_TOKEN
```

### Compte en lecture seule

```bash
kubectl create serviceaccount copilot-reader -n k8s-copilot
kubectl create clusterrolebinding copilot-reader --clusterrole=view \
  --serviceaccount=k8s-copilot:copilot-reader
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Secret
metadata:
  name: copilot-reader-token
  namespace: k8s-copilot
  annotations:
    kubernetes.io/service-account.name: copilot-reader
type: kubernetes.io/service-account-token
EOF
```

Le rôle `view` permet de lire sans modifier. Ce token n’expire pas : il faut le protéger.

### Kubeconfig du cluster

```bash
mkdir -p -m 700 ~/kubeconfigs
TOKEN=$(kubectl get secret copilot-reader-token -n k8s-copilot -o jsonpath='{.data.token}' | base64 -d)
CA=$(kubectl get secret copilot-reader-token -n k8s-copilot -o jsonpath='{.data.ca\.crt}')
(umask 077; cat > ~/kubeconfigs/k3s <<EOF
apiVersion: v1
kind: Config
clusters:
- name: k3s
  cluster:
    server: https://kubernetes.default.svc
    certificate-authority-data: $CA
users:
- name: reader
  user:
    token: $TOKEN
contexts:
- name: k3s
  context: {cluster: k3s, user: reader}
current-context: k3s
EOF
)
unset TOKEN CA
kubectl create secret generic copilot-kubeconfigs -n k8s-copilot --from-file=$HOME/kubeconfigs/
```

Pour ajouter un autre cluster : placer son kubeconfig en lecture seule dans `~/kubeconfigs/`, avec les fichiers existants, puis :

```bash
kubectl create secret generic copilot-kubeconfigs -n k8s-copilot \
  --from-file=$HOME/kubeconfigs/ --dry-run=client -o yaml | kubectl apply -f -
kubectl rollout restart deploy/k8s-copilot-api -n k8s-copilot
```

## 11. Déployer avec Helm (dans la VM)

Créer `~/my-values.yaml`, protégé par `chmod 600`. Ce fichier contient des secrets : **ne jamais le commiter**.

```yaml
image:
  tag: develop
imagePullSecrets:
  - name: ghcr-pull
kubeconfigSecret: copilot-kubeconfigs
secrets:
  SECRET_KEY: "<openssl rand -hex 32>"
  SMTP_HOST: "<serveur SMTP>"
  SMTP_PORT: "<port>"
  SMTP_USER: "<utilisateur>"
  SMTP_PASSWORD: "<mot de passe>"
  SMTP_FROM: "<expéditeur>"
  GROQ_API_KEY: "<clé IA>"
```

```bash
helm upgrade --install k8s-copilot ~/k8s-copilot -n k8s-copilot -f ~/my-values.yaml
kubectl rollout status deploy/k8s-copilot-api -n k8s-copilot
helm list -n k8s-copilot
kubectl get pods,svc -n k8s-copilot
```

`upgrade --install` installe l’application, ou la met à jour si elle existe.

![Release, pods et service](images/deploiement.png)

## 12. Accéder à l’application

Dans la VM, laisser cette commande ouverte (port 8000 vers le port 80 du service) :

```bash
kubectl port-forward -n k8s-copilot svc/k8s-copilot-api 8000:80
```

Sur Windows, dans un second PowerShell (tunnel SSH vers la VM) :

```powershell
ssh -p 2222 -L 8000:localhost:8000 khaled@127.0.0.1
```

Ouvrir http://localhost:8000, puis enregistrer le cluster dans la page **Clusters**.

![Page d’accueil](images/accueil.png)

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
| Assistant IA indisponible | Aucune clé d’IA dans le Secret | Ajouter une clé d’IA |
