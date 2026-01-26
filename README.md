# DevOps Project 03: EKS, Helm, and GitOps

## RU: Описание
Цель: развернуть микросервисное приложение в AWS EKS, упаковать в Helm, настроить ingress, autoscaling и GitOps релизы через Argo CD.

Open source app: https://github.com/GoogleCloudPlatform/microservices-demo

## EN: Description
Goal: deploy a microservices application on AWS EKS, package it with Helm, configure ingress, autoscaling, and manage releases via GitOps using Argo CD.

Open source app: https://github.com/GoogleCloudPlatform/microservices-demo

## Scope
- Terraform: EKS, VPC, node groups, IAM, S3 remote state
- Ingress controller + TLS
- Helm chart with dev and prod values
- HPA and Cluster Autoscaler
- GitOps (Argo CD) with promotion flow
- Documentation and demo

## Deliverables
- EKS provisioned via Terraform
- App deployed via Helm
- GitOps configured and demonstrated
- README and architecture diagram
- Demo of GitOps deployment and scaling under load

## Acceptance Criteria
- App reachable via ingress
- Helm install/upgrade/rollback works
- Git commit drives deployment via Argo CD
- Autoscaling demonstrated with load test

## Repository Structure
- terraform/
- helm/
- gitops/
- docs/
