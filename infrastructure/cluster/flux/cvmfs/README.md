# CVMFS 
## CVMFS on the VRE

CERN OpenStack k8s cluster v1.29.2 is deployed with a `cvmfs StorageClass` provisioned by `cvmfs.csi.cern.ch` and the CVMFS CSI (Container Storage Interface) plugin [link to github repository](https://github.com/cvmfs-contrib/cvmfs-csi). Version `cvmfs-csi-v2.3.2` of the CVMFS charts is installed.

To provision a cvmfs volume within a pod, create a `pvc` that uses the `cvmfs` `StorageClass` and mount it with `mountPropagation: HostToContainer`.

The JupyterHub and REANA services (and the `cvmfs-vre-pvc` PVC and `cvmfs-client` pod of the `jhub` namespace) were decommissioned in December 2026. See [`../decommission`](../decommission/README.md).