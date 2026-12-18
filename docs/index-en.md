# Kestra Deployment Guide on Compute Nest

## Overview

Kestra is an open-source event-driven orchestration platform: declarative YAML turns scheduled jobs, data pipelines, scripts and API calls into observable, retryable workflows, with a built-in web console and REST API.

This Compute Nest service runs on a single ECS instance. The custom image already contains the Docker runtime, and the service consists of two containers: `kestra/kestra:v2.1.0` (application) and `postgres:18` (metadata storage). The database is only reachable between containers and exposes no external port.

The entry point is port 8080 on the instance's public IP. The service is authenticated with the **admin email** and **admin password** you provide at deployment time.

> This service is community-packaged and is not an official Kestra distribution. Kestra is a trademark of its owner.

## Billing

Deploying this service template itself is free. When you create a service instance you pay for:

- ECS instance type (minimum 4 vCPU / 16 GiB)
- System disk (fixed 200 GiB ESSD)
- Public bandwidth (fixed 5 Mbps)

Both pay-as-you-go and subscription billing are supported, and the estimated cost is shown before deployment.

## RAM permissions

A RAM user needs the following policies before creating a service instance.

| Policy name | Description |
| --- | --- |
| AliyunECSFullAccess | Manage ECS |
| AliyunVPCFullAccess | Manage VPC |
| AliyunROSFullAccess | Manage Resource Orchestration Service |
| AliyunComputeNestUserFullAccess | Manage Compute Nest consumer-side resources |

## Deployment procedure

1. Open the service instance creation page, select the region and zone, and provide the instance type, instance password, admin email and admin password. You can create a new VPC or reuse an existing VPC and vSwitch.

   [Deploy link](https://computenest.console.aliyun.com/service/instance/create/cn-hangzhou?type=user&ServiceId=service-0bb7a0b021924f5996e4)

   ![Create service instance](create-instance.png)

   Available instance types:

   | Instance type | vCPU | Memory |
   | --- | --- | --- |
   | ecs.u1-c1m4.xlarge | 4 | 16 GiB |
   | ecs.e-c1m4.xlarge | 4 | 16 GiB |
   | ecs.u1-c1m4.2xlarge | 8 | 32 GiB |
   | ecs.e-c1m4.2xlarge | 8 | 32 GiB |

   Application parameters:

   | Parameter | Description |
   | --- | --- |
   | Admin email | Kestra login account, defaults to `admin@example.com`; use your own address |
   | Admin password | Kestra login password used after deployment |

2. Review the cost breakdown, click **Next: Confirm Order**, accept the terms and click **Create Now**.

3. Wait until the instance reaches **Deployed**, then read `kestra_8080_url` in the **Outputs** section of the instance detail page.

   ![Instance detail](instance-detail.png)

4. Open `http://<public-ip>:8080` in a browser and sign in with the admin email and password.

   ![Kestra console](app.png)

## After deployment

### 1. Create your first workflow

Add a YAML workflow on the Code page. At minimum it needs `id`, `namespace` and `tasks`:

```yaml
id: hello
namespace: demo
tasks:
  - id: say_hello
    type: io.kestra.plugin.core.log.Log
    message: "hello from kestra"
```

Click Execute and inspect each task's status and logs on the Executions page.

### 2. Scheduled triggers

Add a `schedule` trigger to a workflow to run it on a cron expression — no extra scheduler required.

### 3. Task runners

For security, this deployment **does not mount the host Docker socket**, so tasks that run inside Docker containers (`io.kestra.plugin.docker.*`) fail by default. Shell and in-process Python tasks are unaffected. If you really need the Docker runner, mount `/var/run/docker.sock` in `/opt/kestra/docker-compose.yml` on the instance and restart, accepting the associated privilege risk.

### 4. Anonymous usage statistics

Anonymous telemetry is disabled through environment variables; the instance does not send runtime data to external services.

### 5. Data persistence

Workflow definitions and execution history live in the local Docker volumes `postgres-data` and `kestra-data`, and are **deleted when the instance is released**. Back them up beforehand, for example with `docker exec kestra-postgres-1 pg_dump ...`.

## Cleanup

Delete the service instance in the Compute Nest console to release the ECS instance, disks, EIP and network resources. This also removes workflows and execution data, so back up first.

## Support

- Repository: https://github.com/kestra-io/kestra
- Website: https://kestra.io
- Issues: GitHub Issues
