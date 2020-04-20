**[◀️ Viewing PadoGrid Summaries](Viewing-PadoGrid-Summaries) :link: [Kubernetes ▶️](Kubernetes)**

---

PadoGrid brings the *pod* concept to your local environment by including support for automatically building and distributing data grid clusters running on local Vagrant VMs. Imagine a single command that builds and launches a pod with a data grid cluster spanning several VMs. With this support, you can turn your laptop into a private cloud consisting of numerous pods hosting numerous data grid clusters. Pods are ideal for developing and debugging applications, testing and evaluating products, tuning product performance, testing WAN replication, reproducing product issues, and even hosting applications for internal users.

Note that we define the term *addon pod* as a collection of VMs, whereas Kubernete's pod is a group of one or more containers. We typically run one data grid member per VM and therefore an addon pod represents a cluster of data grid members. Similarly, on Kubernetes, we typically run one data grid member (or container) per Kubernetes pod and therefore a group of pods represents a cluster of data grid members.

[Go To Understanding Vagrant Pods](Understanding-Vagrant-Pods)

---

**[◀️ Viewing PadoGrid Summaries](Viewing-PadoGrid-Summaries) :link: [Kubernetes ▶️](Kubernetes)**