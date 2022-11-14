## Timeline **_DRAFT_**

> Important: Order of execution is from left to right (Kubernetes, then KubeVirt CI [kubevirtci, prow, …], then KubeVirt)

| When       | Kubernetes v1.26    | KubeVirt CI v0.59                                         | KubeVirt v0.59                       |
|------------|---------------------|-----------------------------------------------------------|--------------------------------------|
| September  |                     |                                                           |                                      |
| 2022-09-20 | Tag 1.26.0-alpha.1  |                                                           |                                      |
| October    |                     |                                                           |                                      |
| 2022-10-25 | Tag 1.26.0-alpha.2  | Start bootstrapping the 1.26 provider                     |                                      |
| November   |                     |                                                           |                                      |
| 2022-11-01 | Tag 1.26.0-alpha.3  | On-demand pre-submit 1.26.0 to main                       |                                      |
| 2022-11-10 | Tag 1.26.0-beta.0   |                                                           |                                      |
| 2022-11-15 | Branch release-1.26 | On main: Mandatory pre-submit 1.26 and drop 1.23 lanes    |                                      |
| 2022-11-15 | Tag 1.26.0-rc.0     | On main and release-0.59: Update provider to v1.26.0-rc.0 |                                      |
| 2022-11-29 | Tag 1.26.0-rc.1     | On main and release-0.59: Update provider to v1.26.0-rc.1 |                                      |
| December   |                     |                                                           |                                      |
| 2022-12-06 | Tag v1.26.0         | On main and release-0.59: Update provider to v1.26.0      | Branch release-0.59 of main          |
| 2022-12-18 |                     |                                                           | Tag v0.59.0-rc.0 on release-0.59     |
| January    |                     |                                                           |                                      |
| 2023-01-10 |                     |                                                           | Tag v0.59.0 on release-0.59          |

References
* Kubernetes release: https://www.kubernetes.dev/resources/release/