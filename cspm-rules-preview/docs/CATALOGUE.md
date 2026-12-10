# Catalogue — sample rules

A sample of the library: ten rules per cloud, chosen to span the control families. The
full catalogue (1,223 rules deployable on a Cortex Cloud 2.3 tenant, 10 December 2026)
is delivered with the library; listing every rule here would add length without adding
evidence. No XQL is shown. Counts by cloud and family are in the [README](../README.md#catalogue).

**Reading the table.** *Validation* says how the rule was checked: counted on a tenant
against the equivalent Prisma Cloud query, carried over from source rules that were
validated that way, or deployable through the rule API with no assets of that type on
the validation tenants to count.

## AWS

10 of 607 rules.

| Id | Rule | Severity | Asset type | Family | Framework | Validation |
|---|---|---|---|---|---|---|
| COR-011 | AWS API Gateway REST API resource policy allows any principal to invoke | High | `AMAZON_API_GATEWAY_REST_API` | Network exposure | — | From validated source rules |
| CVR-155 | AWS EBS volume is not encrypted | High | `EBS_VOLUME` | Encryption & key management | CIS AWS 3.0 2.2.1 | From validated source rules |
| COR-164 | AWS root account has no hardware MFA device | High | `AWS_IAM_MFA_DEVICE` | Identity & access | CIS AWS 1.6 | From validated source rules |
| CVR-291 | AWS EKS control plane logging is disabled or incomplete | Medium | `EKS_CLUSTER` | Logging & monitoring | CIS EKS 2.1.1 | From validated source rules |
| AWS-081 | AWS DocumentDB cluster snapshot is publicly shared | High | `AWS_DOCDB_DB_CLUSTER_SNAPSHOT` | Data services (DB, storage, queues) | FSBP DocumentDB.3 | Validated |
| CVR-267 | AWS ECS task definition container runs as root, as ContainerAdministrator, or with no user set | High | `ECS_TASK_DEFINITION` | Compute & containers | FSBP ECS.10 | From validated source rules |
| CVR-273 | AWS ECS task definition sets no CPU or memory limits | Medium | `ECS_TASK_DEFINITION` | Backup & resilience | CIS Docker 5.10 / 5.11 | From validated source rules |
| AIC-010 | AWS SageMaker Studio domain allows direct internet access (not VPC-only) | High | `AMAZON_SAGEMAKER_DOMAIN` | AI services | — | From validated source rules |
| AWS-161 | AWS IAM customer policy allows sensitive resource-scopable actions on all resources | High | `AWS_IAM_POLICY` | IaC-derived | — | Counted; agrees with Prisma |
| TAG-001 | AWS resource is missing the mandatory tag `<TAG_KEY>` | Low | every taggable asset type (family row) | Tagging, naming, governance | — | Family row; filled per asset type with your value |

## Azure

10 of 366 rules.

| Id | Rule | Severity | Asset type | Family | Framework | Validation |
|---|---|---|---|---|---|---|
| COR-393 | Azure Key Vault has neither a private endpoint nor virtual network rules | High | `AZURE_KEY_VAULT` | Network exposure | 8.7 | From validated source rules |
| COR-414 | Azure Database for MySQL does not enforce SSL connections | High | `AZURE_MYSQL_SERVER` | Encryption & key management | 4.4.1 | From validated source rules |
| CVR-633 | Azure AKS cluster is not integrated with Entra ID (managed AAD) or still allows local accounts | High | `AZURE_KUBERNETES_CLUSTER` | Identity & access | CIS AKS 5.1.x | From validated source rules |
| COR-445 | Azure Database for PostgreSQL server parameter log_retention_days is 3 or less | Low | `AZURE_POSTGRESQL_SERVER` | Logging & monitoring | 4.3.6 | From validated source rules |
| CVR-666 | Azure Storage account Microsoft Defender for Storage is disabled | Medium | `AZURE_STORAGE_ACCOUNT` | Data services (DB, storage, queues) | CIS Azure 3.0 3.1.x | From validated source rules |
| CVR-543 | Azure Function app FTP deployment is not fully disabled | Low | `AZURE_APP_SERVICE` | Compute & containers | CIS Azure 3.0 9.9 | From validated source rules |
| COR-291 | Azure API Management is not zone-redundant | Low | `AZURE_API_MANAGEMENT_SERVICE` | Backup & resilience | — | From validated source rules |
| AIC-039 | Azure Databricks workspace does not use secure cluster connectivity (no public IP) | High | `AZURE_DATABRICKS_WORKSPACE` | AI services | — | From validated source rules |
| AZ-118 | Azure AKS system node pool does not carry the CriticalAddonsOnly taint | High | `AZURE_KUBERNETES_CLUSTER` | IaC-derived | — | Counted; agrees with Prisma |
| COR-416 | Azure Database for MySQL minimum TLS version is below 1.2 | High | `AZURE_MYSQL_SERVER` | Encryption & key management | 4.4.2 | From validated source rules |

## GCP

10 of 232 rules.

| Id | Rule | Severity | Asset type | Family | Framework | Validation |
|---|---|---|---|---|---|---|
| COR-495 | GCP App Engine firewall rule allows all sources | High | `GOOGLE_APP_ENGINE_FIREWALL_RULE` | Network exposure | — | From validated source rules |
| COR-493 | GCP Apigee X organization runtime database or instance disk is not CMEK-encrypted | Medium | `APIGEE_X_ORGANIZATION` | Encryption & key management | — | From validated source rules |
| COR-563 | GCP project IAM policy binds a role to allUsers or allAuthenticatedUsers | High | `GOOGLE_CLOUD_IAM_POLICY` | Identity & access | CIS GCP 1.x | From validated source rules |
| CVR-849 | GCP VPC firewall rule logging is disabled or does not include all metadata | Medium | `GOOGLE_VPC_FIREWALL_RULE` | Logging & monitoring | CIS GCP 3.0 3.x | From validated source rules |
| GCP-073 | GCP AlloyDB instance has a public IP enabled | High | `ALLOYDB_CLUSTER_INSTANCE` | Data services (DB, storage, queues) | Google best practice | Deploys; no assets of the type to check |
| GCP-098 | GCP legacy Container Registry (gcr.io) is still in use | Low | `CONTAINER_REGISTRY` | Compute & containers | Google deprecation | Cortex only (type not collected by Prisma) |
| COR-496 | GCP Bigtable instance has no multi-cluster routing or a single-zone cluster set | Low | `GOOGLE_CLOUD_BIGTABLE_INSTANCE` | Backup & resilience | — | From validated source rules |
| AIC-052 | GCP Vertex AI Workbench instance has a public IP | High | `WORKBENCH_INSTANCE` | AI services | — | From validated source rules |
| GCP-117 | GCP GKE cluster does not use Google Groups for RBAC | Low | `GOOGLE_KUBERNETES_ENGINE_CONTAINER_CLUSTER` | IaC-derived | — | Counted; agrees with Prisma |
| COR-576 | GCP project IAM policy grants a service-account impersonation role to a non-service-account principal | High | `GOOGLE_CLOUD_IAM_POLICY` | Identity & access | CIS GCP 1.8 | From validated source rules |

## OCI

10 of 17 rules.

| Id | Rule | Severity | Asset type | Family | Framework | Validation |
|---|---|---|---|---|---|---|
| COR-788 | OCI IAM password policy requires fewer than 15 characters for local users | Medium | `OCI_IAM_AUTHENTICATION_POLICY` | Identity & access | CIS OCI Foundations 1.5 intent | From validated source rules |
| OCI-038 | OCI notification topic has no active subscription | Medium | `OCI_NOTIFICATIONS_ONS_TOPIC` | Logging & monitoring | CIS OCI 2.0 3.3 | Deploys; no assets of the type to check |
| OCI-030 | OCI Autonomous Database is publicly accessible / not using a customer-managed key / Data Safe not registered | High | `OCI_DATABASE_AUTONOMOUS_DATABASE` | Data services (DB, storage, queues) | CIS OCI 2.0 4.x | Deploys; no assets of the type to check |
| OCI-034 | OCI OKE cluster API endpoint is public / nodes have public IPs / image verification disabled | High | `OCI_CONTAINERS_ARTIFACTS_KUBERNETES_CLUSTER` | Compute & containers | CIS OCI 2.0 | Deploys; no assets of the type to check |
| OCI-002 | OCI IAM policy allows a group to manage the Administrators group or IAM policies | High | `OCI_IAM_POLICY` | Identity & access | CIS OCI 2.0 1.3 | Validated |
| OCI-010 | OCI Cloud Guard is not enabled / reporting region not set | High | `OCI_CLOUDGUARD_CONFIGURATION` | Identity & access | CIS OCI 2.0 3.15 | Deploys; no assets of the type to check |
| OCI-005 | OCI IAM user DB credential is older than 90 days | Low | `OCI_IAM_USER_DB_CREDENTIAL` | Identity & access | CIS OCI 2.0 1.x | Deploys; no assets of the type to check |
| OCI-006 | OCI dynamic group matching rule is overly broad (any instance in tenancy) | Medium | `OCI_IAM_DYNAMIC_GROUP` | Identity & access | CIS OCI 2.0 1.x | Deploys; no assets of the type to check |
| OCI-008 | OCI resources are created in the root compartment | Low | `OCI_COMPUTE_INSTANCE` | Tagging, naming, governance | CIS OCI 2.0 1.14, 1.15 | Validated |
| OCI-026 | OCI Object Storage pre-authenticated request has no expiry within 7 days / grants write | Medium | `OCI_OBJECT_STORAGE_PREAUTHENTICATED_REQUEST` | Data services (DB, storage, queues) | CIS OCI 2.0 5.x | Deploys; no assets of the type to check |

## Alibaba

The 1 rule in this release.

| Id | Rule | Severity | Asset type | Family | Framework | Validation |
|---|---|---|---|---|---|---|
| ALI-008 | Alibaba RDS instance allows public access / SSL disabled / TDE disabled | High | `ALIBABA_CLOUD_RDS_INSTANCE` | Data services (DB, storage, queues) | CIS Alibaba Cloud 1.x 5.x | Deploys; no assets of the type to check |

## Post-quantum readiness

All 9 rules of the post-quantum readiness set (AWS 6, Azure 1, GCP 2). They find classical public-key cryptography: keys, TLS policies and certificate authorities that a quantum computer will break.

| Id | Rule | Severity | Asset type | Family | Framework | Validation |
|---|---|---|---|---|---|---|
| PQC-01 | AWS KMS asymmetric key used for encryption or key agreement | High | `AWS_KMS_KEY_ROTATION_STATUS` | Encryption & key management | NIST IR 8547 | Counted on two lab tenants |
| PQC-02 | AWS KMS asymmetric signing key uses a classical algorithm | Medium | `AWS_KMS_KEY_ROTATION_STATUS` | Encryption & key management | NIST IR 8547 | Counted on two lab tenants |
| PQC-03 | GCP KMS asymmetric decryption key uses a classical algorithm | High | `GOOGLE_CLOUD_KMS_CRYPTO_KEYS` | Encryption & key management | NIST IR 8547 | Deploys; counted, no such key on the validation tenants yet |
| PQC-04 | GCP KMS asymmetric signing key uses a classical algorithm | Medium | `GOOGLE_CLOUD_KMS_CRYPTO_KEYS` | Encryption & key management | NIST IR 8547 | Counted on two lab tenants |
| PQC-05 | AWS ALB / NLB secure listener without a post-quantum TLS policy | High | `AWS_LOAD_BALANCER` | Encryption & key management | NIST IR 8547 | Counted on two lab tenants |
| PQC-06 | AWS Classic Load Balancer with HTTPS / SSL listeners (no post-quantum option) | High | `AWS_CLASSIC_LOAD_BALANCER` | Encryption & key management | NIST IR 8547 | Counted on two lab tenants |
| PQC-07 | AWS Private CA with a classical key valid beyond 2030 | High | `ACM_PCA_CERTIFICATE_AUTHORITY` | Encryption & key management | NIST IR 8547 | Counted on two lab tenants |
| PQC-10 | Azure Application Gateway HTTPS listener without a post-quantum TLS policy | Low | `AZURE_APPLICATION_GATEWAY` | Encryption & key management | NIST IR 8547 | Counted on two lab tenants; inventory rule |
| PQC-11 | AWS ACM certificate in use with a classical key algorithm | Low | `ACM_CERTIFICATE` | Encryption & key management | NIST IR 8547 | Counted on two lab tenants; inventory rule |

## Notes

- **`<TAG_KEY>`** in a rule name is a parameter: the rule is filled with your organisation's value before deployment. See [FORMAT.md](FORMAT.md).
- **IaC-derived** rules were written to give a default IaC (build-time) rule a posture rule that checks the same control at run time.
- Framework references are the control the rule serves; a blank means the control came from organisations' own standards.
- **Post-quantum readiness** rules were written for that purpose, not from Prisma Cloud policies, so their validation is a count on two lab tenants beside a control query. Inventory rules flag every such asset until the provider offers a post-quantum option and are deployed disabled.
- Kubernetes-API checks and correlation rules are not part of this release.
