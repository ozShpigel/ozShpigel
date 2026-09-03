<div align="center">

# Oz Shpigel

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&pause=1000&color=6C63FF&center=true&vCenter=true&width=520&lines=Platform+Engineer;Developers+are+my+customers;.NET+%E2%80%A2+Kubernetes+%E2%80%A2+CI%2FCD;Building+Reliable+Distributed+Systems" alt="Typing SVG" /></a>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ozshpigel)
[![NextRole](https://img.shields.io/badge/NextRole-Live_Demo-6C63FF?style=flat-square)](https://nextrole.cloud)

[About](#about) &bull; [Tech Stack](#tech-stack) &bull; [Projects](#projects)

</div>

---

## About

Platform Engineer with over a decade of experience building internal platforms,
automation, and infrastructure for engineering teams in fintech, retail commerce,
security, and defense.

I take processes that are manual, fragile, and undocumented, and turn them into
tools other developers can use without asking me how. Most of my work sits where
backend development meets infrastructure: service templates, CI/CD, feature
flags, dependency automation, and the operational standards around them.

Lately I have been building on top of LLMs — evaluation pipelines, structured
output with enforced provenance, and multi-model architectures that trade cost
against quality.

> [!TIP]
> Open to connecting — reach out on [LinkedIn](https://www.linkedin.com/in/ozshpigel).

---

## Tech Stack

<div align="center">

![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![LaunchDarkly](https://img.shields.io/badge/LaunchDarkly-405BFF?style=flat-square&logo=launchdarkly&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-191919?style=flat-square&logo=anthropic&logoColor=white)

</div>

---

## Projects

### [NextRole](https://github.com/ozShpigel/nextrole) &nbsp;·&nbsp; [Live demo](https://nextrole.cloud)

An end-to-end job-search platform. It crawls listings, scores CV-to-role fit at
ingest time through a two-stage AI pipeline — a fast model triages, a stronger
model evaluates — then generates a tailored resume pack per application and
tracks status through a Gmail-integrated worker.

The interesting part is the tailoring pipeline. The model returns structured
JSON alongside a provenance array pairing every rephrased line with the profile
text it came from, and the API validates that mapping before persisting. Skills,
employers, and dates are checked against the source profile, so fabrication is
caught by code rather than trusted away in a prompt.

![.NET 10](https://img.shields.io/badge/.NET_10-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-191919?style=flat-square&logo=anthropic&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

### [MicroserviceDemo](https://github.com/ozShpigel/MicroserviceDemo)

Two ASP.NET microservices communicating over RabbitMQ, containerized with Docker.
A small reference for the messaging patterns I use in larger systems.

![.NET 6](https://img.shields.io/badge/.NET_6-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

### [CandyBaby](https://github.com/lollitot8385/candy-babies)

An AI video pipeline that generates short-form character videos with the Gemini
API, stores them on Google Drive, and publishes to YouTube and TikTok. Built
with my brother under a shared account, to see how far an unattended content
pipeline could run end to end.

![.NET 8](https://img.shields.io/badge/.NET_8-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)