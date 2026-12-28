# Azure Cost Comparison: AKS vs Azure Container Apps

## 1. Purpose
This document compares the estimated monthly cost of hosting the Churn Prediction API using Azure Kubernetes Service (AKS) and Azure Container Apps.

All prices are approximate USD reference prices. Actual costs depend on Azure region, subscription discounts, resource usage, and configuration.

## 2. Assumptions

- Currency: USD.
- Billing period: 730 hours per month.
- Workload: one small Churn Prediction API.
- AKS: two Linux Standard_D2s_v5 worker nodes.
- AKS cluster management: Standard tier for the production estimate.
- Container Apps: Consumption plan, 0.5 vCPU and 1 GiB memory per active replica.
- Container Apps can scale to zero when there is no traffic.

## 3. Estimated AKS Cost

| Component | Assumption | Monthly estimate |
|---|---|---:|
| Worker node 1 | D2s v5 Linux | $70.08 |
| Worker node 2 | D2s v5 Linux | $70.08 |
| Cluster management | Standard tier, $0.10/hour | $73.00 |
| **Estimated total** | | **$213.16** |

AKS Free tier removes the cluster management fee, but worker nodes and other infrastructure are still charged. Under that option, the estimated total is approximately $140.16/month.

## 4. Estimated Azure Container Apps Cost

Azure Container Apps Consumption plan charges based on active vCPU-seconds, memory GiB-seconds, and requests.

The monthly free grant includes:
- 180,000 vCPU-seconds.
- 360,000 GiB-seconds.
- 2 million requests.

For a small application with one 0.5 vCPU / 1 GiB replica, running continuously for 730 hours:

- vCPU usage: 0.5 × 730 × 3,600 = 1,314,000 vCPU-seconds.
- Memory usage: 1 × 730 × 3,600 = 2,628,000 GiB-seconds.

Actual billable usage depends on active and idle time, replica count, and the applicable regional rates. Scaling to zero can reduce compute costs when the application receives no traffic.

## 5. Comparison

| Factor | AKS | Azure Container Apps |
|---|---|---|
| Kubernetes management | Customer manages workloads and cluster configuration | Azure manages the platform |
| Scaling | Kubernetes HPA and cluster scaling | Built-in replica scaling |
| Scale to zero | Not typical for a continuously available AKS workload | Supported |
| Operational complexity | Higher | Lower |
| Cost predictability | More predictable with fixed nodes | Depends on consumption |
| Best fit | Complex workloads needing Kubernetes control | Small APIs and event-driven workloads |

## 6. Conclusion

Azure Container Apps is generally a simpler and potentially more cost-effective choice for a small API with variable traffic because it supports consumption-based billing and scale-to-zero.

AKS provides more control over Kubernetes resources and is suitable when Kubernetes-specific capabilities, custom orchestration, or multiple services are required. However, running worker nodes continuously creates a baseline cost even when traffic is low.

For this Churn Prediction API, Azure Container Apps Consumption is a reasonable cost-conscious hosting option, while AKS is a better fit when the project specifically requires Kubernetes and GitOps capabilities.

## 7. References

- Azure Kubernetes Service pricing:
  https://azure.microsoft.com/en-us/pricing/details/kubernetes-service/
- Azure Container Apps pricing:
  https://azure.microsoft.com/en-us/pricing/details/container-apps/
- Azure Container Apps billing:
  https://learn.microsoft.com/en-us/azure/container-apps/billing
- Azure Linux Virtual Machines pricing:
  https://azure.microsoft.com/en-us/pricing/details/virtual-machines/linux/

*Note: These figures are illustrative estimates, not a live Azure quote. Storage, networking, monitoring, container registry, backups, and data transfer may add costs.*

## 8. Lab 6 — Local LLM Cost Benchmark

### Environment

The LLM was deployed locally using the GitHub Container Registry image:

- Image: `ghcr.io/ehdaa-rami/ai381-lab6-llm:e78a476`
- Model: `qwen2.5:3b`
- Deployment option: Local cloud-size simulation
- CPU limit: 2 CPUs
- Memory limit: 4 GB
- Estimated infrastructure cost: $0.216/hour
- Benchmark requests: 8
- Maximum generated tokens per request: 128

### Measured Results

| Metric | Concurrency 1 | Concurrency 4 |
|---|---:|---:|
| TTFT median (s) | 0.10 | 16.02 |
| TTFT worst (s) | 0.11 | 17.75 |
| Tokens/sec | 10.8 | 12.3 |
| Cost per 1M tokens | $5.55 | $4.88 |

### Analysis

The benchmark shows that concurrency 4 achieved slightly higher throughput than concurrency 1. However, its time to first token increased significantly, indicating higher waiting time under concurrent requests with the limited CPU and memory resources.

The estimated cost per million tokens was lower at concurrency 4 because the measured throughput was higher.

These results are based on a local resource-limited deployment and an assumed hourly infrastructure cost. They are estimates, not actual Azure billing figures.

