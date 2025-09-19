<div align="center">
  <a href="https://infrable.io">
    <img src="https://raw.githubusercontent.com/infrable-io/infrable-io/refs/heads/master/site/static/images/logo/logo-desktop.png" width="256" />
  </a>
  <p align="center">Your Infrastructure As Code</p>
</div>

---

[![Maintained by Infrable](https://img.shields.io/badge/Maintained%20by-Infrable-000000)](https://infrable.io)

## Development

Initialize and update submodules:

```bash
git submodule init
git submodule update
```

### Git Submodules

The `git submodule update` command fetches the commit specified in `.git/modules` for each submodule of the parent Git repository. In order to update a submodule to the latest commit available from its remote reference, you will need to pull it directly:

```bash
cd <path/to/submodule>
git pull origin master
cd <path/to/parent>
git add . && git commit -m "Update submodules"
```

## Deploy

```bash
cd tf/
terraform init
terraform plan
terraform apply
```

**NOTE**: The Amazon CloudFront distribution can take up to 30 minutes to provision.

## Publish Content

```bash
./publish
```

Rename to infrable-io-site.

Exposing Cost Allocation Metrics with Kubecost Exporter
Kubernetes, The Easy Way
Proxying Millions of Requests with Squid
Self-hosting GitHub Actions Runners
GitHub Actions Caching without Limits
Security Scanning in GitHub Actions
Production-Ready Generative AI
Building a Generative AI-powered Slack Assistant
Syncing Secrets From Vault to GitHub Actions
Creating a Static Website in Ten Minutes
