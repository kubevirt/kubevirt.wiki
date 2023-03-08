## Milestone

https://github.com/kubevirt/kubevirt/milestone/31

## Target
### CentOS 9

We stick to CentOS 9

### Kubernetes 1.27

This release will be targeted at [Kubernetes 1.27](https://github.com/kubernetes/sig-release/tree/master/releases/release-1.27)

## Timeline - DRAFT

| When          | Milestone      | KubeVirt                         | KubeVirt CI                    | Kubernetes         |
|---------------|----------------|----------------------------------|--------------------------------|--------------------|
| **September** |                |                                  |                                |                    |
| 2022-09-20    |                |                                  |                                | Tag 1.26.0-alpha.1 |
| **October**   |                |                                  |                                |                    |
| 2022-10-25    |                |                                  | Start the 1.26 provider        | Tag 1.26.0-alpha.2 |
| **November**  |                |                                  | main: Add on-demand pre-submit |                    |
| 2022-11-01    | Beta           | Tag v0.59.0-beta.0 on main       |                                |                    |
| **December**  |                |                                  |                                |                    |
| 2022-12-06    |                |                                  | main: Mandatory pre-submit     | Tag v1.26.0        |
| **January**   |                |                                  |                                |                    |
| 2023-01-31    | Feature Freeze | Branch release-0.59 of main      |                                |                    |
| 2023-02-07    | RC 0           | Tag v0.59.0-rc.0 on release-0.59 |                                |                    |
| 2023-02-14    | RC 1           | Tag v0.59.0-rc.1 on release-0.59 |                                |                    |
| 2023-02-21    | GA             | Tag v0.59.0 on release-0.59      |                                |                    |

References
* Kubernetes release: https://www.kubernetes.dev/resources/release/