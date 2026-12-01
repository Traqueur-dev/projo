# Projo

Le ciné de l'appart : Jellyfin pour regarder, Seerr pour demander, et une page d'accueil qui réunit les deux pour les
proches. Ce dépôt contient tout ce qui fait Projo : son déploiement, sa page d'accueil et sa marque.

| Dossier | Contenu |
|---|---|
| `site/` | la page d'accueil, en HTML statique, servie sur `projo.ladwein.dev` |
| `branding/` | le logo et ses déclinaisons |
| `ansible/` | le déploiement : l'inventaire `vps` (la façade publique) ; plus tard l'inventaire du serveur de l'appart |

## Déployer

Depuis WSL, dans `~/projo/ansible` (jamais depuis un disque Windows : Ansible y ignore `ansible.cfg`) :

```bash
ansible-galaxy collection install -r requirements.yml
ansible-playbook -i inventories/vps playbooks/vps.yml --check --diff   # voir
ansible-playbook -i inventories/vps playbooks/vps.yml                  # appliquer
```

## Ce que l'hôte doit fournir

Le VPS fournit Docker et un Caddy commun, que ce dépôt n'installe pas : un réseau Docker partagé, un dossier où chaque
projet dépose le fichier de son site et un conteneur à recharger. Ils sont décrits par les valeurs `projo_edge_*` de
l'inventaire. Le rôle `site` refuse de continuer si le dossier des sites n'existe pas.

Sur le VPS, Projo dépose `projo.caddy` dans ce dossier et lance `projo-site`, un petit Caddy qui sert `site/` en lecture
seule sur le réseau partagé.

Uptime Kuma tourne aussi sur le VPS, mais n'écoute que sur son adresse NetBird (`projo_vps_netbird_ip`) : il n'est
joignable que depuis nos appareils du réseau NetBird, sur le port 3001.
