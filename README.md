# Ogelle Jason Onyi Otega

I'm Jason, an Honours Computer Science student at **Lakehead University**. I expect to graduate in **May 2027** and I'm looking for junior DevOps and cloud engineering roles in **Toronto, Canada**.

[**Portfolio**](https://jasonogelle.github.io/) · [LinkedIn](https://www.linkedin.com/in/jasonogelle2005/) · [jogelle@lakeheadu.ca](mailto:jogelle@lakeheadu.ca)

## Why I rolled back a release that returned HTTP 200

[OpsPulse](https://github.com/JasonOgelle/opspulse) is my Python API for simulated incidents. I deployed two replicas to a local Kubernetes cluster. In a test release, I deliberately swapped the open and resolved counts in the summary. Both pods were ready. Every endpoint returned `200 OK`. Yet the incident list showed **one** open incident and the summary reported **two**.

I built [ReleaseGuard](https://github.com/JasonOgelle/releaseguard) to count incidents from the list and roll back the release if the summary disagrees. In this local drill, ReleaseGuard restored the previous version and verified both pods and the Kubernetes Service **12 seconds** after rollback began.

[See the four rollout stages](https://github.com/JasonOgelle/releaseguard/blob/main/evidence/kind-2026-12-30.md) · [Read the Python checks](https://github.com/JasonOgelle/releaseguard/blob/main/scripts/gate.py) · [View the CI run](https://github.com/JasonOgelle/releaseguard/actions/runs/52837657883)

## Cloud infrastructure and monitoring

| Project | What I tested |
| --- | --- |
| [DrillVault](https://github.com/JasonOgelle/drillvault) | I used Terraform to deploy a serverless index for PulseWatch reports. In a [live AWS test](https://github.com/JasonOgelle/drillvault/blob/main/evidence/aws-live-20261230T162715Z.md), Lambda indexed each valid S3 report version in DynamoDB and ignored a duplicate notification. |
| [PulseWatch](https://github.com/JasonOgelle/pulsewatch) | In [two Docker Compose drills](https://github.com/JasonOgelle/pulsewatch/blob/main/evidence/drills.md), Prometheus kept collecting probe results while the API was down. The alert fired and then cleared after restart. |
| [TerraStack](https://github.com/JasonOgelle/terrastack) | Changing the NGINX host port from `8780` to `8781` replaced the container and kept the Docker network. Terraform reported [zero changes on the next plan](https://github.com/JasonOgelle/terrastack#local-verification). |

<details>
<summary>PulseWatch in Grafana · Why does a healthy API show 88.3%?</summary>

![Grafana showing OpsPulse back up, a cleared alert and 88.3% successful probes over five minutes](https://raw.githubusercontent.com/JasonOgelle/pulsewatch/main/evidence/grafana/03-recovered.webp)

The latest probe succeeded. The five-minute window still included failed probes from the outage. The red line shows when the alert was firing.

</details>

## Open source

- **Prometheus Python client.** I submitted a [fix for repeated HTTP headers](https://github.com/prometheus/client_python/pull/1337) and a [documentation change on filtering multiprocess metrics](https://github.com/prometheus/client_python/pull/1335). I also shared reproductions for [empty scrapes](https://github.com/prometheus/client_python/issues/1105#issuecomment-8249366708) and [missing metric files](https://github.com/prometheus/client_python/issues/1058#issuecomment-8260495113).
- **Docker SDK for Python.** I [proposed support for mixed-case registry hostnames](https://github.com/docker/docker-py/pull/3493) with five regression cases, including a check that repository paths stay lowercase.
- **Helm kind-action.** I [reported a Linux cleanup failure](https://github.com/helm/kind-action/issues/177) and [submitted a fix](https://github.com/helm/kind-action/pull/178) to skip registry removal when the registry is disabled. The regression test runs install-only cleanup without Docker.

## Skills, training and campus leadership

I use Python, Bash and Linux to automate tasks, GitHub Actions and Jenkins for CI/CD, and Terraform to provision infrastructure. My projects use Docker, Kubernetes, AWS, Prometheus and Grafana.

As a founding member of **Lakehead University’s AWS Cloud Club**, I co-led cloud workshops, peer learning sessions and hands-on AWS practice events.

- **Caltech CTME** · Post Graduate Program in DevOps with Simplilearn, October 2025. For my capstone, I provisioned Amazon EKS with Terraform and built a Jenkins pipeline to test and deploy a containerized game.
- **IBM course** · Introduction to Containers, Kubernetes, and OpenShift. Certificate issued by Simplilearn, October 2025.
- **Simplilearn coursework** · DevOps on AWS, Microsoft Azure Fundamentals, configuration management with Ansible and Terraform, and CI/CD with Jenkins.
