# couchdb

CouchDB for syncing an Obsidian vault between laptop and phone with the Obsidian plugin Self-hosted LiveSync.

| File | What it is |
|---|---|
| `deployment.yaml` | One CouchDB pod, port 5984 |
| `configmap.yaml` | The CouchDB settings the plugin needs (`livesync.ini`) |
| `service.yaml` | `couchdb-service` on port 5984, inside the cluster only |
| `pv.yaml` | 5 Gi on NFS, `/mnt/ext1/couchdb` on `192.168.0.11` |
| `credentials.yaml` | SealedSecret `couchdb-credentials` with the keys `user` and `password`. Not in the folder until you make it (below). |

It is reached from outside through the Cloudflare tunnel, not through Traefik.

## Before the first sync

1. Create the folder on the NFS server: `/mnt/ext1/couchdb`.
2. Make the sealed secret in the sealing page, `https://sealedsecrets.mw.local`. Choose a long random password; it is the only thing between the internet and the database. Paste this, with your own user and password:

   ```yaml
   apiVersion: v1
   kind: Secret
   metadata:
     name: couchdb-credentials
     namespace: couchdb
   type: Opaque
   stringData:
     user: obsidian
     password: <a long random password>
   ```

   Click **Encode** if the page asks for base64 values, then **Seal**, and save the result as `credentials.yaml` in this folder. The name and the namespace must be exactly as above: a sealed secret only opens under the name and namespace it was sealed for.
3. Commit and push this folder, and the `couchdb` namespace and ApplicationSet entry in `HomeLab.ArgoCD.Applications`.
4. In the Cloudflare dashboard, under the `homelab` tunnel, add a public hostname, for example `obsidian.mwstack.org`, with the service `http://couchdb-service.couchdb.svc.cluster.local:5984`.

## Check that it answers

```shell
curl -u obsidian https://obsidian.mwstack.org/
```

It asks for the password and answers with `{"couchdb":"Welcome", ...}`. Without a login it answers 401.

## In Obsidian

Install Self-hosted LiveSync in the vault, enter the address, the user, the password and a database name (for example `obsidian-private`), turn on end-to-end encryption, and run the plugin's check of the server. It creates the database itself.

## Storage

CouchDB writes to its files all the time, and NFS is not the safest place for that. The vault on the laptop is the full copy, so a broken database means emptying `/mnt/ext1/couchdb` and syncing again, not lost notes.
