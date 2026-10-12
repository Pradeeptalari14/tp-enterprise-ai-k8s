[![Ecosystem](https://img.shields.io/badge/Portfolio%20Ecosystem-341%20Studios-6366f1.svg)](https://pradeeptalari.me/projects/)
[![Architecture DAG](https://img.shields.io/badge/Architecture-DAG%20%26%20Course-10b981.svg)](https://pradeeptalari.me/tools/repo-learning/)

# Enterprise K8s AI Platform Studio

This repository contains the target configuration and SRE runtime files compiled by the **Enterprise K8s AI Platform Studio** dashboard module.

## 🚀 Description
Orchestrate end-to-end AI platform environments on Kubernetes. Provision Ray clusters, GPU node pools, and vLLM scale rules.

## 🛠️ Specification Matrix
- **Primary Configuration File**: `/deploy/platform/k8s_platform.yaml`
- **Execution Command**: `kubectl apply -f k8s_platform.yaml`
- **Validation Command**: `kubectl get deployments -n enterprise-ai-platform`

## 📋 How to Run & Validate

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Pradeeptalari14/tp-enterprise-ai-k8s.git
   cd tp-enterprise-ai-k8s
   ```

2. **Run Execution Target:**
   ```bash
   kubectl apply -f k8s_platform.yaml
   ```

3. **Verify Runtime Stability:**
   ```bash
   kubectl get deployments -n enterprise-ai-platform
   ```

## 🔐 Security & Best Practices
* **Secret Isolation**: Use organization-level secrets (or SSM parameter hooks) rather than hardcoded environment variables inside files.
* **Pull Request Lifecycles**: Protect default branch merges with validation checks before merging code changes.

---
*Synchronized with [Enterprise K8s AI Platform Studio Studio](https://pradeeptalari.me/tools/enterprise-ai-k8s/) & [Repository Learning DAG](https://pradeeptalari.me/tools/repo-learning/) — [Talari Pradeep Portfolio](https://pradeeptalari.me)*
