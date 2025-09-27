
## About this repo

This repository contains my medium blogs link to a complete, two-part walkthrough for installing and configuring **CAPEv2 Sandbox** on **Ubuntu 22.04**. 

---

## Installation guide (two parts)

**Part 1 — Base installation & preparation**  
[CAPE v2 Sandbox Installation Guide Part 1](https://muzammil-hassan.medium.com/step-by-step-guide-of-installing-and-configuring-capev2-sandbox-on-ubuntu-22-04-part-1-f08c17760c26)

**Part 2 — Configuration, services & post-install steps**  
[CAPE v2 Sandbox Installation Guide Part 2](https://muzammil-hassan.medium.com/step-by-step-guide-of-installing-and-configuring-capev2-sandbox-on-ubuntu-22-04-part-2-678dabcf3ba2)

> Tip: Read **Part 1** in full before starting; **Part 2** continues the configuration and covers running services, sample analyses, and useful post-installation tweaks.

---

## Quick start — how to use these guides

1. Create a clean Ubuntu 22.04 VM (recommended snapshot/clone to revert easily).
    
2. Follow **Part 1** to install system packages and the CAPE prerequisites.
    
3. Continue with **Part 2** to configure CAPE, start services, and verify operation.
    
4. Run test/safe samples in fully isolated VMs and inspect results only on the analysis host or an isolated collector.
    

---

## Prerequisites & recommendations

- **OS:** Ubuntu 22.04 (as used by the guides)
    
- **Isolation:** Use dedicated virtual machines, snapshots, and an isolated lab network.
    
- **Backups/snapshots:** Create VM snapshots before major steps.
    
- **Privileges:** You will need sudo/root access to install packages and services.
    
- **Resources:** CAPE and its VMs may require significant disk, CPU and RAM depending on workloads — plan accordingly.