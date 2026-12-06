# Runbook : serveur web Debian

## 1. Vue d'ensemble

- Fournisseur : AWS EC2 (région eu-north-1)
- Système : Debian GNU/Linux 13 (trixie)
- IP publique : M: 37.69.216.174 | Y: 88.166.64.200
- Rôle : serveur web Nginx pour un site statique, avec scripts de déploiement et de monitoring

## 2. Accès

- Connexion SSH par clé : `ssh admin@<IP>`. La clé privée (`.pem`, droits `600`) ne se partage pas : chacun a ajouté sa clé publique dans `~/.ssh/authorized_keys`.
- Comptes : `admin` (accès initial), `devops` (déploiement), `developer` (développement).
- Shell par défaut : Fish pour `root`, `devops` et `developer`.

## 3. Utilisateurs et groupes

| Utilisateur | Groupes | Rôle |
|---|---|---|
| devops | deployment, developers | Déploiement |
| developer | deployment | Développement |

- Ajout aux groupes avec `usermod -aG` : le `-a` ajoute sans effacer les groupes existants.
- Vérification : `id <utilisateur>`.
- Les groupes sont définis dans `/etc/group`.

## 4. Arborescence et permissions

| Chemin | Droits | Propriétaire:groupe |
|---|---|---|
| /var/www/production | 750 | root:deployment |
| /var/www/production/app | 755 | devops:deployment |
| /var/www/production/logs | 750 | devops:deployment |
| /var/www/production/config | 640 | root:developers |
| /var/www/staging | 750 | root:deployment |
| /var/www/staging/app | 755 | developer:deployment |
| /var/www/staging/logs | 750 | developer:deployment (choix d'équipe) |
| /var/www/staging/config | 640 | root:developers (choix d'équipe) |
| /var/www/shared/uploads | 775 | root:deployment |

**ACL pour Nginx.** `production` est en 750, donc `www-data` (l'utilisateur de Nginx) ne pouvait pas le traverser, ce qui donnait une erreur 403. Solution retenue :

```
setfacl -m u:www-data:x /var/www/production
```

Cette ACL donne uniquement le droit de traverser le dossier, rien d'autre. Contrôle : `getfacl /var/www/production`.

## 5. Services

### Nginx

Site : `/etc/nginx/sites-available/myapp`, activé par un lien dans `sites-enabled`.

- Racine : `/var/www/production/app`
- Cache : `expires 1y` sur les images, CSS et JS (en-têtes `Expires` et `Cache-Control: max-age`)
- En-têtes de sécurité : `X-Frame-Options SAMEORIGIN`, `X-Content-Type-Options nosniff`
- Pages d'erreur : 404, 500, 502, 503, 504
- Contrôle : `sudo nginx -t` puis `sudo systemctl reload nginx`

### Fail2ban

Configuration dans `/etc/fail2ban/jail.local`, jail `sshd`.

- `maxretry=5`, `findtime=10m`, `bantime=10m`
- `ignoreip` : nos adresses, pour ne pas nous bannir
- Contrôle : `sudo fail2ban-client status sshd`

## 6. Scripts et automatisation

- `/home/devops/devops/deploy.sh` : clone ou met à jour le dépôt GitHub, bascule sur la branche, copie le HTML et le CSS vers `/var/www/esgi`, vérifie le déploiement. Options : `-l` (logs Nginx en temps réel) et `-h` (aide). Se lance avec `sudo`.
- `/home/devops/devops/monitoring.sh` : vérifie nginx et ssh, le disque (80 %), la mémoire (90 %), le CPU (80 %) et la réponse HTTP. Le rapport est écrit dans `/var/log/devops/monitoring-AAAA-MM-JJ.log`.
- Timer systemd `monitoring.timer` : lance le monitoring toutes les 5 minutes. <À COMPLÉTER : contenu des fichiers .service et .timer>

**Limite connue.** `deploy.sh` copie vers `/var/www/esgi` (consigne du sujet), alors que Nginx sert `/var/www/production/app`. Les deux dossiers sont donc distincts.

## 7. Procédures

| Action | Commande |
|---|---|
| Déployer | `sudo -iu devops`, puis `cd ~/devops && sudo ./deploy.sh` |
| Voir l'état du timer | `systemctl list-timers monitoring.timer` |
| Lire le dernier rapport | `sudo cat /var/log/devops/monitoring-$(date +%F).log` |
| Recharger Nginx | `sudo nginx -t && sudo systemctl reload nginx` |
| Voir les IP bannies | `sudo fail2ban-client status sshd` |
| Débannir une IP | `sudo fail2ban-client set sshd unbanip <IP>` |

## 8. Dépannage

| Symptôme | Cause | Solution |
|---|---|---|
| `Permissions 0664 ... are too open` à la connexion SSH | Clé privée lisible par d'autres utilisateurs | `chmod 600 linuxvps.pem` |
| 403 Forbidden sur le site | `www-data` ne peut pas traverser `/var/www/production` | ACL `setfacl -m u:www-data:x` |
| `nginx -t` : `invalid number of arguments in "error_page"` | Espace manquant entre le code et le chemin | Écrire `error_page 500 /500.html;` |
| `sudo: ... command not found` sur le script | `/home/devops` est en 750 et le fichier n'était pas exécutable | `chmod +x`, lancer depuis le compte `devops` |
| `apt update` : dépôt Fish non signé | Clé GPG du dépôt absente | Retirer le dépôt (Fish existe dans Debian) ou ajouter la clé |

## 9. Sécurité

- Authentification SSH par clé, clé privée en droits 600
- Fail2ban actif sur SSH
- Droits restrictifs sur `/var/www` (principe du moindre privilège, ACL plutôt que 777)
- À améliorer : désactiver l'authentification par mot de passe, activer un pare-feu, changer le port SSH
