# [0.9.0](https://github.com/camilorivera/cert-manager-acm-sync/compare/v0.8.1...v0.9.0) (2026-12-02)


### Features

* **chart:** add nodeSelector, tolerations and affinity values ([806b53e](https://github.com/camilorivera/cert-manager-acm-sync/commit/806b53e77e03dcfdac303adf5de113339c2b0470))

## [0.8.1](https://github.com/camilorivera/cert-manager-acm-sync/compare/v0.8.0...v0.8.1) (2026-11-13)


### Bug Fixes

* **dns:** defer DNS sync while the certificate is stale or not Ready ([e9fb136](https://github.com/camilorivera/cert-manager-acm-sync/commit/e9fb1363f8756e6fa33286f6d2452e1806bff50c))
* **dns:** ignore unrelated certificate annotation for dns deferral ([ca47d34](https://github.com/camilorivera/cert-manager-acm-sync/commit/ca47d348bdd35ff514e0860879170789ab7c8186))

# [0.8.0](https://github.com/camilorivera/cert-manager-acm-sync/compare/v0.7.5...v0.8.0) (2026-11-12)


### Bug Fixes

* **deps:** bump golang.org/x/net to v0.62.0 ([a706112](https://github.com/camilorivera/cert-manager-acm-sync/commit/a706112acd4e7c5228bebcc935bb40991088641b))
* **dns:** harden cleanup, helm rendering and conflict handling ([c6f93b3](https://github.com/camilorivera/cert-manager-acm-sync/commit/c6f93b34ba54b804400d0a7a7d40ef6e55fcf4ab))
* **dns:** tighten ownership, cleanup and conflict handling ([9aa4eb2](https://github.com/camilorivera/cert-manager-acm-sync/commit/9aa4eb2b1a5a2dea2de3ca2bdf562d5755d50d05)), closes [#46](https://github.com/camilorivera/cert-manager-acm-sync/issues/46)


### Features

* **dns:** add dnsimple and route53 dns providers ([d258472](https://github.com/camilorivera/cert-manager-acm-sync/commit/d25847287e016fcf99edbd0d5e2033610ee8d375))
* **dns:** add optional dns record sync for route53 and dnsimple ([0015b2b](https://github.com/camilorivera/cert-manager-acm-sync/commit/0015b2bb14524a21bb70ed870dafe4d4039aedd6))
* **dns:** add ownership-tracked record syncer with TXT registry ([a3c2978](https://github.com/camilorivera/cert-manager-acm-sync/commit/a3c29784013e62125e835f698d42f8a00b0d4807))
* **dns:** sync certificate SANs to DNS records ([62995cf](https://github.com/camilorivera/cert-manager-acm-sync/commit/62995cf7297cdc86f0ce73e59cfd5d36230aff95))

## [0.7.5](https://github.com/camilorivera/cert-manager-acm-sync/compare/v0.7.4...v0.7.5) (2026-11-01)


### Bug Fixes

* **deps:** bump golang.org/x/net and x/text to fix HTTP/2 and DoS CVEs ([c55d564](https://github.com/camilorivera/cert-manager-acm-sync/commit/c55d564ee138d2695951ad8a95a88b56b0083a3d))
* **deps:** update aws-sdk-go-v2 monorepo ([91b263b](https://github.com/camilorivera/cert-manager-acm-sync/commit/91b263b7a97bc22ebe7ccb41bafb34d4c400b619))
* **deps:** update module github.com/aws/smithy-go to v1.28.7 ([a7ac8f8](https://github.com/camilorivera/cert-manager-acm-sync/commit/a7ac8f8fff70eb60ed6753eaa79417900d9f83f6))
* **deps:** update module github.com/go-logr/logr to v1.4.4 ([bda7e6a](https://github.com/camilorivera/cert-manager-acm-sync/commit/bda7e6ab1ff21bd4691db13ec7b3eac28dae4ccf))
* **deps:** update module github.com/prometheus/client_golang to v1.24.1 ([c1b9018](https://github.com/camilorivera/cert-manager-acm-sync/commit/c1b901893256c61f9af8cc490440a7041865edba))
* **deps:** update module github.com/stretchr/testify to v1.12.1 ([7a74071](https://github.com/camilorivera/cert-manager-acm-sync/commit/7a74071a6e43985314b91d2ec6ed8d276690e8a0))
* **deps:** update module sigs.k8s.io/controller-runtime to v0.25.2 ([41f0a98](https://github.com/camilorivera/cert-manager-acm-sync/commit/41f0a98f39b30769a454ba252832a6abf941354c))

## [0.7.4](https://github.com/camilorivera/cert-manager-acm-sync/compare/v0.7.3...v0.7.4) (2026-06-22)


### Bug Fixes

* **deps:** update module github.com/aws/smithy-go to v1.27.2 ([e365fe4](https://github.com/camilorivera/cert-manager-acm-sync/commit/e365fe4aba824ea3e748a353b47d2c257aed5613))

## [0.7.3](https://github.com/camilorivera/cert-manager-acm-sync/compare/v0.7.2...v0.7.3) (2026-06-22)


### Bug Fixes

* **deps:** update aws-sdk-go-v2 monorepo ([a36d4d1](https://github.com/camilorivera/cert-manager-acm-sync/commit/a36d4d1fe7b437921c9aebd6ade3962e37d2208b))
* **deps:** update module sigs.k8s.io/controller-runtime to v0.24.1 ([1535e75](https://github.com/camilorivera/cert-manager-acm-sync/commit/1535e753e69432e1f76846dfb499c23b20d5f771))

## [0.7.2](https://github.com/camilorivera/cert-manager-acm-sync/compare/v0.7.1...v0.7.2) (2026-05-12)


### Bug Fixes

* add events.k8s.io RBAC permission to ClusterRole and Role ([9d1eddd](https://github.com/camilorivera/cert-manager-acm-sync/commit/9d1eddda1bf734a5b9607891d3638ef0f404d8ac))

## [0.7.1](https://github.com/camilorivera/cert-manager-acm-sync/compare/v0.7.0...v0.7.1) (2026-05-12)


### Bug Fixes

* retry CloudFront sync on InvalidViewerCertificate after ACM import ([ac3a6b5](https://github.com/camilorivera/cert-manager-acm-sync/commit/ac3a6b594ff1438987f6e2ce791d2fe917d777e3))

# [0.7.0](https://github.com/camilorivera/cert-manager-acm-sync/compare/v0.6.3...v0.7.0) (2026-05-12)


### Features

* add optional CloudFront distribution alias sync after ACM import ([ec548c8](https://github.com/camilorivera/cert-manager-acm-sync/commit/ec548c8c177320cd6835f50ebfebbe3b20962478))

## [0.6.3](https://github.com/camilorivera/cert-manager-acm-sync/compare/v0.6.2...v0.6.3) (2026-05-12)


### Bug Fixes

* **deps:** update aws-sdk-go-v2 monorepo ([eb325d6](https://github.com/camilorivera/cert-manager-acm-sync/commit/eb325d6393caffaafa22a3697d85c1fbc8915c7f))
* **deps:** update kubernetes monorepo to v0.36.0 ([ffaa0bb](https://github.com/camilorivera/cert-manager-acm-sync/commit/ffaa0bbd0ec16ccc3f83574c3b29d7682e29e542))
* **deps:** update module github.com/prometheus/client_golang to v1.23.2 ([5758ea9](https://github.com/camilorivera/cert-manager-acm-sync/commit/5758ea94b74aaa4db34609c54ccdf7381ae49514))
* **deps:** update module github.com/stretchr/testify to v1.11.1 ([8a9063c](https://github.com/camilorivera/cert-manager-acm-sync/commit/8a9063c69d9a848318c2f7e85b2ae74895b7b54f))
* **deps:** update module go.uber.org/zap to v1.28.0 ([fcbcaed](https://github.com/camilorivera/cert-manager-acm-sync/commit/fcbcaed81c7ba9aa70fcbd9c51d6ab28f3a9ffb6))
* **deps:** update module sigs.k8s.io/controller-runtime to v0.24.0 ([c1e9308](https://github.com/camilorivera/cert-manager-acm-sync/commit/c1e9308ac7752eb4d799a23c11c6068d7fd83075))

## [0.6.2](https://github.com/camilorivera/cert-manager-acm-sync/compare/v0.6.1...v0.6.2) (2026-05-11)


### Bug Fixes

* correct trivy-action version tag to v0.36.0 ([e95eb90](https://github.com/camilorivera/cert-manager-acm-sync/commit/e95eb903ca93049f3b96d21a8685ffd4b35ec07c))
* remove invalid issues.exclude-rules from golangci-lint v2 config ([eed8841](https://github.com/camilorivera/cert-manager-acm-sync/commit/eed8841e370ecc11391d7c3f9a30a8971f1ad026))
* upgrade Go to 1.25 and oauth2 to v0.27.0 to resolve Trivy CVEs ([4530b1b](https://github.com/camilorivera/cert-manager-acm-sync/commit/4530b1b26e9cdf3c4ef83a46d81b1429dcd3e627))
* upgrade golangci-lint to v2.12.2 and fix Go 1.25 compatibility ([5d1f97a](https://github.com/camilorivera/cert-manager-acm-sync/commit/5d1f97a183e1ba256611802af3704a52c2a1f11b))
* upgrade golangci-lint-action to v7 for golangci-lint v2 support ([9d58c1d](https://github.com/camilorivera/cert-manager-acm-sync/commit/9d58c1d824eacc64bb0f672e03fde5bf7879e4c6))

## [0.6.1](https://github.com/camilorivera/cert-manager-acm-sync/compare/v0.6.0...v0.6.1) (2026-05-08)


### Bug Fixes

* add cert-manager.io/certificates RBAC to Helm chart ClusterRole/Role ([f70133c](https://github.com/camilorivera/cert-manager-acm-sync/commit/f70133cf62ee21746e7435cec1abcf4e57496189))

# [0.6.0](https://github.com/camilorivera/cert-manager-acm-sync/compare/v0.5.1...v0.6.0) (2026-05-08)


### Bug Fixes

* backfill acm.sync/arn onto Certificate on skip path for pre-existing certs ([cc25e21](https://github.com/camilorivera/cert-manager-acm-sync/commit/cc25e2157ebf485625df051767e5f28f027d3b50))
* gofmt alignment in regionCapturingPool literal ([505a5f1](https://github.com/camilorivera/cert-manager-acm-sync/commit/505a5f11d3fdedaaa70ccd0fea6e433d76395646))


### Features

* support acm.sync annotations directly on cert-manager Certificate resource ([1f78aa7](https://github.com/camilorivera/cert-manager-acm-sync/commit/1f78aa7c9b15b4ac7241bd9967fd9ac6cd67c529))
* support metadata.annotations in certificates Helm values ([d2f2fbe](https://github.com/camilorivera/cert-manager-acm-sync/commit/d2f2fbee4bbd5ab45025a6405e21f3208deae1f6))

## [0.5.1](https://github.com/camilorivera/cert-manager-acm-sync/compare/v0.5.0...v0.5.1) (2026-05-08)

# [0.5.0](https://github.com/camilorivera/cert-manager-acm-sync/compare/v0.4.1...v0.5.0) (2026-05-08)


### Features

* recover ACM ARN from cert-manager Certificate when Secret is recreated ([b9dd114](https://github.com/camilorivera/cert-manager-acm-sync/commit/b9dd114ced14149a67dc768cc0e5657325f1cf37))

## [0.4.1](https://github.com/camilorivera/cert-manager-acm-sync/compare/v0.4.0...v0.4.1) (2026-05-08)


### Bug Fixes

* remove conventionalcommits preset to fix missing module error ([198e356](https://github.com/camilorivera/cert-manager-acm-sync/commit/198e3563699d7c77fbd67f96613610a1b5020298))
* restrict cache to release namespace when rbac.clusterScoped=false ([bedd5c0](https://github.com/camilorivera/cert-manager-acm-sync/commit/bedd5c04bcfa3b3be5d3d645eca9d90b5718cddf))

# [0.4.0](https://github.com/camilorivera/cert-manager-acm-sync/compare/v0.3.1...v0.4.0) (2026-05-08)


### Features

* **helm:** add certificates list to values for cert-manager Certificate resources ([d31e2e7](https://github.com/camilorivera/cert-manager-acm-sync/commit/d31e2e75a7674af42a6b61d37ef44bcede847a7a))

## [0.3.1](https://github.com/camilorivera/cert-manager-acm-sync/compare/v0.3.0...v0.3.1) (2026-05-08)


### Bug Fixes

* push Helm chart to separate GHCR path to avoid overwriting container image ([2bce805](https://github.com/camilorivera/cert-manager-acm-sync/commit/2bce80566757139a71233c61e582f91c00394522))

# [0.3.0](https://github.com/camilorivera/cert-manager-acm-sync/compare/v0.2.0...v0.3.0) (2026-05-08)


### Features

* move container image from Docker Hub to GHCR ([19195e3](https://github.com/camilorivera/cert-manager-acm-sync/commit/19195e3dcf388fb3be98f6e05fae002a201ab711))

# [0.2.0](https://github.com/camilorivera/cert-manager-acm-sync/compare/v0.1.1...v0.2.0) (2026-05-08)


### Features

* publish Helm chart to GHCR as OCI artifact instead of gh-pages ([b6bd121](https://github.com/camilorivera/cert-manager-acm-sync/commit/b6bd1219e8d2cb1ef51b7caac336c82ec443ae10))


### Performance Improvements

* cross-compile arm64 natively instead of running under QEMU ([35a9009](https://github.com/camilorivera/cert-manager-acm-sync/commit/35a9009708fd49319e6f8166241ca24899c9a33f))

## [0.1.1](https://github.com/camilorivera/cert-manager-acm-sync/compare/v0.1.0...v0.1.1) (2026-05-08)


### Performance Improvements

* remove -a flag from Dockerfile build to allow incremental Go cache hits ([9d14828](https://github.com/camilorivera/cert-manager-acm-sync/commit/9d14828230889daca10ceaaab742af12b678f35f))
