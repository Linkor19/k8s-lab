# k8s-lab

Учебный GitOps-репозиторий для локального кластера kind + Flux.

```
clusters/lab/      ← инструкции для Flux: какую папку применять и как (interval, prune, wait, dependsOn)
manifests/lab/     ← сами программы: Deployment, Service, Namespace
```

Всё, что попало в `main`, Flux применяет к кластеру примерно за минуту.
Руками `kubectl apply` не делаем.

Проверить, что Flux довёз:

```
flux get sources git
flux get kustomizations
flux reconcile kustomization whoami --with-source   # не ждать минуту
```
