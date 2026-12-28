# SA06 · eBPF Runtime Security: Cilium and Tetragon

Cisco 300-740 SSCA · Objective 1.6 · Design scenario

Video series: [SSCA 300-740 playlist](https://www.youtube.com/playlist?list=PLZz9vdiS6fgY)

> This is a paper exercise. If you test anything, use a lab or virtual environment, never production.

## Scenario

An image-processing container passed its vulnerability scan and has run for three weeks. At 02:14 it starts a shell, writes a file under /tmp and opens an outbound connection to an address the application has never used. The cluster has no runtime security today. Describe what a kernel-level tool would see at each step and where it could stop the sequence.

![Topology](topology.svg)

---
*Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
