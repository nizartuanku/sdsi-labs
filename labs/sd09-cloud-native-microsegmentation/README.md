# SD09 · Cloud-Native Segmentation: Microservices, Containers, Serverless

Cisco 300-745 SDSI · Objective 2.2 · Design lab

Video series: [SDSI 300-745 playlist](https://www.youtube.com/playlist?list=PLKe-C9sJdAAA)

> This is a design exercise. Use paper, a whiteboard or a diagram tool. If you test anything, use a lab or virtual environment, never production.

## Scenario

A three-tier application runs in one Kubernetes namespace with web, API and database pods, and a serverless function that writes to storage. Pod addresses change all the time. One web container has been compromised and is trying to reach the database directly. Design the segmentation that stops it.

![Lab topology](topology.svg)

## Full lab

The goal, prerequisites, task list, step-by-step solution, verification checklist and troubleshooting table for this lab are in lesson 2.2 of the [SDSI 300-745 Design Study Pack](https://whop.com/nizar-tuanku/cisco-sdsi-study-pack/?utm_source=github&utm_medium=lab&utm_campaign=sdsi-pack-sd09).

---
*Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
