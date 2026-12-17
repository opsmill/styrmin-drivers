# Styrmin drivers

The application drivers for [Styrmin](https://docs.styrmin.app/). A driver describes
how Styrmin installs, configures, backs up and upgrades one application: which Helm
chart to deploy, which settings an operator can change, and which actions to run during
the deployment lifecycle.

## Available drivers

| Driver | Application | Helm chart |
|--------|-------------|------------|
| `infrahub` | Infrahub 1.13 and later | `oci://registry.opsmill.io/opsmill/chart/infrahub` 5.0.0 |
| `infrahub-enterprise` | Infrahub Enterprise 1.13 and later | `oci://registry.opsmill.io/opsmill/chart/infrahub-enterprise` 5.0.0 |
| `infrahub-mcp` | Infrahub MCP server, for an existing Infrahub instance | `oci://registry.opsmill.io/opsmill/chart/infrahub-mcp` 0.1.0 |
| `semaphore` | Semaphore UI for Ansible, Terraform and other tools | `https://semaphoreui.github.io/charts/semaphore` 16.0.11 |
| `slurpit` | Slurpit network discovery and inventory | `oci://registry.opsmill.io/external/slurpit` 1.3.6 |
| `generic-app` | Any single-container HTTP application that listens on port 8080 ([documentation](https://docs.styrmin.app/docs/drivers/generic-app)) | `oci://ghcr.io/bjw-s-labs/helm/app-template` 5.2.1 |

## Load a driver

You need `styrminctl` connected to a Styrmin instance. To load from a fixed release,
replace `main` with a tag or commit.

```bash
styrminctl drivers load-version https://github.com/opsmill/styrmin-drivers.git main \
  --driver-directory drivers/infrahub
```

[Load a driver](https://docs.styrmin.app/docs/drivers/loading-drivers) describes the
other ways to load a driver and what happens after it is loaded.

### Infrahub 1.12 and earlier

The `infrahub` and `infrahub-enterprise` drivers run the Infrahub message bus on the Valkey
cache that the Infrahub chart installs, and do not deploy RabbitMQ, so they support only Infrahub 1.13 and later. To deploy
Infrahub 1.5 to 1.12, load both drivers from a commit that still deploys RabbitMQ, for
example `608d796`. Styrmin keeps every driver version it has loaded and binds each
deployment to the highest driver version that supports its Infrahub version.

## Before you deploy

### Credentials

The drivers contain fixed public credentials, including admin passwords, database
passwords and service tokens. Replace them with your own before a real deployment.

### Known issues

- slurpit: the service and ingress are not connected.

## Files in a driver directory

- `driver.styrmin.yml` (required): the driver specification. It lists the Helm chart,
  parameters, components, environment variables, services and actions.
- `values.j2.yml` (optional): a Jinja2 template that Styrmin renders into the Helm
  values.
- `actions.py` (required only when the specification declares actions): Prefect flows
  for the lifecycle actions, such as `upgrade`.
- `src/` (optional): application source, `Dockerfile` and Helm chart, for drivers that
  build their own application.

## Development drivers

`drivers/db-test` and `drivers/simple-app` are used to develop and test Styrmin. Do not
use them for real deployments. To load one, first:

1. Build and publish its application image.
2. Publish its Helm chart. For db-test, first fetch the MariaDB and MongoDB chart
   dependencies.
3. Replace the chart location (`db-test` or `simple-app`) in `driver.styrmin.yml` with
   the published chart URL.

Known issue: simple-app's `/probe` endpoint has no authentication and fetches any HTTP
URL.

## Add a driver

Create a directory under `drivers/` and follow
[Create a driver](https://docs.styrmin.app/docs/drivers/creating-a-driver). The guide
walks through each file and ends with a validation checklist.
