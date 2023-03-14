
![Capture d’écran 2023-03-09 à 21 06 55](https://user-images.githubusercontent.com/63249471/225047374-7e4c1d06-2824-4d77-83d3-259dbca939d5.png)

## Explication du schéma du VPS

Le schéma représente comment les containers Docker seront agencés sur le VPS. On représente les différents réseaux via des Docker network pour permettre d'isoler les containers. Un container sera connecté à tous les réseaux pour permettre de faire le routage entre eux. On simule les postes utilisateurs avec un container par réseau.