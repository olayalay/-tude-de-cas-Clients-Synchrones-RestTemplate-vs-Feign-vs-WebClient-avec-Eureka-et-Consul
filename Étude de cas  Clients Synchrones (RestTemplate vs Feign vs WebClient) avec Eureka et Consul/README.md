# Étude de cas : Clients Synchrones (RestTemplate vs Feign vs WebClient) avec Eureka et Consul

Ce projet compare les performances et l'intégration de trois clients HTTP synchrones dans un environnement de microservices avec découverte de services via Eureka et Consul.

## Structure du projet
- **eureka-server** : Serveur de découverte Eureka
- **service-client** : Service consommateur utilisant RestTemplate, Feign et WebClient
- **service-voiture** : Service fournisseur de données de voitures

## Lancement du projet
1. Démarrer `eureka-server`
2. Démarrer `service-voiture`
3. Démarrer `service-client`

## Tests de performance
Le fichier `test_plan.jmx` (JMeter) permet de lancer des tests de charge sur les différents clients.

## Auteur
*Version adaptée avec commentaires mis à jour pour le dossier Bureau*