# Component owners: alerting-infra

This page lists the components of the PyTorch CI infrastructure that have code in pytorch/alerting-infra, what each one does and who owns it. Owners review changes to their paths: [CODEOWNERS](CODEOWNERS) requests their review automatically.

The full map of components across all the CI repos is on the PyTorch wiki: [CI infra components and owners](https://github.com/pytorch/pytorch/wiki/CI-infra-components-and-owners).

| Component | What it does | Where in this repo | Owners |
|---|---|---|---|
| Observability and alerting | Dashboards, alert rules, alert routing and health checks for the CI fleet. | alert pipeline | Jean Schmidt (@jeanschmidt), Jathu Satkunarajah (@jathu) *, Andrey Talman (@atalman) |

\* No write access to this repo yet, so CODEOWNERS leaves them out and GitHub does not request their review.

To change an owner, update CODEOWNERS and this page in the same PR.
