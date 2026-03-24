# HashiCorp Vault Cluster — Full Documentation

> Ye document poora Vault Ansible role ka workflow, architecture, aur har ek option/feature detail mein explain karta hai.

---

## 📐 Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        YOUR INFRASTRUCTURE                       │
│                                                                  │
│   ┌──────────────────┐          ┌────────────────────────────┐  │
│   │  TRANSIT SERVER  │          │     VAULT RAFT CLUSTER     │  │
│   │  (vault-transit) │◄────────►│  vault-01  vault-02  vault-03│ │
│   │                  │  auto-   │  (Leader)  (Follower)(Follower)│
│   │  • File storage  │  unseal  │                            │  │
│   │  • Transit seal  │  token   │  • Raft consensus          │  │
│   │  • No HA needed  │          │  • Shared encrypted data   │  │
│   └──────────────────┘          └────────────────────────────┘  │
│                                                                  │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │              ANSIBLE CONTROLLER (Your Mac)               │  │
│   │  transit_vault_keys.txt   vault_cluster_keys.txt         │  │
│   └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📂 File Structure

```
ansible-role-vault/
├── test.yml                    ← Main entry playbook (3 plays)
├── reset_transit.yml           ← One-time reset for transit node
├── unseal.yml                  ← Manual unseal trigger playbook
├── transit_vault_keys.txt      ← Auto-generated: Transit keys + root token (KEEP SECURE!)
├── transit_autounseal_token.txt← Auto-generated: Token for cluster auto-unseal
├── vault_cluster_keys.txt      ← Auto-generated: Cluster root token + recovery key (KEEP SECURE!)
│
└── vault/                      ← Ansible Role
    ├── inventory.ini           ← Server IP addresses and groups
    ├── defaults/main.yml       ← All configurable variables
    ├── tasks/
    │   ├── main.yml            ← Role entry: install + configure + start
    │   ├── install.yml         ← Install Vault binary, user, directories
    │   ├── configure.yml       ← Deploy vault.hcl + vault.service from templates
    │   ├── transit_setup.yml   ← Init transit vault, setup engine, generate token
    │   └── cluster_init.yml    ← Initialize Raft cluster on vault-01
    ├── templates/
    │   ├── vault.hcl.j2        ← Vault configuration template
    │   └── vault.service.j2    ← Systemd service template
    └── handlers/
        └── main.yml            ← Restart handler (triggered on config change)
```

---

## ⚙️ Inventory — `vault/inventory.ini`

```ini
[transit]
vault-transit ansible_host=3.110.132.182 is_transit_server=true

[vault_cluster]
vault-01 ansible_host=13.233.174.200
vault-02 ansible_host=13.201.44.3
vault-03 ansible_host=65.0.134.60

[all:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=/Users/abhishek/Downloads/vault-2.pem
ansible_ssh_common_args='-o StrictHostKeyChecking=no'
```

| Variable | Kya karta hai |
|---|---|
| `[transit]` group | Transit Vault server. `is_transit_server=true` se ye storage "file" use karta hai (Raft nahi) |
| `[vault_cluster]` group | 3-node Raft cluster. Ye sab Transit se auto-unseal hote hain |
| `ansible_host` | Server ka public/private IP |
| `is_transit_server=true` | Is variable se `vault.hcl.j2` ko pata chalta hai ki transit config generate karo |

---

## 🔧 Variables — `vault/defaults/main.yml`

| Variable | Default | Kya karta hai |
|---|---|---|
| `vault_version` | `1.15.4` | Vault binary version jo download hogi |
| `vault_user` | `vault` | Vault process kis Linux user se chalega |
| `vault_group` | `vault` | Vault process ki Linux group |
| `vault_bin_path` | `/usr/local/bin` | Vault binary kahan rakhi jayegi |
| `vault_config_path` | `/etc/vault` | `vault.hcl` kahan banega |
| `vault_data_path` | `/var/lib/vault` | Vault data (Raft/File storage) kahan rahega |
| `vault_port` | `8200` | Vault API ka port |
| `vault_cluster_port` | `8201` | Raft cluster communication ka port |
| `vault_api_addr` | `http://<node-ip>:8200` | Is node ka public API address |
| `is_transit_server` | `false` | `true` = transit config, `false` = Raft + auto-unseal config |
| `vault_main_nodes` | `groups['vault_cluster']` | Raft retry_join ke liye sabhi cluster node names |
| `vault_transit_address` | `http://<transit-ip>:8200` | Transit server ka URL (inventory se auto-detect) |
| `vault_transit_key_name` | `vault-unseal-key` | Transit engine mein key ka naam |
| `vault_transit_token` | `changeme...` | Static fallback (runtime pe dynamic token se override hota hai) |
| `vault_transit_token_dynamic` | `""` | Play 2 mein transit node se token inject hota hai |

---

## 🎭 playbook flows — `test.yml` (3 Plays)

### Play 1 — Transit Vault Setup

**Targets:** `transit` group (sirf `vault-transit`)

**Steps:**
1. `install.yml` → unzip, vault user/group, directories, binary download
2. `configure.yml` → `vault.hcl` (file storage, no seal block), `vault.service`
3. Systemd start + enable
4. `transit_setup.yml` (post_task) → Full transit init + engine setup

**`transit_setup.yml` detail:**

```
Wait for port 8200 ready
  ↓
Check: Is Transit Vault initialized? (GET /v1/sys/init)
  ↓
If NOT initialized:
  → vault operator init -key-shares=3 -key-threshold=2
  → Save keys to transit_vault_keys.txt (on your Mac)
  
If YES initialized:
  → Check if transit_vault_keys.txt exists locally
  → If yes: read root token + unseal keys from file
  → If no: ❌ FAIL (file required, see Recovery section)
  ↓
Check: Is sealed? (GET /v1/sys/seal-status)
  ↓
If sealed:
  → vault operator unseal <key1>
  → vault operator unseal <key2>
  ↓
Check: Is transit/ secret engine enabled?
  → If not: vault secrets enable transit
  ↓
Create encryption key:
  → vault write -f transit/keys/vault-unseal-key
  ↓
Write autounseal policy (encrypt + decrypt permissions)
  ↓
Apply policy: vault policy write autounseal ...
  ↓
Generate token: vault token create -orphan -policy=autounseal -period=8760h
  → Save token to transit_autounseal_token.txt (on your Mac)
  → Store as Ansible fact: dynamic_transit_token
```

---

### Play 2 — Cluster Nodes Setup

**Targets:** `vault_cluster` group (vault-01, vault-02, vault-03)

**Key magic here:**
```yaml
vars:
  vault_transit_token_dynamic: "{{ hostvars['vault-transit']['dynamic_transit_token'] }}"
```
Play 1 mein generate hua token, Play 2 mein automatically inject hota hai `vault.hcl` mein.

**Steps:**
1. `install.yml` → same as transit
2. `configure.yml` → `vault.hcl` (Raft storage + Transit seal block with real token), `vault.service`
3. Systemd start + enable
4. Handler trigger (agar config change hua) → `systemctl restart vault`

**Generated `vault.hcl` on cluster nodes:**
```hcl
storage "raft" {
  path    = "/var/lib/vault"
  node_id = "vault-01"
  retry_join { leader_api_addr = "http://vault-02-ip:8200" }
  retry_join { leader_api_addr = "http://vault-03-ip:8200" }
}

seal "transit" {
  address   = "http://transit-ip:8200"
  key_name  = "vault-unseal-key"
  token     = "hvs.REAL_TOKEN_HERE"   ← injected dynamically
}

listener "tcp" { address = "0.0.0.0:8200"; tls_disable = "true" }
api_addr     = "http://node-ip:8200"
cluster_addr = "http://node-ip:8201"
```

---

### Play 3 — Cluster Initialization

**Targets:** Only `vault-01` (first node in `vault_cluster` group)

**`cluster_init.yml` detail:**

```
Wait for port 8200
  ↓
Check: Already initialized?
  ↓
If NOT initialized:
  → vault operator init -recovery-shares=1 -recovery-threshold=1
  
  ⚠️  NOTE: Transit seal hone ki wajah se:
       - Unseal keys NAHI banenge
       - Sirf Recovery Keys banenge (emergency use ke liye)
       - Vault KHUD AUTO-UNSEAL ho jayega via Transit!
  
  → Save to vault_cluster_keys.txt:
       Root Token: hvs.XXXX
       Recovery Key 1: YYYY
  
If YES initialized:
  → Skip (idempotent)
  ↓
Verify: sealed=false confirm karo
```

---

## 🔑 Key Files (Dhyan se rakhein!)

### `transit_vault_keys.txt`
```
Root Token: hvs.XXXXXX          ← Transit Vault ka admin token
Unseal Key 1: AAAAA             ← Transit unseal key (2 of 3 chahiye)
Unseal Key 2: BBBBB
Unseal Key 3: CCCCC
```
**Kab chahiye:** Transit server restart/seal hone par (Ansible automatically use karta hai)

### `vault_cluster_keys.txt`
```
Root Token: hvs.YYYYYY          ← Cluster ka admin token → vault login mein use karo
Recovery Key 1: DDDDD           ← Emergency recovery ke liye
```
**Kab chahiye:** `vault login` karne ke liye, ya emergency recovery mein

### `transit_autounseal_token.txt`
```
hvs.ZZZZZZ
```
**Kab chahiye:** Reference ke liye (Ansible khud inject karta hai, manually nahi chahiye)

---

## 🚀 Complete Usage Guide

### Fresh Deploy (Pehli Baar)
```bash
cd /Users/abhishek/ansible-role-vault

# Agar transit pehle se manually init tha:
ansible-playbook -i vault/inventory.ini reset_transit.yml

# Pura cluster deploy:
ansible-playbook -i vault/inventory.ini test.yml
```

### Manual Unseal (Kisi node ko seal kar diya)
```bash
# Sabhi nodes unseal karo
ansible-playbook -i vault/inventory.ini unseal.yml

# Sirf ek node
ansible-playbook -i vault/inventory.ini unseal.yml --limit vault-01
```

### Cluster Status Check
```bash
ssh -i ~/Downloads/vault-2.pem ubuntu@13.233.174.200
export VAULT_ADDR='http://127.0.0.1:8200'
vault login $(grep 'Root Token' ~/ansible-role-vault/vault_cluster_keys.txt | awk '{print $3}')
vault status
vault operator raft list-peers
```

### Sirf Config Update Karna (Vault restart ke saath)
```bash
ansible-playbook -i vault/inventory.ini test.yml --tags configure
```
*(requires configure tag on configure.yml task)*

### Naya Node Add Karna
1. `inventory.ini` mein `[vault_cluster]` mein naya entry daalein
2. `test.yml` wapis run karein
3. New node automatically Raft cluster join kar lega

---

## 🔄 Auto-Unseal Flow — Kaise Kaam Karta Hai

```
Vault node start hota hai (boot/restart)
  ↓
vault.hcl padh ke: seal "transit" { ... } dekha
  ↓
Transit server pe request bheji: POST /v1/transit/decrypt/vault-unseal-key
  ↓
Transit server ne token verify kiya → decrypt kiya
  ↓
Vault node unsealed! ✅ (koi manual action nahi)
```

**Agar Transit server DOWN hai:**
```
Vault node start → transit se connect nahi hua → SEALED rehega
Solution: Transit server phir se start karo, Vault automatically unseal ho jayega
```

---

## 🛡️ Security Notes

| Topic | Detail |
|---|---|
| TLS | Abhi disabled hai (`tls_disable = "true"`). Production mein TLS certificates lagani chahiye |
| Token expiry | Auto-unseal token `-period=8760h` (1 saal) set hai. Rotate karo: playbook wapis chalao |
| Key files | `transit_vault_keys.txt`, `vault_cluster_keys.txt` ko kisi secrets manager mein rakhein |
| Network | Port 8200, 8201 sirf necessary servers ke beech open rakhein |
| Raft data | `/var/lib/vault` ko regular backup karo |

---

## 🔧 Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| `context deadline exceeded` | Transit server IP galat ya unreachable | `inventory.ini` mein IP check karo |
| `Root Token missing` | transit_vault_keys.txt nahi hai | `reset_transit.yml` chalao phir `test.yml` |
| Node sealed after restart | Transit server down | Transit server restart karo |
| `sudo: password required` | `delegate_to: localhost` + become conflict | Role mein `become: false` already fix hai |
| Raft peers nahi dikha | Nodes abhi join ho rahe hain | 30 seconds wait karo phir check karo |
| `already exists` error | Idempotent: key/engine pehle se hai | Error nahi hai, safely ignore hota hai |
