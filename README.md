# External Secrets Operator Kubernetes system stack for Wodby

External Secrets Operator copies secrets from external secret managers into the Kubernetes Secrets of Wodby app
environments.

This repository defines the Wodby stack manifests and default service
composition for External Secrets Operator.

<!-- wodby:generated:start -->

## Stack contract

- [External Secrets Operator stack on Wodby](https://wodby.com/stacks/external-secrets)
- [Wodby Kubernetes platform](https://wodby.com)
- [Wodby stack documentation](https://wodby.com/docs/2.0/stacks/)
- [Stack manifest reference](https://wodby.com/docs/2.0/stacks/template/)

## System service definitions

- [External Secrets Operator system service](https://github.com/wodby/service-external-secrets)

## What's included

| Component / service | Default configuration |
| --- | --- |
| External Secrets Operator<br>`external-secrets` | required; enabled by default |

System services are enabled or disabled according to the cluster provider and
infrastructure configuration.

## Validate the stack manifest

```bash
wodby stack validate-manifest stack.yml --org <org-id>
```

<!-- wodby:generated:end -->

Wodby installs this stack on a cluster the first time an app environment there reads its secrets from an external
secret store.
