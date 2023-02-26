![Schéma VPS](https://github.com/severinRobert/AdminII-2023/blob/main/img/schema_vpn.png)
## Explication du schéma du VPS

Le schéma représente comment les containers Docker seront agencés sur le VPS. On représente les différents réseaux via des Docker network pour permettre d'isoler les containers. Un container sera connecté à tous les réseaux pour permettre de faire le routage entre eux. On simule les postes utilisateurs avec un container par réseau.