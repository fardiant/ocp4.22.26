# ocp4.22.26

# Install gitops manually

# Configure OpenShift Hub Cluster
```
oc -n openshift-lvm-storage wait lvmcluster lvmcluster --for=jsonpath='{.status.state}'=Ready --timeout=900s
oc patch storageclass lvms-vg1 -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
curl https://raw.githubusercontent.com/fardiant/ocp4.22.26/refs/heads/main/42226-argocd-patch.json -o /tmp/42226-argocd-patch.json
oc patch argocd openshift-gitops -n openshift-gitops --type=merge --patch-file /tmp/42226-argocd-patch.json
oc wait --for=condition=Ready pod -lapp.kubernetes.io/name=openshift-gitops-repo-server -n openshift-gitops
oc -n openshift-gitops adm policy add-cluster-role-to-user cluster-admin -z openshift-gitops-argocd-application-controller
```


