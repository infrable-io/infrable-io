+++
title = 'Kubernetes, The Easy Way'
date = 2025-03-21T00:00:00-06:00
description = 'Get up and running with Kubernetes on Amazon EKS. Fast.'
author = 'Nickolas Kraus'
featured = true
draft = false
+++

<p style="text-align: center;">
  <img src="../img/kubernetes-the-easy-way.png"/>
</p>

Over 8 years ago, Kelsey Hightower created a [tutorial](https://github.com/kelseyhightower/kubernetes-the-hard-way) for setting up Kubernetes the hard way. The target audience for this tutorial was someone who wanted to understand the fundamentals of Kubernetes and how the core components fit together. Fast forward a few years and there now exists a brevy of tools to fully automate the creation and management of Kubernetes clusters. This blog post provides an overview and accompanying code to get up and running with Kubernetes on Amazon EKS. Fast.

## AWS EKS Terraform Module

Infrable maintains a fully-featured Terraform module that provides an opinionated deployment of Amazon EKS. It comprises the following:
* Managed Kubernetes control plane via Amazon EKS
* Compute via managed node groups for running Kubernetes workloads
* Amazon VPC and subnets with public and private subnets (recommended)
* Authentication via AWS IAM
* Authorization via native Kubernetes Role Based Access Control (RBAC)
* AWS Application Load Balancer (ALB) for Kubernetes Ingress

## Under the Hood


