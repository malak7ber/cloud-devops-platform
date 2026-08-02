\# Plateforme Cloud DevOps complète



\## Description



Mise en place d'une plateforme Cloud DevOps intégrant :

\- Containerisation Docker

\- Pipeline CI/CD avec GitHub Actions

\- Déploiement Kubernetes

\- Monitoring avec Prometheus et Grafana

\- Analyse de sécurité avec Trivy et Kubescape





\## Architecture du projet



Application Spring Boot

&#x20;       |

&#x20;       ↓

Docker

&#x20;       |

&#x20;       ↓

Docker Hub

&#x20;       |

&#x20;       ↓

GitHub Actions CI/CD

&#x20;       |

&#x20;       ↓

Kubernetes Cluster

&#x20;       |

&#x20;       ├── Application Pods

&#x20;       |

&#x20;       └── Monitoring

&#x20;             ├── Prometheus

&#x20;             └── Grafana





\## Technologies utilisées



\### Application

\- Java Spring Boot

\- Maven

\- MySQL





\### Conteneurisation

\- Docker

\- Docker Hub





\### CI/CD

\- GitHub Actions





\### Orchestration

\- Kubernetes





\### Monitoring

\- Prometheus

\- Grafana





\### Sécurité

\- Trivy

\- Kubescape





\### Infrastructure

\- AWS EC2

\- Kubernetes Cluster





\## Structure du projet





application/

Code source Spring Boot



cicd/

Docker

GitHub Actions



kubernetes/

Deployments

Services

Monitoring



security/

Trivy

Kubescape



screenshots/

Captures du projet







\## Résultats



\- Application conteneurisée avec Docker

\- Image publiée sur Docker Hub

\- Déploiement Kubernetes réalisé

\- Monitoring configuré

\- Scans de sécurité réalisés

\- Pipeline CI/CD automatisé



