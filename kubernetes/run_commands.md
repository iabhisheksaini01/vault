# =========================================================
# VAULT HA + AUTO-UNSEAL KUBERNETES DEPLOYMENT STEPS
# =========================================================

# STEP 1: ADD HELM REPO
# ---------------------------------------------------------
helm repo add hashicorp https://helm.releases.hashicorp.com
helm repo update


# STEP 2: DEPLOY TRANSIT VAULT (AUTO-UNSEAL SERVER)
# ---------------------------------------------------------
helm install vault-transit hashicorp/vault -f transit/values.yaml

# Wait for vault-transit-0 to be Running (Ready 0/1 is fine)
kubectl get pods


# STEP 3: INITIALIZE & SETUP TRANSIT VAULT
# ---------------------------------------------------------
# Run this to get your Transit Root Token & Unseal Key
kubectl exec -it vault-transit-0 -- vault operator init -key-shares=1 -key-threshold=1

# Unseal it (Paste the Unseal Key from above)
kubectl exec -it vault-transit-0 -- vault operator unseal

# Login (Paste the Root Token from above)
kubectl exec -it vault-transit-0 -- vault login

# Enable Transit Engine
kubectl exec -it vault-transit-0 -- vault secrets enable transit
kubectl exec -it vault-transit-0 -- vault write -f transit/keys/vault-unseal-key

# Create Policy and Auto-Unseal Token
kubectl exec -it vault-transit-0 -- sh -c 'echo "path \"transit/encrypt/vault-unseal-key\" { capabilities = [\"update\"] } path \"transit/decrypt/vault-unseal-key\" { capabilities = [\"update\"] }" > /tmp/transit-policy.hcl'
kubectl exec -it vault-transit-0 -- vault policy write autounseal /tmp/transit-policy.hcl

# RUN THIS TO GET YOUR MAIN TOKEN:
kubectl exec -it vault-transit-0 -- vault token create -orphan -policy="autounseal" -period="8760h"
# COPY THE "token" FROM THE OUTPUT EXACTLY!


# STEP 4: DEPLOY MAIN VAULT CLUSTER
# ---------------------------------------------------------
# 1. Open vault/values.yaml
# 2. Go to line 10: VAULT_TOKEN: "REPLACE_WITH_TOKEN_FROM_TRANSIT_SETUP"
# 3. Replace the text with the Token you just copied and save the file.

# Now install the Main Cluster
helm install vault hashicorp/vault -f vault/values.yaml

# Wait for vault-0, vault-1, vault-2 to appear
kubectl get pods


# STEP 5: INITIALIZE THE MAIN CLUSTER
# ---------------------------------------------------------
# Run this ONCE on the first node:
kubectl exec -it vault-0 -- vault operator init -recovery-shares=3 -recovery-threshold=2
# (Save these Output Recovery Keys securely!)

# The other nodes (vault-1 and vault-2) will automatically join the Raft cluster 
# and automatically unseal themselves!


# STEP 6: VERIFICATION
# ---------------------------------------------------------
# Check Raft Cluster Peers
kubectl exec -it vault-0 -- vault operator raft list-peers

# Check Unseal Status
kubectl exec -it vault-1 -- vault status
