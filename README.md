# k8s-lab

Навчальний GitOps-репозиторій для локального кластера kind + Flux.

```
clusters/lab/      <- інструкції для Flux: яку папку застосовувати і як (interval, prune, wait, dependsOn)
manifests/lab/     <- самі програми: Deployment, Service, Namespace
```

Усе, що потрапило в `main`, Flux застосовує до кластера приблизно за хвилину.
Вручну `kubectl apply` не робимо.

Перевірити, що Flux застосував зміни:

```
flux get sources git
flux get kustomizations
flux reconcile kustomization lab --with-source   # не чекати хвилину
```
