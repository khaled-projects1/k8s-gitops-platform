# Plateforme GitOps pour K8s Copilot

Projet d’apprentissage DevOps : déployer K8s Copilot sur un serveur Linux configuré automatiquement, sans cloud payant.

## État d’avancement

- [x] Serveur : VM Ubuntu, SSH par clé, pare-feu, k3s avec Ansible ([tutoriel](docs/01-serveur.md))
- [ ] CI : GitHub Actions et scan Trivy
- [ ] GitOps : Argo CD et Helm
- [ ] Supervision : Prometheus, Grafana, alerte Slack
- [ ] Sauvegarde, restauration et rapport d’incident

## Résultat de l’étape 1

Le playbook relancé ne change rien (`changed=0`) et le nœud k3s est `Ready`.

![Playbook relancé](docs/images/ansible-ok.png)
