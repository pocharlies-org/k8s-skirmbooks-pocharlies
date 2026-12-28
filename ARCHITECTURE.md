# ARCHITECTURE.md — k8s-skirmbooks-pocharlies

> Manifiestos GitOps de **Skirmbooks** (contabilidad/gestoría de Skirmshop): UI, backend, workers de banca/facturas/clasificación,
> CronJobs, KEDA y navegador AEAT. Solo manifiestos (35 ficheros en `k8s/`); el código vive en `skirmbooks-gestoria-src`.
> Escrito por `architect` (SC-1426).

## 1. Clientes y versiones

| cliente | repositorio / ruta | versión desplegada | cómo se despliega |
|---|---|---|---|
| `skirmbooks-ui` (host `skirmbooks.e-dani.com`) | `k8s/` | `skirm427-gasto-doble-20261109` (`@sha256:c231e59a…`; migraciones PreSync con el mismo release, D12) | ArgoCD app `skirmbooks` |
| Backend y workers (banca, facturas, clasificador, deh/dehu, ledger-layers) | `backend-deployments.yaml`, `banking-*`, `classifier-*`… | **un único tag** `skirmbooks-backend:skirm915-369-20261223` (`@sha256:5c840ebe…`) en sus 63 usos; `aeat-browser` es imagen propia (`skirmbooks-aeat-browser:v0.1.4`; el CronJob `skirmbooks-dehu-fetch` sigue en `v0.1.2`, que no declara colas) | ídem |
| CronJobs (accounting-sweep, banking-daily-sync, klarna, paypal, cobros/facturas digest, deh-poll…) | `k8s/*-cron.yaml` | mismas imágenes | ídem |

Clientes del producto: web (UI) y el MCP/tools de Skirmbooks vía `/skirmshop-plugins` del AgentGateway (`skirmbooks_reconcile_*`).

## 2. Dependencias, en ambos sentidos

- **Depende de** — Postgres compartido (`postgres-shared-rw.databases`, bd `skirmbooks`), RabbitMQ de Synapse (KEDA `backend-keda.yaml`,
  `classifier-keda.yaml`; ver `docs/synapse-keda-rabbitmq-scaling.md`), Tink (banca), AEAT/DEHú, 1Password/ExternalSecrets
  (`backend-secrets.yaml`, `skirmbooks-ui-secrets`), SSO por app: chain `sso-skirmbooks-chain` + `oauth2-proxy-skirmbooks` (ns `keycloak`;
  `k8s-infra-pocharlies/docs/sso-por-app.md`).
- **Dependen de él** — gestoría/contabilidad de Skirmshop, Synapse (eventos), el tool `skirmbooks_reconcile_upload_invoice` del gateway.
  Migraciones SQL en `skirmbooks-gestoria-src` (`migrations/*.sql`).
- **ArgoCD** `skirmbooks`: repo `pocharlies-org/k8s-skirmbooks-pocharlies`, path `k8s`, tronco **`main`** (`origin/main` = d7a5bf3), sync automático.

## 3. Stack

| pieza | versión | para qué | no se usa en su lugar |
|---|---|---|---|
| Kustomize (directorio plano) | — | render | Helm |
| KEDA ScaledObjects | — | autoescala por cola | HPA por CPU |
| Imágenes `skirmbooks-backend` / `skirmbooks-ui` (código en otro repo) | ver §1 | app | — |

## 4. Componentes compartidos

| concepto | pieza canónica | ruta | quién la usa |
|---|---|---|---|
| Entry points de digest (`synapse_adapter_banking.facturas_digest` / `cobros_digest`) | CronJobs digest-only | `k8s/facturas-cron.yaml`, `cobros-digest-cron.yaml` | este repo (comentarios: tag y digest se bumpean juntos) |
| Secretos de UI | `docs/p1-vault-eso/` | ídem | UI |
| Billing | `docs/p4-billing/` | ídem | plan de facturación (no aplicado) |

## 5. Cómo se construye aquí

Un worker/cron nuevo = manifiesto en `k8s/` con la misma imagen de backend y su `command` de módulo Python. Un bump de imagen debe
actualizar **todos** los manifiestos que la comparten (los comentarios del repo avisan de que «si se separan, se separan mal»).

## 6. Tests y validaciones

Sin tests propios. `kustomize build k8s` por el CI estándar. Los tests del código están en `skirmbooks-gestoria-src`.

## 7. CI/CD y despliegue

- `ci.yml` → `reusable-ci.yml@ac96743b…`; `pr-review.yml`. Sin `release.yml` (imágenes en el repo de código).
- Despliegue: merge a `main` → ArgoCD. **Validación en producción**: UI tras SSO, `skirmbooks_reconcile_summary` por el gateway, último
  Job de cada CronJob `Complete`, colas KEDA vacías. Synced ≠ funcionando. Pendiente de ejecutar.

## 8. Decisiones y trampas

- `2026-05-23` · migrado desde Docker en sauvage (`shared-postgres/gestoria` → `skirmbooks`).
- 2026-10-17 (SKIRM-184) · un único tag de `skirmbooks-backend`: hasta entonces convivían cinco y los workers derivaban. Un bump nuevo sigue tocando los 61 usos a la vez (§5).
- SSO propio con cookie host-only `_skirmbooks_sso` (independiente de `_edani_sso`); los roles salen de `X-Auth-Request-Groups`.
- Comentario del propio repo: un digest-only de `facturas_digest` NO es `facturas_daily`; no cambiar el entrypoint por error.
- 2026-12-28 (SKIRM-986) · LiteLLM se pide por `local-flash`, nunca por el modelo concreto (OCR de la UI, invoicing y fiscal-validator). Keys `skirmbooks` y `skirmbooks-ui` selladas sin nube. El alias debe estar en `_ON_PREM_MODELS` del fiscal-validator (`skirmbooks-gestoria-src`).

Última verificación contra el código: 2026-10-01 · d7a5bf3 (origin/main)
