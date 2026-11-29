# Roll back a production image

Argo CD tracks `main` and syncs `helm/agribridge/values-production.yaml`.
`selfHeal` puts the cluster back if you only change it with `kubectl` or
`helm rollback`. The rollback that survives `selfHeal` is a commit.

Set both `tag` lines in `helm/agribridge/values-production.yaml` back to a
previous published image SHA on `dev`. Open a pull request from `dev` to
`main`, wait for the required checks, then merge. Fast-forward `dev` to
`main` afterwards.

Do not use `[skip ci]`: branch protection requires the build check.
Tag-only changes run validation without publishing a new pair of images.
Argo CD syncs the older tag after merge.

Refresh before the 60 second reconcile:

```sh
kubectl -n argocd annotate application agribridge argocd.argoproj.io/refresh=hard --overwrite
```

Confirm the running build:

```sh
curl -fsS https://production.agribridge.deuces.dev/version
```

`gitSha` and `imageTag` match the image that is running.

After a deploy, the same host is the smoke check:

```sh
./tests/smoke/health.sh https://production.agribridge.deuces.dev
```
