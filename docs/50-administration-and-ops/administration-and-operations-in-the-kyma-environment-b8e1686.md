<!-- loiob8e16869e64a4abe93cc194aa6fdacf5 -->

# Administration and Operations in the Kyma Environment

This is the managed offering of Kyma runtime on SAP platform \(based on the open-source project "Kyma"\). The administrators of the Kyma environment take care of setting it up and make sure it is ready for developers to work with. Create your Kyma runtime instance to build applications and extensions to SAP and third-party solutions, manage roles, have your Kubernetes objects backed up, and view metrics and logs.

> ### Caution:  
> If you apply cluster-wide security tools or policies to your cluster, configure them to exclude Kyma-managed namespaces and components. Policies that go beyond the platform defaults can block module installation and reconciliation. Kyma runtime modules are not modified to comply with custom security policies.
> 
> Do not make changes in any Kyma-managed namespaces, the `kube-system` namespace, or to any resources marked with *Do Not Edit*. Changes to those resources could lead to exclusion or disruptions from the agreed SLA. If you decide to make changes despite this, consult support in advance, and proceed with caution. To identify a Kyma-managed namespace, check if it has the `operator.kyma-project.io/managed-by: kyma` label.

