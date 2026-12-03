# ccna2
# Projet CCNA2 : VLAN, routage inter-VLAN et routage statique

Infrastructure réseau multi-sites pour l'entreprise **CyberNet Solutions**, réalisée avec Cisco Packet Tracer.

## Objectifs

- Segmentation par VLAN sur chaque site
- Routage inter-VLAN (router-on-a-stick, 802.1Q)
- Interconnexion des sites par liens série et routage statique

## Fichiers

- `project-vlan-intervlan-stattics.pkt` : topologie Packet Tracer complète
- `R11.txt`, `R12.txt`, ... : configurations des équipements
- Captures d'écran : pings et tables de routage

## Topologie

R12 est au centre et relie R11, R13 et R14.

- **Site 11** : R11 + SW11-1 (VLAN 111 à 114) + SERVEUR11-1
- **Site 13** : R13 + SW13-1 (VLAN 76, 78, 79) + SW13-2 (VLAN 4, 5)
- **Site 14** : R14 + SW14-1 + SERVEUR14-1

## Plan d'adressage

### VLANs (passerelle = dernière adresse utilisable, `.254`)

| Site | VLAN | Réseau | Service | Passerelle |
|---|---|---|---|---|
| 11 | 111 | 192.168.111.0/24 | Informatique | 192.168.111.254 |
| 11 | 112 | 192.168.112.0/24 | Administration | 192.168.112.254 |
| 11 | 113 | 192.168.113.0/24 | Technique | 192.168.113.254 |
| 11 | 114 | 192.168.114.0/24 | Direction | 192.168.114.254 |
| 13 | 4 | 172.16.4.0/24 | Production | 172.16.4.254 |
| 13 | 5 | 172.16.5.0/24 | Ressources Humaines | 172.16.5.254 |
| 13 | 76 | 172.16.76.0/24 | Marketing | 172.16.76.254 |
| 13 | 78 | 172.16.78.0/24 | Sécurité | 172.16.78.254 |
| 13 | 79 | 172.16.79.0/24 | Maintenance | 172.16.79.254 |

### Liens WAN et serveurs

| Lien | Réseau | Côté 1 | Côté 2 |
|---|---|---|---|
| R11 - R12 | 209.30.6.0/30 | R11 : .2 | R12 : .1 |
| R12 - R13 | 209.30.6.4/30 | R12 : .5 | R13 : .6 |
| R12 - R14 | 209.30.6.8/30 | R12 : .9 | R14 : .10 |
| R11 - Serveur 11 | 11.11.11.20/30 | R11 : .21 | Serveur : .22 |
| R14 - Serveur 14 | 14.14.14.60/30 | R14 : .61 | Serveur : .62 |

## Configuration des switchs

| Switch | Port | Mode | VLAN |
|---|---|---|---|
| SW11-1 | f0/4, f0/3, f0/2, f0/1 | access | 111, 112, 113, 114 |
| SW11-1 | g0/1 | trunk | 111-114 |
| SW13-2 | f0/2, f0/1 | access | 4, 5 |
| SW13-2 | g0/1 | trunk | 4, 5 |
| SW13-1 | f0/3, f0/1, f0/2 | access | 76, 78, 79 |
| SW13-1 | g0/1 | trunk | 76, 78, 79 |

## Routage inter-VLAN (router-on-a-stick)

Interface physique sans IP et activée (`no shutdown`), puis une sous-interface par VLAN :

```
interface g0/0.4
 encapsulation dot1q 4
 ip address 172.16.4.254 255.255.255.0
```

- R11 : `g0/2.111` à `g0/2.114`
- R13 : `g0/0.4`, `g0/0.5` et `g0/1.76`, `g0/1.78`, `g0/1.79`

## Routage statique

- **R12** (3 voisins) : une route précise par réseau distant (11 routes), avec le bon next-hop
  - vers R11 (`209.30.6.2`) : VLAN 111 à 114 et `11.11.11.20/30`
  - vers R13 (`209.30.6.6`) : VLAN 4, 5, 76, 78, 79
  - vers R14 (`209.30.6.10`) : `14.14.14.60/30`
- **R11, R13, R14** (1 seul voisin) : une route par défaut vers R12
  - R11 : `ip route 0.0.0.0 0.0.0.0 209.30.6.1`
  - R13 : `ip route 0.0.0.0 0.0.0.0 209.30.6.5`
  - R14 : `ip route 0.0.0.0 0.0.0.0 209.30.6.9`

## Vérifications

`show vlan brief`, `show interfaces trunk`, `show ip interface brief`, `show ip route`, puis pings croisés entre VLANs, entre sites et vers les serveurs.
