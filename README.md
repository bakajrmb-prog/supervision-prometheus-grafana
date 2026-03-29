# Stack de Supervision - Fiche Technique 8

## Description
Solution de supervision complete deployee avec Docker Compose.

## Composants
- **Prometheus** : Collecte des metriques (port 9091)
- **Node Exporter** : Metriques systeme CPU, RAM, disque, reseau
- **cAdvisor** : Metriques des conteneurs Docker
- **Blackbox Exporter** : Sonde HTTP disponibilite des services
- **Grafana** : Visualisation et dashboards (port 3001)

## Acces
- Prometheus : http://localhost:9091
- Grafana : http://localhost:3001 (admin/admin)

## Demarrage
```bash
docker-compose up -d
```

## Dashboards Grafana
- 1860 : Node Exporter Full
- 19792 : cAdvisor Dashboard
- Blackbox Monitor : personnalise

## Alertes configurees
- CPU Warning > 80% / Critical > 90%
- RAM Warning > 75% / Critical > 90%
- Disque Warning > 80% / Critical > 90%
- Service HTTP Down
