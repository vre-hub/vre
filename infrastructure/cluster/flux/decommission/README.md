# Decommission notice

JupyterHub (`jhub-vre.cern.ch`) and REANA (`reana-vre.cern.ch`) were decommissioned in December 2026.
The DNS aliases stay, so `decommission-notice.yaml` serves a notice page (HTTP 410) on both hosts.

Rucio, Sealed Secrets, EOS and CVMFS remain on the cluster.

## Manual clean-up after Flux prunes the old namespaces

Flux does not delete these resources. Check the live cluster before you delete.

- `kubectl delete pv reana-shared-persistent-volume-storage` (not defined in git).
- `manila-preprovisioned-pv-*-share` PVs have reclaim policy `Retain`: the Manila shares stay. Delete the shares in OpenStack after the data retention period.
- Databases: REANA on `dbod-vre.cern.ch` and the JupyterHub database. Dump them, then delete them in DBOD.
- ESCAPE IAM: delete the JupyterHub and REANA OAuth clients.
- Namespaces in `Terminating`: remove the finalizer on the blocking object.
- When you no longer need the notice: remove this directory and the DNS aliases `jhub-vre` and `reana-vre`.
