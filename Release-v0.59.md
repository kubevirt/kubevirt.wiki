## Milestone

https://github.com/kubevirt/kubevirt/milestone/30

## Kubernetes

This release will be targeted at Kubernetes 1.26: https://github.com/kubernetes/sig-release/blob/master/releases/release-1.26/README.md

## Timeline

| When          | Kubernetes          | KubeVirt CI                    | KubeVirt                         | Milestone      |
|---------------|---------------------|--------------------------------|----------------------------------|----------------|
| **September** |                     |                                |                                  |                |
| 2022-09-20    | Tag 1.26.0-alpha.1  |                                |                                  |                |
| **October**   |                     |                                |                                  |                |
| 2022-10-25    | Tag 1.26.0-alpha.2  | Start the 1.26 provider        |                                  |                |
| **November**  |                     | main: Add on-demand pre-submit |                                  |                |
| 2022-11-01    |                     |                                | Tag v0.59.0-beta.0 on main       |                |
| **December**  |                     |                                |                                  |                |
| 2022-12-06    | Tag v1.26.0         | main: Mandatory pre-submit     |                                  |                |
| **January**   |                     |                                |                                  |                |
| 2023-01-10    |                     |                                | Branch release-0.59 of main      | Feature Freeze |
| 2023-01-10    |                     |                                | Tag v0.59.0-rc.0 on release-0.59 | RC 0           |
| 2023-01-17    |                     |                                | Tag v0.59.0 on release-0.59      | GA             |

References
* Kubernetes release: https://www.kubernetes.dev/resources/release/