
![Capture d’écran 2023-05-20 à 11 14 45](https://github.com/severinRobert/AdminII-2023/assets/63249471/72e74c3a-8225-4405-a184-2e9a8a26f3fd)



## Explication du schéma du VPS

Le schéma représente comment les containers Docker seront agencés sur le VPS. On représente les différents réseaux via des Docker network pour permettre d'isoler les containers. Un container sera connecté à tous les réseaux pour permettre de faire le routage entre eux. On simule les postes utilisateurs avec un container par réseau.