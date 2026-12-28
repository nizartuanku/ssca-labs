# SA05 · Private Cloud: Hypervisors and Kubernetes Security

Cisco 300-740 SSCA · Objective 1.5 · Design scenario

Video series: [SSCA 300-740 playlist](https://www.youtube.com/playlist?list=PLZz9vdiS6fgY)

> This is a paper exercise. If you test anything, use a lab or virtual environment, never production.

## Scenario

A bank runs a private cloud with VMware ESXi hosts. Half of the payment application is on virtual machines and the other half was moved to Kubernetes on the same hosts. One perimeter firewall protects the whole environment, and the vCenter server sits in the same network as the workloads. Decide where to enforce segmentation for each kind of workload and what to do with the management plane.

![Topology](topology.svg)

---
*Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
