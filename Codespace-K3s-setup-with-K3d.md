```
#!/usr/bin/env bash

export K3D_FIX_MOUNTS=1
cluster_name=
rg_name=

k3d cluster create -i ghcr.io/jlian/k3d-nfs:v1.25.3-k3s1
az connectedk8s connect --name $cluster_name --resource-group $rg_name
az connectedk8s enable-features -n $cluster_name -g $rg_name --custom-locations-oid 51dfe1e8-70c6-4de5-a08e-e18aff23d815 --features cluster-connect custom-locations
```