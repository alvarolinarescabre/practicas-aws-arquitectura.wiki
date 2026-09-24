# Prácticas AWS Solutions Architect

---

## 1. Conocimientos Esenciales de AWS

1. [IAM básico: usuarios, grupos, roles y políticas gestionadas vs. inline](https://github.com/alvarolinarescabre/fundamentos-iam-basico)
2. [Configuración de AWS CLI: perfiles, credenciales, regiones por defecto y primeros comandos](https://github.com/alvarolinarescabre/fundamentos-aws-cli-basico)
3. [EC2 fundamentos: lanzar una instancia, Security Groups básicos y conexión vía Session Manager](https://github.com/alvarolinarescabre/fundamentos-ec2)
4. [S3 fundamentos: crear un bucket, subir/descargar objetos, y permisos básicos](https://github.com/alvarolinarescabre/fundamentos-s3)
5. [Fundamentos RDS Multi-AZ, backups automaticos y snapshots](https://github.com/alvarolinarescabre/fundamentos-rds)

---

## 2. Diseño de Soluciones de Identidad y Gobernanza – Parte I

1. [IAM avanzado: políticas basadas en condiciones y límites de permisos (permission boundaries)](https://github.com/alvarolinarescabre/identidad-gobernanza-iam-avanzado/wiki)
2. [Roles IAM con `AssumeRole` y políticas de confianza (trust policies) dentro de una misma cuenta](https://github.com/alvarolinarescabre/identidad-gobernanza-iam-assumerole-trust-policies)
3. [Simulador de políticas IAM (Policy Simulator) y validación de políticas con IAM Access Analyzer](https://github.com/alvarolinarescabre/identidad-gobernanza-simulador-iam)
4. [IAM Access Analyzer: detección de accesos no deseados y validación de políticas antes de aplicarlas](https://github.com/alvarolinarescabre/identidad-gobernanza-iam-analyzer)
5. [Políticas basadas en recursos: bucket policies de S3 y políticas de KMS key, y cómo se combinan con políticas identity-based](https://github.com/alvarolinarescabre/identidad-gobernanza-policies-resources-based)


---

## 3. Diseño de Soluciones de Identidad y Gobernanza – Parte II

1. [Auditoría y Auto-Remediación de Buckets S3 Públicos](https://github.com/alvarolinarescabre/auditoria-bucket-s3)
2. [Auditoría y Bloqueo de Escalada de Privilegios en Tiempo Real](https://github.com/alvarolinarescabre/01-auditoria-bloque-de-escalada-de-usuario-iam)
3. [Auditoría Automatizada de Exposición de Secretos](https://github.com/alvarolinarescabre/auditoria-automatizada-exposicion-secretos)
4. [Auditoría de cumplimiento para detectar puertos](https://github.com/alvarolinarescabre/auditoria-regla-cumplimiento-detectar-puertos)
5. [Auditoría de creación de Access Keys sin MFA](https://github.com/alvarolinarescabre/auditoria-access-keys-sin-mfa)

---

## 4. Diseño de Soluciones de Monitorización

1. [Métricas y Dashboards con CloudWatch](https://github.com/alvarolinarescabre/observabilidad-metricas-dashboard-clodwatch)
2. [Alarmas y Notificaciones](https://github.com/alvarolinarescabre/observabilidad-alarmas-notificaciones)
3. [Logs centralizados con CloudWatch Logs](https://github.com/alvarolinarescabre/observabilidad-logs-centralizados)
4. [Trazabilidad distribuida con X-Ray](https://github.com/alvarolinarescabre/observabilidad-x-ray)
5. [Observabilidad de contenedores (ECS)](https://github.com/alvarolinarescabre/observabilidad-ecs-fargate-container-insights)

---

## 5. Diseño de Soluciones de Almacenamiento de Datos – Parte I

1. [Storage Ciclo de vida de datos en S3 (Lifecycle Rules hacia Glacier)](https://github.com/alvarolinarescabre/storage-ciclo-vida-s3)
2. [EBS Volumenes gp3 vs io2, snapshots y restauracion](https://github.com/alvarolinarescabre/storage-ebs-volumenes)
3. [Storage EFS compartido entre multiples instancias EC2](https://github.com/alvarolinarescabre/storage-efs-vs-ebs)
4. [Storage Replicación multi-región de S3 (CRR) con control de versiones](https://github.com/alvarolinarescabre/storage-s3-crr)
5. [AWS Backup: políticas centralizadas de respaldo multi-servicio](https://github.com/alvarolinarescabre/storage-aws-backup)

---

## 6. Diseño de Soluciones de Almacenamiento de Datos – Parte II

1. [Database DynamoDB - tablas, claves primarias y CRUD basico](https://github.com/alvarolinarescabre/database-dynamodb-crud)
2. [Database SQS: Colas estándar, visibilidad de mensajes y dead-letter queues](https://github.com/alvarolinarescabre/database-fudamentos-sqs)
3. [Database ElastiCache para Redis — Cache-aside pattern delante de RDS](https://github.com/alvarolinarescabre/database-elasticache-redis-rds)
4. [Database RDS Read Replicas: Escalado de lecturas y replicación asíncrona](https://github.com/alvarolinarescabre/database-rds-replicas)
5. [AWS DMS: migración de bases de datos heterogéneas hacia AWS](https://github.com/alvarolinarescabre/database-aws-dms)

---

## 7. Diseño de Soluciones de Integración de Aplicaciones

1. [Serverless Orquestation Step Functions — Máquina de estados secuencial con manejo de errores y reintentos](https://github.com/alvarolinarescabre/serverless-orq-step-functions)
2. [Serverless Orquestation Integracion Serverless: EventBridge - bus personalizado y reglas de filtrado](https://github.com/alvarolinarescabre/serverless-orq-eventbridge)
3. [Serverless Orquestation SNS + SQS Fan-out: Un evento, múltiples consumidores desacoplados](https://github.com/alvarolinarescabre/serverless-orq-fanout)
4. [Serverless Orquestation EventBridge + Step Functions — Arquitectura orientada a eventos (coreografía vs orquestación)](https://github.com/alvarolinarescabre/serverless-orq-choreo-vs-orch)
5. [Serverless Orquestation Step Functions — Patrón Saga para transacciones distribuidas con compensación](https://github.com/alvarolinarescabre/serverless-orq-saga-pattern)

---

## 8. Diseño de Soluciones de Red – Parte I

1. [Networking Security Groups vs Network ACLs — Capas de filtrado con estado y sin estado](https://github.com/alvarolinarescabre/networking-security-groups-vs-nacls)
2. [Networking VPC Endpoints — Acceso privado a S3 y DynamoDB sin salir a internet](https://github.com/alvarolinarescabre/networking-vpc-endpoints)
3. [Networking VPC Peering — Conectividad entre VPCs con rutas y grupos de seguridad cruzados](https://github.com/alvarolinarescabre/neworking-vpc-peering)
4. [Networking AWS Transit Gateway — Hub-and-spoke para múltiples VPCs y conectividad centralizada](https://github.com/alvarolinarescabre/networking-transit-gateway-hub-and-spoken)
5. [Networking VPC Flow Logs + análisis de tráfico — Auditoría y detección de anomalías de red](https://github.com/alvarolinarescabre/networking-vpc-flow-logs)

---

## 9. Diseño de Soluciones de Red – Parte II

1. [Networking Route 53 — Zonas hospedadas, registros A/CNAME/Alias y resolución básica](https://github.com/alvarolinarescabre/networking-fundamentos-route53)
2. [Networking ALB + Path-Based Routing — Enrutamiento por ruta hacia múltiples Target Groups](https://github.com/alvarolinarescabre/networking-alb-path-based-routing)
3. [Networking Route 53: políticas de enrutamiento avanzadas (latencia, geolocalización, failover)](https://github.com/alvarolinarescabre/networking-route53-advanced)
4. [Networking AWS Global Accelerator: enrutamiento global con IP anycast](https://github.com/alvarolinarescabre/networking-aws-global-accelerator)
5. [Networking AWS PrivateLink — Publica tu Propio Servicio con VPC Endpoint Service](https://github.com/alvarolinarescabre/networking-aws-privatelink)

---

## 10. Diseño de Soluciones de Infraestructura – Parte I

1. [EC2: tipos de instancia, Auto Scaling Groups y políticas de escalado](https://github.com/alvarolinarescabre/infraestructura-ec2-auto-scaling-groups)
2. [Lambda: fundamentos serverless, límites y patrones de invocación](https://github.com/alvarolinarescabre/infraestructura-lambda-serverless)
3. [ECS con Fargate: contenedores gestionados sin administrar servidores](https://github.com/alvarolinarescabre/infraestructura-ecs-fargate)
4. [EKS: fundamentos de Kubernetes gestionado en AWS](https://github.com/alvarolinarescabre/infraestrutura-aws-eks)
5. [Elastic Beanstalk: despliegue simplificado de aplicaciones web](https://github.com/alvarolinarescabre/infraestrutura-elastic-beanstalk)

---

## 11. Diseño de Soluciones de Infraestructura – Parte II

1. [Arquitecturas Serverless: Framework de Decisión y Arquitectura de Referencia](https://github.com/alvarolinarescabre/arquitecturas-serverless-framework-arquitectura)
2. [Arquitecturas Serverless: Patrones de Datos — Single-Table Design en DynamoDB ](https://github.com/alvarolinarescabre/arquitecturas-serverless-single-table-design)
3. [Arquitecturas Serverless: Multi-Tenancy y Aislamiento de Costes](https://github.com/alvarolinarescabre/arquitecturas-serverless-multi-tenancy)
4. [AWS Systems Manager: gestión de parches, sesiones y automatización de flotas](https://github.com/alvarolinarescabre/infraestructura-aws-system-manager)
5. [Infraestructura Arquitecturas de Caché Multi-Capa — CloudFront + ElastiCache](https://github.com/alvarolinarescabre/infraestructura-cache-multi-capa)

---

## 12. Diseño de Soluciones de Continuidad del Negocio

1. [Estrategias de backup y recuperación: RPO/RTO y AWS Backup](https://github.com/alvarolinarescabre/continuidad-negocio-rpo-rto)
2. [Arquitecturas Multi-AZ: alta disponibilidad dentro de una región](https://github.com/alvarolinarescabre/continuidad-negocio-arquitectura-multi-az)
3. [Disaster Recovery: pilot light, warm standby y multi-sitio activo-activo](https://github.com/alvarolinarescabre/continuidad-negocio-pilot-light)
4. [AWS Elastic Disaster Recovery (DRS): recuperación ante desastres gestionada](https://github.com/alvarolinarescabre/continuidad-negocio-aws-drs)
5. [Simulacros de Failover — Pruebas Controladas de Conmutación por Error](https://github.com/alvarolinarescabre/continuidad-negocio-aws-fis)

---

## 13. Controles de Seguridad

1. [Cifrado en reposo y en tránsito: KMS, ACM y gestión de claves](https://github.com/alvarolinarescabre/controles-seguridad-cifrado)
2. [AWS WAF y Shield: protección contra ataques web y DDoS](https://github.com/alvarolinarescabre/controles-seguridad-aws-waf-and-shield)
3. [GuardDuty y Security Hub: detección de amenazas y postura de seguridad centralizada](https://github.com/alvarolinarescabre/controles-seguridad-guarduty-security-hub)
4. [AWS Secrets Manager — Gestión Segura de Credenciales con Rotación Automática](https://github.com/alvarolinarescabre/controles-seguridad-aws-secrets-manager)
5. [Protección de API Gateway con WAF, CloudFront y Lambda Authorizer](https://github.com/alvarolinarescabre/controles-seguridad-apigw-waf)