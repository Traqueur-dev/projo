# Projo

Le ciné de l'appart : Jellyfin pour regarder, Seerr pour demander, et une page d'accueil qui réunit les deux pour les
proches. Ce dépôt contient tout ce qui fait Projo : son déploiement, sa page d'accueil et sa marque.

| Dossier | Contenu |
|---|---|
| `site/` | la page d'accueil, en HTML statique, servie sur `projo.ladwein.dev` |
| `branding/` | le logo, et les thèmes de Jellyfin et de Seerr |
| `docs/` | le schéma de l'architecture |
| `ansible/` | le déploiement : l'inventaire `vps` (le frontal public) et l'inventaire `minipc` (le serveur maison) |

## L'architecture

![Le frontal public et le serveur maison, reliés par un tunnel NetBird](docs/architecture.svg)

Projo tient sur deux machines : un frontal, seul visible d'Internet, et un serveur maison, derrière la box, que rien
n'expose. Le schéma ne nomme ni hôte ni domaine : ils vivent dans `ansible/inventories/<hôte>/`, si bien que Projo se
réinstalle ailleurs en changeant seulement les inventaires.

## La médiathèque

![D'une demande dans Seerr au film dans Jellyfin, en passant par Sonarr, Radarr, Prowlarr et qBittorrent](docs/stack.svg)

Un proche demande un titre dans Seerr, qui le confie à Radarr pour un film, à Sonarr pour une série ou un animé. Ils le
cherchent par Prowlarr, qui connaît les indexeurs, puis envoient le torrent à qBittorrent, dont la seule sortie est le
tunnel de Gluetun vers AirVPN. Le téléchargement terminé dans `torrents/`, Sonarr ou Radarr le rangent dans `media/`
par un lien physique, Bazarr y ajoute les sous-titres, et Jellyfin le diffuse. Recyclarr, chaque nuit, aligne les
profils de qualité de Sonarr et Radarr sur les TRaSH Guides.

## Garde-fous pour la vidéo

Décidés le 1er décembre 2026, à appliquer à l'arrivée du serveur maison :

- **À l'appart, la vidéo ne passe jamais par le frontal.** Un DNS local sur le serveur maison (AdGuard Home, par exemple)
  répond que `jellyfin.<domaine>` est le serveur maison lui-même ; dehors, le DNS public répond le frontal. La même
  adresse marche partout, au plus court. Le serveur maison a son propre certificat pour ce nom, obtenu par Cloudflare
  sans ouvrir de port. À l'appart, on lit le fichier d'origine, sans limite, même en remux 4K (deux flux au plus).
- **Dehors, une limite de débit d'environ 10 Mbps par utilisateur** (Jellyfin, lecture à distance) : du 1080p propre,
  ce qui suffit sur un téléphone. Au-dessus, le serveur maison transcode en matériel. La limite peut se lever pour un
  compte précis.
- **Le frontal relaie, il ne transcode pas.** Son forfait actuel donne 8 To par mois et environ 300 Mbps ; au-delà de
  8 To, son débit tombe à 10 Mbps. On suit le volume dans le panneau de l'hébergeur les premiers mois.
- **Plan B si le frontal ne suffit plus :** baisser la limite, prendre un forfait plus gros, et seulement ensuite
  servir Jellyfin directement depuis la maison, ce qui expose la box et demande de durcir le serveur maison.

Avec ces réglages, en comptant chaque flux deux fois sur le frontal (entrée et sortie, par prudence), le forfait tient
environ 880 heures de visionnage à distance par mois, et une trentaine de flux à distance en même temps.

## Déployer

Depuis WSL, dans `~/projo/ansible` (jamais depuis un disque Windows : Ansible y ignore `ansible.cfg`) :

```bash
ansible-galaxy collection install -r requirements.yml
ansible-playbook -i inventories/vps playbooks/vps.yml --check --diff   # voir
ansible-playbook -i inventories/vps playbooks/vps.yml                  # appliquer
```

Le serveur maison se prépare de la même façon, avec ses propres rôles de base (compte `deploy`, SSH par clé, pare-feu,
Docker, NetBird) : il ne dépend pas du socle du VPS. Il est joint par son adresse NetBird, où qu'il soit branché. Le
premier passage se fait avec le compte créé à l'installation de Debian, après lui avoir confié la clé SSH :

```bash
ssh-copy-id ops@<adresse NetBird>
ansible-playbook -i inventories/minipc playbooks/home.yml -e ansible_user=ops --ask-become-pass
```

Ensuite, Ansible passe par `deploy`, sans mot de passe.

Les secrets du serveur maison (les clés d'API de Prowlarr, Sonarr et Radarr) vont dans
`inventories/minipc/group_vars/home/vault.yml`, chiffré par ansible-vault ; le mot de passe du coffre reste hors du
dépôt, dans un gestionnaire de mots de passe. Le playbook du serveur maison se lance donc avec `--ask-vault-pass`.

La bibliothèque et les téléchargements partagent un seul arbre, `/data` (`torrents/` et `media/`), pour qu'un
téléchargement terminé devienne un lien physique et non une copie. Tant que le disque n'est pas là, `/data` est sur le
SSD du système ; le disque sera monté sur `/data` avec le même arbre. Prowlarr, Sonarr et Radarr écoutent sur le réseau
de l'hôte, que le pare-feu réserve à NetBird, et la page d'admin les publie sous `http://admin.projo.internal/<appli>/`.

qBittorrent n'a pas d'autre sortie que le tunnel WireGuard de Gluetun vers AirVPN. Son rôle (`download`) attend les
valeurs d'AirVPN dans le coffre et ne s'exécute pas sans elles : `vault_airvpn_wireguard_private_key`,
`vault_airvpn_wireguard_preshared_key` et `vault_airvpn_wireguard_addresses` (le générateur de configuration de
l'espace client, en WireGuard, adresse IPv4 seule), et `vault_airvpn_forwarded_port` (le port réservé dans l'espace
client).

## Ce que l'hôte doit fournir

Le VPS fournit Docker et un Caddy commun, que ce dépôt n'installe pas : un réseau Docker partagé, un dossier où chaque
projet dépose le fichier de son site et un conteneur à recharger. Ils sont décrits par les valeurs `projo_edge_*` de
l'inventaire. Le rôle `site` refuse de continuer si le dossier des sites n'existe pas.

Sur le VPS, Projo dépose `projo.caddy` dans ce dossier et lance `projo-site`, un petit Caddy qui sert `site/` en lecture
seule sur le réseau partagé.

Les widgets de la page d'admin (lectures en cours, demandes, files de Sonarr et Radarr, téléchargements) lisent les
applis avec leurs clés, rangées dans `inventories/vps/group_vars/vps/vault.yml` : `vault_jellyfin_api_key`,
`vault_seerr_api_key`, `vault_prowlarr_api_key`, `vault_sonarr_api_key`, `vault_radarr_api_key`, `vault_bazarr_api_key`,
`vault_qbittorrent_username` et `vault_qbittorrent_password`. Un widget n'apparaît que si sa clé y est ; le playbook du
VPS se lance alors avec `--ask-vault-pass`.

Deux sites privés passent aussi par le Caddy commun, en HTTP et réservés aux adresses NetBird (`projo_netbird_range`) :
`http://admin.projo.internal`, la page d'admin (Homepage), et `http://uptime.projo.internal`, Uptime Kuma.

Jellyfin et Seerr sont publics, en HTTPS, sur `jellyfin.ladwein.dev` et `seerr.ladwein.dev` : le Caddy commun les
relaie vers le serveur maison par NetBird (`projo_jellyfin_upstream`, `projo_seerr_upstream`), sans rien ouvrir sur la
box. Leurs noms
sont des enregistrements A de la zone privée `projo.internal` de NetBird, vers l'adresse NetBird du VPS.
