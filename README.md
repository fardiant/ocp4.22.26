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

# create new CatalogSource
```
cat << 'EOF' > cs.yaml
apiVersion: operators.coreos.com/v1alpha1
kind: CatalogSource
metadata:
  name: cs-redhat-operator-index-v4-22-177789
  namespace: openshift-marketplace
spec:
  displayName: Red Hat Operator Index (v4.22)
  image: registry.redhat.io/redhat/redhat-operator-index:v4.22
  publisher: Red Hat
  sourceType: grpc
  grpcPodConfig:
    securityContextConfig: restricted
    extractContent:
      cacheDir: /tmp/cache
      catalogDir: /configs
    memoryTarget: 512Mi
  updateStrategy:
    registryPoll:
      interval: 240m
EOF

oc apply -f cs.yaml

```
