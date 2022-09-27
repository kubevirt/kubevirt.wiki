## Timeline **_DRAFT_**

> Important: Order of execution is from left to right (Kubernetes, then KubeVirt CI [kubevirtci, prow, …], then KubeVirt)

| When       | Kubernetes v1.26    | KubeVirt CI v0.59                                         | KubeVirt v0.59                       |
|------------|---------------------|-----------------------------------------------------------|--------------------------------------|
| September  |                     |                                                           |                                      |
| 2022-09-20 | Tag 1.26.0-alpha.1  |                                                           |                                      |
| October    |                     |                                                           |                                      |
| 2022-10-11 | Tag 1.26.0-alpha.2  | Bootstrap 1.26 provider                                   |                                      |
| November   |                     |                                                           |                                      |
| 2022-11-01 | Tag 1.26.0-alpha.3  | On-demand pre-submit 1.26.0 to main                       |                                      |
| 2022-11-10 | Tag 1.26.0-beta.0   |                                                           |                                      |
| 2022-11-15 | Branch release-1.26 | On main: Mandatory pre-submit 1.26 and drop 1.23 lanes    | Branch release-0.59 of main          |
| 2022-11-15 | Tag 1.26.0-rc.0     | On main and release-0.59: Update provider to v1.26.0-rc.0 | Tag v0.59.0-rc.0 on release-0.59     |
| 2022-11-29 | Tag 1.26.0-rc.1     | On main and release-0.59: Update provider to v1.26.0-rc.1 | Tag v0.59.0-rc.1 on release-0.59     |
| December   |                     |                                                           |                                      |
| 2022-12-06 | Tag v1.26.0         | On main and release-0.59: Update provider to v1.26.0      | **Tag v0.59.0-rc.2 on release-0.59** |
| 2022-12-13 |                     |                                                           | Tag v0.59.0 on release-0.59          |
| 2022-12-13 |                     | Remove 1.23 provider                                      |                                      |

References
* Kubernetes release: https://www.kubernetes.dev/resources/release/