# kube-state-metrics

Builds the `kube-state-metrics` image shipped with ACM. The code is imported using a
submodule which the Containerfile uses as the build source.

This repository no longer carries a fork of the upstream source. It tracks
[openshift/kube-state-metrics](https://github.com/openshift/kube-state-metrics) via the
`openshift-kube-state-metrics` submodule, pinned to the `release-5.1` branch.

To update to a new version, bump the submodule reference:

```sh
git submodule update --remote openshift-kube-state-metrics
git add openshift-kube-state-metrics
git commit -s -m "Update submodule to <version>"
```

To build against a different OpenShift release line, change `branch` in
`.gitmodules` and re-run the above.

## Notes for the build pipeline

The upstream repository commits its `vendor/` directory, so the build is
offline. The Konflux `prefetch-input` parameter must point at the submodule
rather than the repository root:

```yaml
- name: prefetch-input
  value: '{"type": "gomod", "path": "openshift-kube-state-metrics/."}'
```
