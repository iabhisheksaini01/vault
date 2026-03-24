# Deploying Vault (Auto-Unseal + Raft) to Kubernetes

This directory replaces the Ansible playbook. In Kubernetes, we use the **Official HashiCorp Vault Helm Chart** instead of Ansible to deploy and manage the Vault cluster.

Kubernetes automatically manages IP addresses via internal DNS, meaning you no longer have to worry about changing public IPs or losing Raft consensus upon restarts.

## Prerequisites
- A running Kubernetes cluster.
- Helm installed locally (`brew install helm`).
- `kubectl` configured to talk to your cluster.

## Step 1: Deploy Transit Vault
We need a standalone Vault instance to act as the Transit Auto-Unseal server first.

1. Add the HashiCorp Helm repo:
   ```bash
   helm repo add hashicorp https://helm.releases.hashicorp.com
   helm repo update
   ```

2. Install the Transit Vault using our pre-configured values:
   ```bash
   helm install vault-transit hashicorp/vault -f transit/values.yaml
   ```

3. Initialize and configure the Transit Engine:
   ```bash
   # Wait for the pod to be running
   kubectl get pods

   # 1. Initialize
   kubectl exec -it vault-transit-0 -- vault operator init -key-shares=1 -key-threshold=1

   # 2. Unseal (Use the unseal key you just got)
   kubectl exec -it vault-transit-0 -- vault operator unseal <KEY>

   # 3. Log into Vault
   kubectl exec -it vault-transit-0 -- vault login <ROOT_TOKEN>

   # 4. Enable Transit & Create Key
   kubectl exec -it vault-transit-0 -- vault secrets enable transit
   kubectl exec -it vault-transit-0 -- vault write -f transit/keys/vault-unseal-key

   # 5. Create Policy & Setup Token
   kubectl exec -it vault-transit-0 -- sh -c 'echo "path \"transit/encrypt/vault-unseal-key\" { capabilities = [\"update\"] } path \"transit/decrypt/vault-unseal-key\" { capabilities = [\"update\"] }" > /tmp/transit-policy.hcl'
   kubectl exec -it vault-transit-0 -- vault policy write autounseal /tmp/transit-policy.hcl

   # 6. Generate the Auto-Unseal Token
   kubectl exec -it vault-transit-0 -- vault token create -orphan -policy="autounseal" -period="8760h"
   ```
   **CRITICAL: Copy the Token generated in step 6.**

## Step 2: Deploy Main Vault Cluster
Now we deploy the 3-node HA Raft cluster, which will automatically unseal itself against the Transit Vault.

1. Edit `vault/values.yaml`:
   - Replace `<PASTE_THE_TOKEN_FROM_STEP_1_HERE>` (under `extraEnvironmentVars -> VAULT_TOKEN`) with the Token from the Transit Vault step above.

2. Install the Main Cluster:
   ```bash
   helm install vault hashicorp/vault -f vault/values.yaml
   ```

3. Initialize the first node in the Main cluster:
   ```bash
   # Wait for vault-0, vault-1, vault-2 to appear (they will say 0/1 ready, which is normal until initialized)
   kubectl exec -it vault-0 -- vault operator init -recovery-shares=3 -recovery-threshold=2
   ```

**That's it!**
Because of the `seal "transit"` configuration block inside `vault/values.yaml`, nodes `vault-1` and `vault-2` will automatically unseal themselves via `vault-transit`, and then join the Raft cluster automatically using Kubernetes internal DNS.

---

## 🛑 How to "Wipe Data" (Recovery)
If the cluster ever fatally breaks (e.g. data corruption), wiping a Kubernetes StatefulSet is incredibly simple.

1. Delete the Vault Helm release:
   ```bash
   helm delete vault
   ```
2. Delete the Persistent Volumes (this is what actually wipes the data!):
   ```bash
   kubectl delete pvc data-vault-0 data-vault-1 data-vault-2
   ```
3. Re-install it:
   ```bash
   helm install vault hashicorp/vault -f vault/values.yaml
   ```
   *(And re-run the `init` command from Step 2.3)*
