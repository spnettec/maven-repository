# Public Maven file repository

This repository serves Maven files anonymously over HTTPS. It is a static Git repository, not GitHub Packages.

- Releases: `https://raw.githubusercontent.com/spnettec/maven-repository/master/releases/`
- Snapshots: `https://raw.githubusercontent.com/spnettec/maven-repository/master/snapshots/`

Raw URLs are read-only download endpoints, not Maven deploy upload endpoints.
Stage approved Maven artifacts locally, review their files and checksums, then publish with an ordinary Git commit and push to `master`.
Preserve unrelated files and history. Never publish Git LFS pointers as Maven artifacts.
Same-version replacement is a reviewable Git change; consumers must refresh explicitly reviewed checksum locks and avoid stale local caches.
Versions remain a maintainer decision. Repeated binary replacement grows Git history.

## CI fork dependencies

The `com.github.heyoulin` artifacts listed in `fork-artifacts.sha256` are the minimum external fork dependencies required by the Nacos and Seata CI reactors:

- SOFA Bolt `1.6.20.1.B`: [fork source](https://github.com/spnettec/sofa-bolt).
- SOFA JRaft `1.4.1.B`: parent/extension POMs, core and gRPC adapter; [fork source](https://github.com/spnettec/sofa-jraft).
- Nacos `3.3.0.B`: client/API/common and required client plugins/adapters; [fork source](https://github.com/spnettec/nacos).

These are modified forks of their upstream projects. The 24 POM/JAR files are byte-for-byte copies of the existing private release artifacts, with SHA-256, SHA-1 and MD5 sidecars. The published GAVs were not changed or rebuilt. Parent POMs retain inherited license declarations; Apache-2.0 license texts and applicable NOTICE files are retained under `licenses/`. Third-party dependencies remain resolved from their normal repositories; unrelated private artifacts are not mirrored.

Seata itself is built in its own reactor and is not an external artifact required by these two CI runs; this initial dependency mirror does not claim to publish all Nacos or Seata server distributions. Fixed-version resolution uses the ordinary Maven path layout. Existing historical releases/snapshots are preserved.

Initial fork additions total 3,525,897 bytes of POM/JAR content; the largest file is 1,276,179 bytes, below GitHub's 50 MiB warning and 100 MiB hard limit. No LFS is used.

## Cloud-managed builds

- SOFA Bolt `1.6.20.3.B`: POM, binary and sources from [fork commit `064569cab0`](https://github.com/spnettec/sofa-bolt/commit/064569cab0516d294b387b5c5bdce313b963f38f) (source tree `0b788b09dfae0c793476bfc91a3a5b82baadcd25`). Full Maven tests: 319 passed. Apache-2.0 license unchanged. SHA-256, SHA-1, MD5 sidecars and lock entries included. Earlier versions preserved.

- Nacos client reactor `3.3.2.B` (11 modules including API/common/client and adapters): [fork commit `4d181c4be`](https://github.com/spnettec/nacos/commit/4d181c4be16f444e5ec19a8442094a752f9a1efc), tree `c532c76dab261b51ff98de966776f8755e419c60`. Reactor Maven tests: 4,685 passed. Retains fork thin-client packaging: declare nacos-api, nacos-common, and nacos-client together as existing fork consumers do. Fresh Maven cache compiled these three dependencies together. This is a client-only dependency release, not a server/Copilot release. Apache-2.0 LICENSE and NOTICE unchanged. SHA-256, SHA-1, MD5 sidecars and lock entries included. Earlier versions preserved.

- SOFA JRaft reference dependency `1.4.1.2.B`: parent/extension POMs and core/gRPC adapter POM/JAR/sources from the existing public [fork commit `b4e896066`](https://github.com/spnettec/sofa-jraft/commit/b4e896066b5909d2aa70d65f395e2c8f5efdf8ab). The exact source was previously validated (730 passed, 2 skipped, Dec 12 historical result); the cloud reference build successfully installed these exact artifacts and did not repeat the full JRaft tests. Fresh Maven cache resolved these two modules with their transitive dependencies (including published SOFA Bolt) and compiled. Apache-2.0 license unchanged. Dependency mirror only, not an additional managed source repository.

- Sentinel `2.0.10.3.B`: complete 20-module fork Maven staging, 358 tests passed, no failure/error/skip; [source commit `533d3b3c`](https://github.com/spnettec/Sentinel/commit/533d3b3cb793eac8df4b9038bd37bdafc4d37aaa), tree `1c10f4e468671b83c0a8e54ace216af28b1b0ad7`. Includes all staged Maven deployable artifacts and metadata, with checksums and Apache-2.0 license.

- Seata client dependency closure `2.8.2.B` (45 Maven client/BOM/parent modules, including seata-all and seata-spring-boot-starter): [fork commit `7ed763711`](https://github.com/spnettec/seata/commit/7ed7637119a1fed67c3e14f1420645d2c2d8f4b1), tree `5132e719753bd0624445c8f3e29c75fe44c27e9f`. Reused exact Maven installation outputs from the verified source build, byte-compared with prior install receipts. Previous full verification: 7,302 passed, 8 non-loopback NIC-dependent tests environment-unverified, 65 skipped; no claim of full green. Client scope approved with this limitation. Fresh consumer compile verification is scoped to client dependencies, not server/non-loopback/hardware/production validation. Licenses and notices retained. No additional server release.

- Spring Cloud Alibaba `2026.0.0.2.B`: complete 67-module Maven staging, 227 passed, 6 pre-existing skips, zero failures/errors. [Source commit `1c191ec9d`](https://github.com/spnettec/spring-cloud-alibaba/commit/1c191ec9db8b40f4c0b7da0db48753af1fd5a0cc), tree `f5e18207c29e8fb40fd4c0f9bcc009dbddb6aa8e`. Consumer compile verified with Nacos, Sentinel, RocketMQ and Seata starter dependency closure. Seata client release retains its explicitly approved eight non-loopback environment-unverified tests; no full server/runtime validation claim. Maven deployable artifacts, metadata and checksums; Apache-2.0 license retained.

- Apache PLC4X Java dependency closure `2.0.0.B-SNAPSHOT`: [public fork source `bc482bf77`](https://github.com/spnettec/plc4x/commit/bc482bf77e9a61e36db2aac1b91379bc1522d227), tree `f5886db0852c23d73624b7cb4f79c8023bf492e2`. Actual 66-module selected Maven reactor succeeded, 6,820 tests passed, 236 skipped, zero failures/errors. Published only the 47 Maven modules (including parent POMs) resolved by a fresh compile of all 37 directly requested PLC4J dependencies; their 85 primary POM/JARs matched staged bytes. Ordinary Java sources included, timestamped Maven snapshot metadata and checksums retained; test-only artifacts, KAR distributions and standalone server distribution excluded. No hardware, Karaf runtime or Go validation is claimed. Apache-2.0 LICENSE and NOTICE retained.

- Nacos client same-version update `3.3.2.B` (2026-12-30): [fork source `e8b0147d2`](https://github.com/spnettec/nacos/commit/e8b0147d217ec0646f698a9617615998362a0b67), exact tested tree `1b2176f00ff9482daf8090aea2c3c1d685dd7c91`. Prompt initial listener deduplication; 11-module client staging 4,704 tests passed, 2 existing skips (one profile-gated, one disabled), zero failures/errors on complete retest. Previous isolated timing failure passed isolated and full retest. Preserve thin-client API/common/client declarations and current Maven coordinates. Updated tested artifacts and checksums; no full Nacos server/Copilot release.
