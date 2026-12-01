# Projo

Le ciné de l'appart : Jellyfin pour regarder, Seerr pour demander, et une page d'accueil qui réunit les deux pour les
proches. Ce dépôt contient tout ce qui fait Projo : son déploiement, sa page d'accueil et sa marque.

| Dossier | Contenu |
|---|---|
| `site/` | la page d'accueil, en HTML statique, servie sur `projo.ladwein.dev` |
| `branding/` | le logo, et les thèmes de Jellyfin et de Seerr |
| `docs/` | le schéma de l'architecture |
| `ansible/` | le déploiement : l'inventaire `vps` (la façade publique) ; plus tard l'inventaire du serveur de l'appart |

## L'architecture

![Le frontal public et le serveur maison, reliés par un tunnel NetBird](docs/architecture.svg)

Projo tient sur deux machines : un frontal, seul visible d'Internet, et un serveur maison, derrière la box, que rien
n'expose. Le schéma ne nomme ni hôte ni domaine : ils vivent dans `ansible/inventories/<hôte>/`, si bien que Projo se
réinstalle ailleurs en changeant seulement les inventaires.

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

Deux sites privés passent aussi par le Caddy commun, en HTTP et réservés aux adresses NetBird (`projo_netbird_range`) :
`http://admin.projo.internal`, la page d'admin (Homepage), `http://uptime.projo.internal`, Uptime Kuma, et
`http://jellyfin.projo.internal` et `http://seerr.projo.internal`, un Jellyfin et un Seerr d'essai pour travailler le
thème en attendant le mini-PC. Leurs noms
sont des enregistrements A de la zone privée `projo.internal` de NetBird, vers l'adresse NetBird du VPS.
