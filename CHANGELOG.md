# Changelog

## [0.2.8](https://github.com/home-operations/echo/compare/0.2.7...0.2.8) (2027-01-02)


### Bug Fixes

* **container:** update image mirror.gcr.io/curlimages/curl (11e64e2 → 3fb7e13) ([#163](https://github.com/home-operations/echo/issues/163)) ([3a5f340](https://github.com/home-operations/echo/commit/3a5f3406acd78a77eadeb302302fcc60160fdc3b))
* **go:** update module github.com/kimmachinegun/automemlimit (v1.0.0 → v1.0.1) ([#160](https://github.com/home-operations/echo/issues/160)) ([5715260](https://github.com/home-operations/echo/commit/57152601916b875c11559f03fe7bf67a81da71e0))


### Continuous Integration

* **govulncheck:** run the scan on a schedule ([6360a0e](https://github.com/home-operations/echo/commit/6360a0eb6fafc520f826be728d071f4a40a80f61))
* mark issues and PRs stale after 180 days, close 14 days later ([43999e4](https://github.com/home-operations/echo/commit/43999e4eb05deffe3674b7112911ceac9ffccd82))
* **release:** compress image layers with zstd ([3adcff9](https://github.com/home-operations/echo/commit/3adcff97ba2385bcc999f2d2a70bd6fe81e27016))
* replace the shared workflow-lint action with zizmor-action ([6dc0cf4](https://github.com/home-operations/echo/commit/6dc0cf495b6883e781575c5e004b017c3326390b))


### Miscellaneous Chores

* **container:** update image mirror.gcr.io/curlimages/curl (8.23.0 → 8.24.0) ([#206](https://github.com/home-operations/echo/issues/206)) ([e6670f2](https://github.com/home-operations/echo/commit/e6670f28ffb68a56217870d0bb493e39b663fc47))
* **github-action:** update action docker/github-builder (v1.18.0 → v1.18.1) ([#159](https://github.com/home-operations/echo/issues/159)) ([d0254c9](https://github.com/home-operations/echo/commit/d0254c915e5d5d6d4939bcc91b39e70ea27acbe1))
* **github-action:** update action docker/github-builder (v1.18.1 → v1.19.0) ([#172](https://github.com/home-operations/echo/issues/172)) ([1ad75ec](https://github.com/home-operations/echo/commit/1ad75ecb70de12abadf08243a610877c8cf14f75))
* **github-action:** update action docker/github-builder (v1.21.0 → v1.22.0) ([#221](https://github.com/home-operations/echo/issues/221)) ([304d715](https://github.com/home-operations/echo/commit/304d715725d5bebdb63a77a5d0468adb7a6119fd))
* **github-action:** update action docker/login-action (v4.6.0 → v4.7.0) ([#161](https://github.com/home-operations/echo/issues/161)) ([7fa889c](https://github.com/home-operations/echo/commit/7fa889c38bd9ae341b9cad41925d479b573afa48))
* **github-action:** update action docker/login-action (v4.7.0 → v4.8.0) ([#171](https://github.com/home-operations/echo/issues/171)) ([65f6484](https://github.com/home-operations/echo/commit/65f648429b9409e40bff278aff534e3e27088ec2))
* **github-action:** update action googleapis/release-please-action (v5.0.0 → v5.0.2) ([#210](https://github.com/home-operations/echo/issues/210)) ([ae2e2b7](https://github.com/home-operations/echo/commit/ae2e2b7a16a2cdc9f21b1c2254288287a5edd4f2))
* **github-action:** update action googleapis/release-please-action (v5.0.2 → v5.0.3) ([#215](https://github.com/home-operations/echo/issues/215)) ([f6d13d7](https://github.com/home-operations/echo/commit/f6d13d78d52e20ada773a6a52954333f65e2cd7d))
* **github-action:** update action helm/kind-action (v1.15.1 → v1.15.2) ([#170](https://github.com/home-operations/echo/issues/170)) ([7e89aea](https://github.com/home-operations/echo/commit/7e89aea211a4b2804e2e012de5cdbabd7aef4fb0))
* **github-action:** update action jdx/mise-action (v5.2.1 → v5.2.2) ([#158](https://github.com/home-operations/echo/issues/158)) ([98a33e2](https://github.com/home-operations/echo/commit/98a33e242a317ba2bf6a4e2f4f80f219d8000e36))
* **github-action:** update action jdx/mise-action (v5.2.10 → v5.3.0) ([#187](https://github.com/home-operations/echo/issues/187)) ([1221df3](https://github.com/home-operations/echo/commit/1221df3bcad67ebc27f86efb015835ea323a9c97))
* **github-action:** update action jdx/mise-action (v5.2.2 → v5.2.3) ([#162](https://github.com/home-operations/echo/issues/162)) ([11815ac](https://github.com/home-operations/echo/commit/11815ace95aba39684baffd29087505f1f544e58))
* **github-action:** update action jdx/mise-action (v5.2.3 → v5.2.4) ([#165](https://github.com/home-operations/echo/issues/165)) ([b2bc383](https://github.com/home-operations/echo/commit/b2bc383387bcdb9f9896ca898ed39c6cb66e9d65))
* **github-action:** update action jdx/mise-action (v5.2.4 → v5.2.5) ([#167](https://github.com/home-operations/echo/issues/167)) ([8bc4d30](https://github.com/home-operations/echo/commit/8bc4d30e9cbfc6bc47eef5a20723167713306767))
* **github-action:** update action jdx/mise-action (v5.2.6 → v5.2.7) ([#174](https://github.com/home-operations/echo/issues/174)) ([1cf5719](https://github.com/home-operations/echo/commit/1cf57193b379fed5d8421033c6a80223819446f2))
* **github-action:** update action jdx/mise-action (v5.2.7 → v5.2.8) ([#178](https://github.com/home-operations/echo/issues/178)) ([f16dce6](https://github.com/home-operations/echo/commit/f16dce6f0a01baa9a986616c4b4e5bd53ad0f72c))
* **github-action:** update action jdx/mise-action (v5.2.8 → v5.2.9) ([#184](https://github.com/home-operations/echo/issues/184)) ([130c68f](https://github.com/home-operations/echo/commit/130c68f715899466950043aa847e8bf724dfa7ae))
* **github-action:** update action jdx/mise-action (v5.3.0 → v5.4.0) ([#197](https://github.com/home-operations/echo/issues/197)) ([b7b14b5](https://github.com/home-operations/echo/commit/b7b14b5d8ea6b6e1662537e47f193631f8423d36))
* **github-action:** update action jdx/mise-action (v5.5.0 → v5.6.0) ([#208](https://github.com/home-operations/echo/issues/208)) ([26003e1](https://github.com/home-operations/echo/commit/26003e16ad6ca107dac81dacd0ba6e5113c1ee0e))
* **github-action:** update action jdx/mise-action (v5.6.0 → v5.6.1) ([#214](https://github.com/home-operations/echo/issues/214)) ([a25ec9d](https://github.com/home-operations/echo/commit/a25ec9db2d73b5e5eb4531a26f6b1cc2c53b1bb4))
* **github-action:** update action jdx/mise-action (v5.6.1 → v5.6.2) ([#220](https://github.com/home-operations/echo/issues/220)) ([4d771e3](https://github.com/home-operations/echo/commit/4d771e31a19d11b4125287f0bedd6f539042a7e8))
* **github-action:** update action jdx/mise-action (v5.6.2 → v5.7.0) ([#227](https://github.com/home-operations/echo/issues/227)) ([73f95a7](https://github.com/home-operations/echo/commit/73f95a7cf1ca7cf942ec0a2e001927a3c56f820a))
* **github-action:** update action jdx/mise-action (v5.7.0 → v5.7.1) ([#228](https://github.com/home-operations/echo/issues/228)) ([99484b6](https://github.com/home-operations/echo/commit/99484b60736d53b6fd60434a2b39e210e49e5de6))
* **github-action:** update action jdx/mise-action (v5.7.1 → v5.8.0) ([#230](https://github.com/home-operations/echo/issues/230)) ([a6681c3](https://github.com/home-operations/echo/commit/a6681c31e4bf6f2266e74ed94866b91356c00063))
* **github-action:** update action zizmorcore/zizmor-action (v0.8.1 → v0.9.2) ([#188](https://github.com/home-operations/echo/issues/188)) ([bbcfcf4](https://github.com/home-operations/echo/commit/bbcfcf47ce6b56b0b5880ac4bedb4db0c522dd36))
* **github-action:** update github-actions ([#155](https://github.com/home-operations/echo/issues/155)) ([b82da9a](https://github.com/home-operations/echo/commit/b82da9a4e6f5e815a0eec95b3294a75343dc4712))
* **github-action:** update github-actions ([#168](https://github.com/home-operations/echo/issues/168)) ([756ffb9](https://github.com/home-operations/echo/commit/756ffb929a8d2bfbc64acbd7d3d6f0c8334f185d))
* **github-action:** update github-actions ([#186](https://github.com/home-operations/echo/issues/186)) ([4d1c356](https://github.com/home-operations/echo/commit/4d1c356844a152c41dd522e1d6e704d3710c0530))
* **github-action:** update github-actions ([#201](https://github.com/home-operations/echo/issues/201)) ([691c52d](https://github.com/home-operations/echo/commit/691c52d5793bdb9221e4282deb0ffd6128f80574))
* **github-action:** update github-actions ([#225](https://github.com/home-operations/echo/issues/225)) ([f2a4dd6](https://github.com/home-operations/echo/commit/f2a4dd6d2d047bdbc9084355b7e34f5a554c4b50))
* **github-release:** update release helm-unittest/helm-unittest (v1.2.1 → v1.3.0) ([#194](https://github.com/home-operations/echo/issues/194)) ([0589edd](https://github.com/home-operations/echo/commit/0589eddeca7af869cda9a5b6810904eba084d123))
* **go:** update module github.com/caarlos0/env/v11 (v11.4.1 → v11.4.2) ([#166](https://github.com/home-operations/echo/issues/166)) ([535c5f1](https://github.com/home-operations/echo/commit/535c5f12c283db237fad5238c8e0b28778ca8405))
* **go:** update module github.com/coder/websocket (v1.8.15 → v1.8.16) ([#202](https://github.com/home-operations/echo/issues/202)) ([546c60d](https://github.com/home-operations/echo/commit/546c60d3b84ebd68ee25d447d8e3d5bb8c934ef7))
* **go:** update module github.com/coder/websocket (v1.8.16 → v1.8.17) ([#218](https://github.com/home-operations/echo/issues/218)) ([ded1157](https://github.com/home-operations/echo/commit/ded11578f66fdc808eba16ef9150c9ba9f6c6c81))
* **go:** update module github.com/kimmachinegun/automemlimit (v1.0.1 → v1.0.2) ([#179](https://github.com/home-operations/echo/issues/179)) ([ce7b791](https://github.com/home-operations/echo/commit/ce7b791329a2000435beac3ef31dcb647b411519))
* **go:** update module golang.org/x/sync (v0.24.0 → v0.25.0) ([#175](https://github.com/home-operations/echo/issues/175)) ([391960c](https://github.com/home-operations/echo/commit/391960cb84ece9312bf8ff636b4dfa87491108f1))
* **mise:** install oxfmt from GitHub releases ([#181](https://github.com/home-operations/echo/issues/181)) ([f665855](https://github.com/home-operations/echo/commit/f665855a2a90483cff924b4e2c47abc5107e5b39))
* **mise:** update mise tools ([#209](https://github.com/home-operations/echo/issues/209)) ([8dbad4e](https://github.com/home-operations/echo/commit/8dbad4ed28ca4a3a47c78b137316f81762edcdec))
* **mise:** update tool aqua:dadav/helm-schema (0.23.5 → 0.24.0) ([#153](https://github.com/home-operations/echo/issues/153)) ([80e1d87](https://github.com/home-operations/echo/commit/80e1d87870012fe06d9e262b38e371fc4563aea3))
* **mise:** update tool aqua:dadav/helm-schema (0.24.0 → 0.25.0) ([#219](https://github.com/home-operations/echo/issues/219)) ([3a0b1a0](https://github.com/home-operations/echo/commit/3a0b1a004b1ee1a6cbe5b41fafcf63e04f839707))
* **mise:** update tool cosign (3.1.3 → 3.1.4) ([#157](https://github.com/home-operations/echo/issues/157)) ([3492f2d](https://github.com/home-operations/echo/commit/3492f2dc027c25910fe89a6e30d0469c93a32db0))
* **mise:** update tool cosign (3.1.4 → 3.1.5) ([#193](https://github.com/home-operations/echo/issues/193)) ([2e4d1fc](https://github.com/home-operations/echo/commit/2e4d1fc39b22bee6475cb4b0c6a9266452c0fc04))
* **mise:** update tool cosign (3.1.5 → 3.1.6) ([#195](https://github.com/home-operations/echo/issues/195)) ([16556f5](https://github.com/home-operations/echo/commit/16556f5ece6f076c8f2110a7d6052bda5142f1a3))
* **mise:** update tool cosign (3.1.6 → 3.1.7) ([#224](https://github.com/home-operations/echo/issues/224)) ([cb60f74](https://github.com/home-operations/echo/commit/cb60f74a2573d8c0458f4972717c447a3d22b344))
* **mise:** update tool github:oxc-project/oxc (0.75.0 → 0.78.0) ([#183](https://github.com/home-operations/echo/issues/183)) ([855aad3](https://github.com/home-operations/echo/commit/855aad35735b9ba00184efd457b9ae598858901b))
* **mise:** update tool github:oxc-project/oxc (0.78.0 → 0.79.0) ([#185](https://github.com/home-operations/echo/issues/185)) ([db0e04c](https://github.com/home-operations/echo/commit/db0e04cad561f176f62f4f4d7854c07b2037e4cf))
* **mise:** update tool github:oxc-project/oxc (0.79.0 → 0.80.0) ([#191](https://github.com/home-operations/echo/issues/191)) ([9863dcf](https://github.com/home-operations/echo/commit/9863dcf491f09883d259cad3617351bb984090a6))
* **mise:** update tool github:oxc-project/oxc (0.80.0 → 0.81.0) ([#198](https://github.com/home-operations/echo/issues/198)) ([7562cb0](https://github.com/home-operations/echo/commit/7562cb0293ca010af9c4753e86a7805a891b5c18))
* **mise:** update tool github:oxc-project/oxc (0.81.0 → 0.82.0) ([#207](https://github.com/home-operations/echo/issues/207)) ([5e54d7d](https://github.com/home-operations/echo/commit/5e54d7de6f060c867cbb1c4e00635b8a61be3c25))
* **mise:** update tool github:oxc-project/oxc (0.82.0 → 0.83.0) ([#217](https://github.com/home-operations/echo/issues/217)) ([c62f0da](https://github.com/home-operations/echo/commit/c62f0da72daa771b586b6a8f4438344ccbf5d992))
* **mise:** update tool github:oxc-project/oxc (0.83.0 → 0.84.0) ([#226](https://github.com/home-operations/echo/issues/226)) ([1e9eabd](https://github.com/home-operations/echo/commit/1e9eabd96f948710cfdaa799e4a46f90ad3cc95e))
* **mise:** update tool github:oxc-project/oxc (0.84.0 → 0.85.0) ([#229](https://github.com/home-operations/echo/issues/229)) ([74a1cd3](https://github.com/home-operations/echo/commit/74a1cd3bceecf911620fdf6cd0a286b7191d7715))
* **mise:** update tool go (1.27.3 → 1.27.4) ([#177](https://github.com/home-operations/echo/issues/177)) ([a6945da](https://github.com/home-operations/echo/commit/a6945da7f74a0921a763b88f6e1d0a9d2adb0c54))
* **mise:** update tool go (1.27.4 → 1.27.5) ([#211](https://github.com/home-operations/echo/issues/211)) ([45f8a76](https://github.com/home-operations/echo/commit/45f8a760379aa1bf16917b2bd0830d4d4aa2bb52))
* **mise:** update tool go:golang.org/x/vuln/cmd/govulncheck (1.9.0 → v1.10.0) ([#182](https://github.com/home-operations/echo/issues/182)) ([c3a8cd3](https://github.com/home-operations/echo/commit/c3a8cd3914b2a6482b7b7da5a946f87b883bf8c9))
* **mise:** update tool golangci-lint (2.15.0 → 2.16.0) ([#212](https://github.com/home-operations/echo/issues/212)) ([e26b9b1](https://github.com/home-operations/echo/commit/e26b9b14b2c4f95cbfdbec8b3c7902603c1460f6))
* **mise:** update tool helm (4.3.1 → 4.3.2) ([#180](https://github.com/home-operations/echo/issues/180)) ([74c11c1](https://github.com/home-operations/echo/commit/74c11c17f8c62215e92d26e2ac05e1a230d68d1f))
* **mise:** update tool helm (4.3.2 → 4.3.3) ([#205](https://github.com/home-operations/echo/issues/205)) ([357ebb3](https://github.com/home-operations/echo/commit/357ebb34d784c0a6d61669f32c0f2aac6ce03ccf))
* **mise:** update tool helm-docs (1.14.2 → 1.15.0) ([#199](https://github.com/home-operations/echo/issues/199)) ([41f9499](https://github.com/home-operations/echo/commit/41f9499d7e9b70c6cef3cbb279b8ee042792e1ca))
* **mise:** update tool helm-docs (1.15.0 → 1.15.1) ([#200](https://github.com/home-operations/echo/issues/200)) ([b26e20b](https://github.com/home-operations/echo/commit/b26e20b693a132b97404484804d25d63c6c26199))
* **mise:** update tool helm-docs (1.15.1 → 1.16.0) ([#222](https://github.com/home-operations/echo/issues/222)) ([b6764b0](https://github.com/home-operations/echo/commit/b6764b0e6d8b580241974555dd44943bccecbda9))
* **mise:** update tool helm-docs (1.16.0 → 1.16.1) ([#223](https://github.com/home-operations/echo/issues/223)) ([8264999](https://github.com/home-operations/echo/commit/82649997c572c065a710a3a00bd50d06bcd628ee))
* **mise:** update tool lefthook (2.2.2 → 2.2.3) ([#192](https://github.com/home-operations/echo/issues/192)) ([9c60e03](https://github.com/home-operations/echo/commit/9c60e03112e365918243d1906c98ee7274e1be59))
* **mise:** update tool lefthook (2.2.3 → 2.2.4) ([#196](https://github.com/home-operations/echo/issues/196)) ([75195af](https://github.com/home-operations/echo/commit/75195af119edbf6f8e1937da8417370eee1dd522))
* **mise:** update tool lefthook (2.2.4 → 2.3.0) ([#203](https://github.com/home-operations/echo/issues/203)) ([4288948](https://github.com/home-operations/echo/commit/42889481c1181eed2dfaa5198401c2ad10a4bdf5))
* **mise:** update tool lefthook (2.3.0 → 2.3.1) ([#204](https://github.com/home-operations/echo/issues/204)) ([9bb08fc](https://github.com/home-operations/echo/commit/9bb08fc514909b9fe34770fdcae17613b4f82fb3))
* **mise:** update tool lefthook (2.3.2 → 2.3.3) ([#216](https://github.com/home-operations/echo/issues/216)) ([ccf1c80](https://github.com/home-operations/echo/commit/ccf1c802403adc4c5824ae6a4f0e96182d4bd71c))
* **mise:** update tool oxfmt (0.73.0 → 0.74.0) ([#156](https://github.com/home-operations/echo/issues/156)) ([e27050f](https://github.com/home-operations/echo/commit/e27050f261627fda11fb54c0e450fed455debdd9))
* **mise:** update tool oxfmt (0.74.0 → 0.75.0) ([#164](https://github.com/home-operations/echo/issues/164)) ([2d23a57](https://github.com/home-operations/echo/commit/2d23a57d570613bc3b03d84f0eca92a46902aaea))
* **mise:** update tool yq (4.54.1 → 4.54.2) ([#173](https://github.com/home-operations/echo/issues/173)) ([7c1e49f](https://github.com/home-operations/echo/commit/7c1e49f88be28e3572686a7b93648c9ca46b6e5d))
* **mise:** update tool yq (4.54.2 → 4.54.3) ([#176](https://github.com/home-operations/echo/issues/176)) ([09b3014](https://github.com/home-operations/echo/commit/09b301411fc880354988ba1259fd30636f1dfaf9))
* **mise:** update tool yq (4.54.3 → 4.55.1) ([#213](https://github.com/home-operations/echo/issues/213)) ([30966c4](https://github.com/home-operations/echo/commit/30966c470041f2cb97f40895e4e268ac8f5a975d))
* **mise:** update tool zizmor (1.31.1 → 1.32.0) ([#169](https://github.com/home-operations/echo/issues/169)) ([e6b9d76](https://github.com/home-operations/echo/commit/e6b9d76c9de2908f538f0f7e081882490ea0bf94))
* **mise:** update tool zizmor (1.32.0 → 1.33.0) ([#189](https://github.com/home-operations/echo/issues/189)) ([8dc4dc4](https://github.com/home-operations/echo/commit/8dc4dc40a0a6cbbcd142907f5140ba01f20b2ea6))
* **mise:** update tool zizmor (1.33.0 → 1.33.1) ([#190](https://github.com/home-operations/echo/issues/190)) ([bf2aa7b](https://github.com/home-operations/echo/commit/bf2aa7b309f799555a44dfc7639ec200465e0e1a))
* **mise:** update tool zizmor (1.33.1 → 1.34.0) ([#232](https://github.com/home-operations/echo/issues/232)) ([e7f7a3e](https://github.com/home-operations/echo/commit/e7f7a3e0efbfdbe01f1124ed17f0a0addebfce34))
* **renovate:** extend the org preset from home-operations/.github ([5133c0d](https://github.com/home-operations/echo/commit/5133c0d8b668be65d9874060ba7eedd931ae1394))

## [0.2.7](https://github.com/home-operations/echo/compare/0.2.6...0.2.7) (2026-10-21)


### Features

* **container:** update image mirror.gcr.io/curlimages/curl (8.22.0 → 8.23.0) ([#148](https://github.com/home-operations/echo/issues/148)) ([1216219](https://github.com/home-operations/echo/commit/121621903d33696b8cd0055ce9b60ceb0bd0ed3b))


### Bug Fixes

* **container:** update image mirror.gcr.io/curlimages/curl (a134550 → 11e64e2) ([#149](https://github.com/home-operations/echo/issues/149)) ([627b74c](https://github.com/home-operations/echo/commit/627b74c8e6f99335b9118165c2c1ea18e242df4e))


### Miscellaneous Chores

* **github-action:** update action jdx/mise-action (v5.1.2 → v5.2.0) ([#150](https://github.com/home-operations/echo/issues/150)) ([c11fe37](https://github.com/home-operations/echo/commit/c11fe37d45e5d0d521c1c61affd354d344857c50))
* **mise:** update mise tools ([#146](https://github.com/home-operations/echo/issues/146)) ([ffab4c3](https://github.com/home-operations/echo/commit/ffab4c30ba725dea040a99b2c4e43bf3741ba3d0))
* **mise:** update tool go (1.27.2 → 1.27.3) ([#152](https://github.com/home-operations/echo/issues/152)) ([49c0a52](https://github.com/home-operations/echo/commit/49c0a52c57bbd82ce92099b8a450baf87c7918fb))
* **mise:** update tool golangci-lint (2.14.0 → 2.15.0) ([#151](https://github.com/home-operations/echo/issues/151)) ([1cabab3](https://github.com/home-operations/echo/commit/1cabab3345cc50ec37ff27c1e7143f18b2877d7f))

## [0.2.6](https://github.com/home-operations/echo/compare/0.2.5...0.2.6) (2026-10-18)


### Features

* **go:** update module github.com/prometheus/client_golang (v1.24.1 → v1.25.0) ([#141](https://github.com/home-operations/echo/issues/141)) ([904199f](https://github.com/home-operations/echo/commit/904199fa537eced70c644695a60d9b4dcc38cc63))
* **go:** update module golang.org/x/sync (v0.22.0 → v0.23.0) ([#107](https://github.com/home-operations/echo/issues/107)) ([1428cb5](https://github.com/home-operations/echo/commit/1428cb5af972dd15b33e6eda7f4c3f09f335067a))
* **go:** update module golang.org/x/sync (v0.23.0 → v0.24.0) ([#139](https://github.com/home-operations/echo/issues/139)) ([3930fff](https://github.com/home-operations/echo/commit/3930fff7e87224fea108afb953be8df966454c2b))


### Documentation

* **agents:** point to the org AI Usage Policy instead of restating it ([ba5f3f5](https://github.com/home-operations/echo/commit/ba5f3f5b5727f3e36077b85f267638ed03072cb0))
* **agents:** update AI usage policy summary ([821b01c](https://github.com/home-operations/echo/commit/821b01c6406e06f1f7a3af68218e4a0d8f2e35a8))


### Continuous Integration

* **github-action:** update github-actions ([#118](https://github.com/home-operations/echo/issues/118)) ([670426b](https://github.com/home-operations/echo/commit/670426bf8bf030428bfcf3be497aa4de3daf38a8))
* **renovate:** regenerate generated files on Renovate pull requests ([#142](https://github.com/home-operations/echo/issues/142)) ([60006eb](https://github.com/home-operations/echo/commit/60006eb8f91707f2f18c5c2a2b45cde508e8b5e6))
* **renovate:** remove the dispatch workflow ([6796a72](https://github.com/home-operations/echo/commit/6796a7213c11ae29259e35bf183103403f8306f8))


### Miscellaneous Chores

* **github-action:** update action helm/kind-action (v1.14.0 → v1.15.0) ([#106](https://github.com/home-operations/echo/issues/106)) ([533acd8](https://github.com/home-operations/echo/commit/533acd8eead891e77be7d064431dc5c3b057efc0))
* **github-action:** update action helm/kind-action (v1.15.0 → v1.15.1) ([#136](https://github.com/home-operations/echo/issues/136)) ([0230a55](https://github.com/home-operations/echo/commit/0230a5547d2364ac8f18a79e0384876da81adc6c))
* **github-action:** update action jdx/mise-action (v4.3.0 → v5.0.0) ([#124](https://github.com/home-operations/echo/issues/124)) ([4dd0d0a](https://github.com/home-operations/echo/commit/4dd0d0ae39b4a9d6cf8a8e02e81dcc3bb8146955))
* **github-action:** update action jdx/mise-action (v5.0.0 → v5.0.1) ([#128](https://github.com/home-operations/echo/issues/128)) ([67d9d95](https://github.com/home-operations/echo/commit/67d9d95efa808bd950db86a3fd54a10c4b879543))
* **github-action:** update action jdx/mise-action (v5.0.1 → v5.1.1) ([#131](https://github.com/home-operations/echo/issues/131)) ([0966999](https://github.com/home-operations/echo/commit/09669993f0e82d8a25baf4ee0ad6e3e0a406f6a7))
* **github-action:** update action kindest/node (v1.34.0 → v1.37.0) ([#112](https://github.com/home-operations/echo/issues/112)) ([069480f](https://github.com/home-operations/echo/commit/069480fc4b9ebf4e6c500955b569699272009b83))
* **github-action:** update action ubuntu (24.04 → 26.04) ([#117](https://github.com/home-operations/echo/issues/117)) ([87b1472](https://github.com/home-operations/echo/commit/87b1472ea002c7bbade2295e751887ef9c1b624f))
* **github-action:** update github-actions ([#116](https://github.com/home-operations/echo/issues/116)) ([0d9d280](https://github.com/home-operations/echo/commit/0d9d280204ecf65c07f27d83d1d25494bc023390))
* **github-action:** update github-actions ([#143](https://github.com/home-operations/echo/issues/143)) ([20de4a5](https://github.com/home-operations/echo/commit/20de4a5264ac720a8c16b753b31e8e9641301478))
* **github-release:** update release helm-unittest/helm-unittest (v1.1.2 → v1.2.0) ([#123](https://github.com/home-operations/echo/issues/123)) ([fd0eb8c](https://github.com/home-operations/echo/commit/fd0eb8c64715860971e7c05cb0a860318d415223))
* **github-release:** update release helm-unittest/helm-unittest (v1.2.0 → v1.2.1) ([#127](https://github.com/home-operations/echo/issues/127)) ([e805b95](https://github.com/home-operations/echo/commit/e805b955b9b3ba9c5bcc2fb3c062da4b517998c5))
* **github-release:** update release kubernetes-sigs/kind (v0.30.0 → v0.33.0) ([#113](https://github.com/home-operations/echo/issues/113)) ([759bf85](https://github.com/home-operations/echo/commit/759bf85a4159c9cdd5a4f91545aa0989a03c937d))
* **mise:** bump Go to 1.27.2 ([#137](https://github.com/home-operations/echo/issues/137)) ([9a9b1f6](https://github.com/home-operations/echo/commit/9a9b1f6d75faccf1e885277850bcc7ed5f7f2a14))
* **mise:** update mise tools ([#140](https://github.com/home-operations/echo/issues/140)) ([3d8a467](https://github.com/home-operations/echo/commit/3d8a467778c4275e45505ad800658e04351a41ce))
* **mise:** update tool go (1.27.0 → 1.27.1) ([#105](https://github.com/home-operations/echo/issues/105)) ([503b21c](https://github.com/home-operations/echo/commit/503b21c50ffbf1ba003d18463f28dc1fca793a1a))
* **mise:** update tool go:golang.org/x/vuln/cmd/govulncheck (1.7.0 → v1.8.0) ([#108](https://github.com/home-operations/echo/issues/108)) ([4177d71](https://github.com/home-operations/echo/commit/4177d713d88a946f58d3ffcbc79c7b58263f015c))
* **mise:** update tool golangci-lint (2.13.2 → 2.14.0) ([#121](https://github.com/home-operations/echo/issues/121)) ([217ff7a](https://github.com/home-operations/echo/commit/217ff7a1e7fe6494699bbc1a9cbc8321876e54ac))
* **mise:** update tool helm (4.2.4 → 4.3.0) ([#111](https://github.com/home-operations/echo/issues/111)) ([9fec1f3](https://github.com/home-operations/echo/commit/9fec1f342adfbe0f122610161d83c3d5d491affd))
* **mise:** update tool lefthook (2.1.12 → 2.1.14) ([#114](https://github.com/home-operations/echo/issues/114)) ([e59f640](https://github.com/home-operations/echo/commit/e59f640df8f0bcfc5ded5ebf6b7123ee05081b98))
* **mise:** update tool lefthook (2.1.14 → 2.1.15) ([#126](https://github.com/home-operations/echo/issues/126)) ([c872cde](https://github.com/home-operations/echo/commit/c872cde4b97d2e664b4e31f62e331f611ba6a37c))
* **mise:** update tool lefthook (2.1.15 → 2.1.16) ([#129](https://github.com/home-operations/echo/issues/129)) ([e74b83e](https://github.com/home-operations/echo/commit/e74b83efb38d7fa9c96336c5c4c9a530a33ae2e2))
* **mise:** update tool lefthook (2.1.16 → 2.1.17) ([#130](https://github.com/home-operations/echo/issues/130)) ([8369d27](https://github.com/home-operations/echo/commit/8369d276eecb36dd4a098e73e7750e6253ed8ad7))
* **mise:** update tool lefthook (2.1.17 → 2.2.0) ([#138](https://github.com/home-operations/echo/issues/138)) ([0651c65](https://github.com/home-operations/echo/commit/0651c6506af3fb61cc83ee12704b868e8779269d))
* **mise:** update tool lefthook (2.2.1 → 2.2.2) ([#144](https://github.com/home-operations/echo/issues/144)) ([5d62157](https://github.com/home-operations/echo/commit/5d62157996e21effc596e197ea4db2e2bf8e6f4c))
* **mise:** update tool oxfmt (0.65.0 → 0.66.0) ([#103](https://github.com/home-operations/echo/issues/103)) ([3ed2410](https://github.com/home-operations/echo/commit/3ed24101a7609e8728184e15f35b6c5a80dce94e))
* **mise:** update tool oxfmt (0.66.0 → 0.67.0) ([#109](https://github.com/home-operations/echo/issues/109)) ([07ee3e9](https://github.com/home-operations/echo/commit/07ee3e99fb1ef25223bcf7c090336eb8fcdc2706))
* **mise:** update tool oxfmt (0.67.0 → 0.68.0) ([#115](https://github.com/home-operations/echo/issues/115)) ([29a50c5](https://github.com/home-operations/echo/commit/29a50c53530f5512d5023feece5adfb9d1d7f6a5))
* **mise:** update tool oxfmt (0.68.0 → 0.69.0) ([#119](https://github.com/home-operations/echo/issues/119)) ([c343a22](https://github.com/home-operations/echo/commit/c343a22252d06ab19a48621e0ae45fdd891eb3e8))
* **mise:** update tool oxfmt (0.69.0 → 0.70.0) ([#120](https://github.com/home-operations/echo/issues/120)) ([46e05ba](https://github.com/home-operations/echo/commit/46e05baf2b14f731ba10338a6344514b9827d151))
* **mise:** update tool oxfmt (0.70.0 → 0.71.0) ([#122](https://github.com/home-operations/echo/issues/122)) ([0a9214a](https://github.com/home-operations/echo/commit/0a9214a2cdb62f2342a6803be6c2a426c9e53823))
* **mise:** update tool oxfmt (0.71.0 → 0.72.0) ([#132](https://github.com/home-operations/echo/issues/132)) ([85a0567](https://github.com/home-operations/echo/commit/85a0567077fd806b7d36efe0dfd15a0e44b77734))
* **mise:** update tool oxfmt (0.72.0 → 0.73.0) ([#145](https://github.com/home-operations/echo/issues/145)) ([f75c4f7](https://github.com/home-operations/echo/commit/f75c4f7cf324602ebaa17edd1fd01f5cbe648936))
* **mise:** update tool yq (4.53.6 → 4.54.1) ([#125](https://github.com/home-operations/echo/issues/125)) ([72ef1c8](https://github.com/home-operations/echo/commit/72ef1c8740d6915d84a2afc5522ddff5471a5cd3))
* **mise:** update tool zizmor (1.30.0 → 1.30.1) ([#110](https://github.com/home-operations/echo/issues/110)) ([ab8079a](https://github.com/home-operations/echo/commit/ab8079ae5bff560f15f022ff9b299cc4fc7b6e64))
* **mise:** upgrade lockfile to format revision 3 ([3d81362](https://github.com/home-operations/echo/commit/3d81362495e8823b339d01585259fecde29844a4))

## [0.2.5](https://github.com/home-operations/echo/compare/0.2.4...0.2.5) (2026-09-03)


### Features

* **container:** update image mirror.gcr.io/curlimages/curl (8.21.0 → 8.22.0) ([#100](https://github.com/home-operations/echo/issues/100)) ([21bce06](https://github.com/home-operations/echo/commit/21bce06256dd1fa18432015aa19cb3c48d814dd1))
* serve the echo natively over HTTPS on a second listener ([#102](https://github.com/home-operations/echo/issues/102)) ([8e8c995](https://github.com/home-operations/echo/commit/8e8c9953e93a6688f0c1896aaf35644b83dc50e7))


### Documentation

* **agents:** derive Go version from go.mod ([7eb0dbc](https://github.com/home-operations/echo/commit/7eb0dbc021b5046855788c560617f07aba0d0c68))


### Miscellaneous Chores

* **github-action:** update action jdx/mise-action (v4.2.5 → v4.3.0) ([#96](https://github.com/home-operations/echo/issues/96)) ([ec68a00](https://github.com/home-operations/echo/commit/ec68a00bf474b4d4df15d3f0474ee6dc4d118d2e))
* **mise:** update tool aqua:dadav/helm-schema (0.23.4 → 0.23.5) ([#94](https://github.com/home-operations/echo/issues/94)) ([ca49e06](https://github.com/home-operations/echo/commit/ca49e06399f03922c24a367807ecaba582b58bca))
* **mise:** update tool golangci-lint (2.13.1 → 2.13.2) ([#97](https://github.com/home-operations/echo/issues/97)) ([2095b42](https://github.com/home-operations/echo/commit/2095b42ef16f7bfe2bcfeb6fe6124e06d748662c))
* **mise:** update tool lefthook (2.1.11 → 2.1.12) ([#98](https://github.com/home-operations/echo/issues/98)) ([a59e353](https://github.com/home-operations/echo/commit/a59e353a6426a13d669fafa3be093fcd0bfa8044))
* **mise:** update tool oxfmt (0.64.0 → 0.65.0) ([#95](https://github.com/home-operations/echo/issues/95)) ([650ac02](https://github.com/home-operations/echo/commit/650ac02d464cc391227b995bc8ee60794ce9c796))
* **mise:** update tool zizmor (1.29.0 → 1.30.0) ([#101](https://github.com/home-operations/echo/issues/101)) ([5df6f99](https://github.com/home-operations/echo/commit/5df6f99824fc531543c1bc21d75e93fde7619da8))

## [0.2.4](https://github.com/home-operations/echo/compare/0.2.3...0.2.4) (2026-08-27)


### Features

* **go:** update module github.com/kimmachinegun/automemlimit (v0.7.5 → v1.0.0) ([#91](https://github.com/home-operations/echo/issues/91)) ([95ccf2d](https://github.com/home-operations/echo/commit/95ccf2d3c0bcfd546f92b13b9ac35e43cf3ade57))


### Bug Fixes

* drop UPX compression, packed binaries segfault (upx/upx[#18902](https://github.com/home-operations/echo/issues/18902)) ([#92](https://github.com/home-operations/echo/issues/92)) ([d7fd6ef](https://github.com/home-operations/echo/commit/d7fd6ef6318bf3d5cf999998bdcf2d667dee07ae))


### Miscellaneous Chores

* **github-action:** update action docker/github-builder (v1.16.0 → v1.17.0) ([#90](https://github.com/home-operations/echo/issues/90)) ([5fd0eaf](https://github.com/home-operations/echo/commit/5fd0eaf50b16af86a995793f107b043556a78e76))
* **github-action:** update action docker/setup-buildx-action (v4.2.0 → v4.3.0) ([#87](https://github.com/home-operations/echo/issues/87)) ([bc39b6d](https://github.com/home-operations/echo/commit/bc39b6dc5a938ac59b4c545d0e12d47134070bdd))
* **mise:** update mise tools ([#89](https://github.com/home-operations/echo/issues/89)) ([9861ad2](https://github.com/home-operations/echo/commit/9861ad210bb9d8a1dd456c8787d4d7ac9dbc466d))
* **mise:** update tool oxfmt (0.63.0 → 0.64.0) ([#85](https://github.com/home-operations/echo/issues/85)) ([818fed8](https://github.com/home-operations/echo/commit/818fed87625acae1669ce9c57ad6cfa0d834d047))
* **mise:** update tool yq (4.53.3 → 4.53.4) ([#86](https://github.com/home-operations/echo/issues/86)) ([0f1eb0a](https://github.com/home-operations/echo/commit/0f1eb0adc80dcc457da92002fdc568dbf75fe571))

## [0.2.3](https://github.com/home-operations/echo/compare/0.2.2...0.2.3) (2026-08-21)


### Bug Fixes

* **chart:** keep example comments out of unrelated schema descriptions ([#83](https://github.com/home-operations/echo/issues/83)) ([6ce9ab2](https://github.com/home-operations/echo/commit/6ce9ab2dd22f867a671a58244d599c17e51ecc1a))
* **ci:** fail the merge gate on cancelled jobs, and key the lint cache on the toolchain ([#58](https://github.com/home-operations/echo/issues/58)) ([b4afcdd](https://github.com/home-operations/echo/commit/b4afcdd065ab0eb101a068f22e8ee9b9e205b6ca))
* **go:** update module go (1.26.4 → 1.26.5) ([#70](https://github.com/home-operations/echo/issues/70)) ([8661ad5](https://github.com/home-operations/echo/commit/8661ad5dd3a64d173de75140c674056aa53808e4))
* **go:** update to go 1.27.0 ([#84](https://github.com/home-operations/echo/issues/84)) ([f9ba0a6](https://github.com/home-operations/echo/commit/f9ba0a6e5cf9b39a491e12071a32bc4ca819d7ad))


### Documentation

* add AGENTS.md with Go conventions ([#62](https://github.com/home-operations/echo/issues/62)) ([b218df4](https://github.com/home-operations/echo/commit/b218df464d345f43130bb1520016a5fc90b51026))
* make AGENTS.md a generic, drift-resistant template ([#64](https://github.com/home-operations/echo/issues/64)) ([28d45d9](https://github.com/home-operations/echo/commit/28d45d9e2846088dfb4ab8505451733b3706aa56))


### Build System

* **mise:** add actionlint and refresh the lockfile ([#50](https://github.com/home-operations/echo/issues/50)) ([beda1ff](https://github.com/home-operations/echo/commit/beda1fff5978cde643a56ae1e3fefa84a84a1f6f))


### Continuous Integration

* gate pull requests on a single Build Success check ([#49](https://github.com/home-operations/echo/issues/49)) ([8c394eb](https://github.com/home-operations/echo/commit/8c394eb7e9fa8e6c242900d08ecc3f6355976e5e))
* **github-action:** Update action actions/stale (v10.4.0 → v11.0.0) ([#59](https://github.com/home-operations/echo/issues/59)) ([6255ec0](https://github.com/home-operations/echo/commit/6255ec06b1634f6023c623a876bdb818b57b7505))
* **github-action:** Update action docker/github-builder (v1.14.0 → v1.15.0) ([#57](https://github.com/home-operations/echo/issues/57)) ([25c7b5b](https://github.com/home-operations/echo/commit/25c7b5b0792a2e58c88937555ab586074b55787f))
* **github-action:** Update action docker/github-builder (v1.15.0 → v1.16.0) ([#73](https://github.com/home-operations/echo/issues/73)) ([6fc568c](https://github.com/home-operations/echo/commit/6fc568cbbcc68075cb1b8c0387174d5ba21347fe))
* **github-action:** Update action docker/login-action (v4.5.1 → v4.5.2) ([#60](https://github.com/home-operations/echo/issues/60)) ([85c0d4d](https://github.com/home-operations/echo/commit/85c0d4d6fab32cea1c10f3e79ae48f7799934918))
* **github-action:** Update action docker/login-action (v4.5.2 → v4.6.0) ([#63](https://github.com/home-operations/echo/issues/63)) ([5cf5338](https://github.com/home-operations/echo/commit/5cf53380d775342afef7cd903240ee85513f0ecf))
* **github-action:** Update action home-operations/.github/actions/workflow-lint (v1.0.2 → v1.0.3) ([#69](https://github.com/home-operations/echo/issues/69)) ([42bac11](https://github.com/home-operations/echo/commit/42bac118c36f2f9080e0b65329c73456d65d5d5b))
* **github-action:** Update action jdx/mise-action (v4.2.1 → v4.2.2) ([#52](https://github.com/home-operations/echo/issues/52)) ([c9298e0](https://github.com/home-operations/echo/commit/c9298e094cc35a86b339951349818d652461f011))
* **github-action:** Update action jdx/mise-action (v4.2.3 → v4.2.4) ([#71](https://github.com/home-operations/echo/issues/71)) ([5283840](https://github.com/home-operations/echo/commit/5283840d16ab0125233f00f65a946cc8652a7109))
* **github-action:** Update github-actions ([#53](https://github.com/home-operations/echo/issues/53)) ([d6334ce](https://github.com/home-operations/echo/commit/d6334ceea17efb1c7f31a619ad5be6dcb6902a22))
* **github-action:** update workflow-lint action (1.0.0 → v1.0.2) ([#66](https://github.com/home-operations/echo/issues/66)) ([967c73a](https://github.com/home-operations/echo/commit/967c73a08954fc32cc46fe03620efea0c598660f))
* lint workflows with the shared composite action ([#51](https://github.com/home-operations/echo/issues/51)) ([c668830](https://github.com/home-operations/echo/commit/c6688306f1603cce30a4783d9db6f3f5fdaf8a6a))
* skip release-please version-bump PRs in checks ([#48](https://github.com/home-operations/echo/issues/48)) ([2de44cc](https://github.com/home-operations/echo/commit/2de44ccad75994d8c94ce69a55979913ca469b32))
* wire govulncheck into mise and CI ([#68](https://github.com/home-operations/echo/issues/68)) ([2eb630c](https://github.com/home-operations/echo/commit/2eb630cd2586bebec5694c61ea3f88426c7413e0))


### Miscellaneous Chores

* **github-action:** update action jdx/mise-action (v4.2.4 → v4.2.5) ([#78](https://github.com/home-operations/echo/issues/78)) ([d4e845d](https://github.com/home-operations/echo/commit/d4e845d6d5c6f06bca14ef24f1eaf16a47526f1a))
* **go:** pin go directive to 1.26.0 ([#79](https://github.com/home-operations/echo/issues/79)) ([88e2148](https://github.com/home-operations/echo/commit/88e2148d7ee85fc7eebac07672055a07ea38ea46))
* **mise:** prune lockfile to used platforms ([#67](https://github.com/home-operations/echo/issues/67)) ([32591e5](https://github.com/home-operations/echo/commit/32591e54149ec5a53b5a52217beae7fdac925e7a))
* **mise:** Update tool cosign (3.1.2 → 3.1.3) ([#74](https://github.com/home-operations/echo/issues/74)) ([5edab8a](https://github.com/home-operations/echo/commit/5edab8a17fc4f8ff8b698154f642066052eb11b3))
* **mise:** update tool go (1.26.5 → 1.26.6) ([#82](https://github.com/home-operations/echo/issues/82)) ([9d4a187](https://github.com/home-operations/echo/commit/9d4a187dc6ca20350e9685f62032031552f2cdb3))
* **mise:** update tool go:golang.org/x/vuln/cmd/govulncheck (1.6.0 → v1.7.0) ([#77](https://github.com/home-operations/echo/issues/77)) ([731f12d](https://github.com/home-operations/echo/commit/731f12d00660943587dc70a6b39a98e2cc05fed3))
* **mise:** update tool helm (4.2.3 → 4.2.4) ([#81](https://github.com/home-operations/echo/issues/81)) ([32b85b4](https://github.com/home-operations/echo/commit/32b85b4b1cc43c2d59688e1e41709ef1e7432d4c))
* **mise:** Update tool oxfmt (0.60.0 → 0.61.0) ([#54](https://github.com/home-operations/echo/issues/54)) ([d40cd22](https://github.com/home-operations/echo/commit/d40cd22d1c959cdb0657aa1fcb0926f3c2279be1))
* **mise:** Update tool oxfmt (0.61.0 → 0.62.0) ([#72](https://github.com/home-operations/echo/issues/72)) ([5b7a778](https://github.com/home-operations/echo/commit/5b7a778707fdd6b9d262a0aeabd76f4cf7d927e4))
* **mise:** Update tool oxfmt (0.62.0 → 0.63.0) ([#75](https://github.com/home-operations/echo/issues/75)) ([7114dc7](https://github.com/home-operations/echo/commit/7114dc73d6ba787100d638ee144ad2df456a45a5))
* **mise:** Update tool zizmor (1.28.0 → 1.29.0) ([#65](https://github.com/home-operations/echo/issues/65)) ([4ad14aa](https://github.com/home-operations/echo/commit/4ad14aa759df077a7f22d5157002b7bc7dcc2d33))
* **release-please:** standardize the release pull request title pattern ([#61](https://github.com/home-operations/echo/issues/61)) ([d13101b](https://github.com/home-operations/echo/commit/d13101b3ea4b4123189da0e4bef6fca5e64b74c3))
* standardize release-please changelog sections ([#56](https://github.com/home-operations/echo/issues/56)) ([007ec54](https://github.com/home-operations/echo/commit/007ec54cc6ed20151d024c8af90d043f06cf2b9a))

## [0.2.2](https://github.com/home-operations/echo/compare/0.2.1...0.2.2) (2026-07-24)


### Features

* **deps:** update module github.com/prometheus/client_golang (v1.23.2 → v1.24.0) ([#41](https://github.com/home-operations/echo/issues/41)) ([a26d502](https://github.com/home-operations/echo/commit/a26d502719e30a218041f4fe6c1f90db81d7d868))
* **deps:** update module golang.org/x/sync (v0.21.0 → v0.22.0) ([#34](https://github.com/home-operations/echo/issues/34)) ([c04c282](https://github.com/home-operations/echo/commit/c04c28296cca3e86322f281a30cdd27470bb77b9))


### Bug Fixes

* **deps:** update module github.com/prometheus/client_golang (v1.24.0 → v1.24.1) ([#45](https://github.com/home-operations/echo/issues/45)) ([495cc58](https://github.com/home-operations/echo/commit/495cc58cfe6dd65a4c648fb129067f9ea91715e3))
* **helm:** stamp Chart.yaml version on release ([#47](https://github.com/home-operations/echo/issues/47)) ([bbb7458](https://github.com/home-operations/echo/commit/bbb745854a443f718a6b7d64a02c05a98bc835e4))


### Styles

* indent markdown at 2 to match embedded yaml ([#42](https://github.com/home-operations/echo/issues/42)) ([71318c2](https://github.com/home-operations/echo/commit/71318c27f92677821c96d80173c5ba7161dfedf0))


### Miscellaneous Chores

* **github-release:** Update release helm-unittest/helm-unittest (v1.1.1 → v1.1.2) ([#46](https://github.com/home-operations/echo/issues/46)) ([ce2033e](https://github.com/home-operations/echo/commit/ce2033e12406601170e8b1e0f45f1df6435f61a7))
* **mise:** Update tool cosign (3.1.1 → 3.1.2) ([#40](https://github.com/home-operations/echo/issues/40)) ([0f0c7a6](https://github.com/home-operations/echo/commit/0f0c7a6f0538e20e554f9f7647a63095012363b7))
* **mise:** Update tool go (1.26.4 → 1.26.5) ([#35](https://github.com/home-operations/echo/issues/35)) ([a31848d](https://github.com/home-operations/echo/commit/a31848d80523c7ea6a84197d4033dc659e223c40))
* **mise:** Update tool helm (4.2.2 → 4.2.3) ([#36](https://github.com/home-operations/echo/issues/36)) ([ff36c16](https://github.com/home-operations/echo/commit/ff36c162ac1f62c230f2509baa0f963747e2a25b))
* **mise:** Update tool lefthook (2.1.9 → 2.1.10) ([#33](https://github.com/home-operations/echo/issues/33)) ([a2b1dda](https://github.com/home-operations/echo/commit/a2b1dda9a217e09d54eaca6353d07eb7cb4affcc))
* **mise:** Update tool oxfmt (0.57.0 → 0.58.0) ([#31](https://github.com/home-operations/echo/issues/31)) ([193a734](https://github.com/home-operations/echo/commit/193a734c1e9fb1afaa0a65ee619d8bb50dcd7c5c))
* **mise:** Update tool oxfmt (0.58.0 → 0.59.0) ([#37](https://github.com/home-operations/echo/issues/37)) ([ce34281](https://github.com/home-operations/echo/commit/ce342816d23581d13aaddae55ce326ab55eb5cb7))
* **mise:** Update tool oxfmt (0.59.0 → 0.60.0) ([#44](https://github.com/home-operations/echo/issues/44)) ([15b9b71](https://github.com/home-operations/echo/commit/15b9b711b6ff490b691192a9eef8cb0cbfe5266a))
* **mise:** Update tool zizmor (1.26.1 → 1.27.0) ([#38](https://github.com/home-operations/echo/issues/38)) ([872f91b](https://github.com/home-operations/echo/commit/872f91b45fabbfacb739e4260c6150cecea9453f))
* **mise:** Update tool zizmor (1.27.0 → 1.28.0) ([#43](https://github.com/home-operations/echo/issues/43)) ([7ede577](https://github.com/home-operations/echo/commit/7ede577f6c9409915816148a07c18344869be7f3))

## [0.2.1](https://github.com/home-operations/echo/compare/0.2.0...0.2.1) (2026-07-04)


### Bug Fixes

* review findings — probe log spam, 1xx echo-code, Set-Cookie domain scoping, WS idle bound ([#29](https://github.com/home-operations/echo/issues/29)) ([699e4d1](https://github.com/home-operations/echo/commit/699e4d1f8c7f320b8ad248dbaddea7171c1b531c))

## [0.2.0](https://github.com/home-operations/echo/compare/0.1.3...0.2.0) (2026-07-04)


### ⚠ BREAKING CHANGES

* serve health on the main port; metrics port becomes fully optional ([#28](https://github.com/home-operations/echo/issues/28))

### Features

* serve health on the main port; metrics port becomes fully optional ([#28](https://github.com/home-operations/echo/issues/28)) ([d439355](https://github.com/home-operations/echo/commit/d43935597061bb2992814b6941bc0e224b6255b5))


### Miscellaneous Chores

* **mise:** Update tool oxfmt (0.56.0 → 0.57.0) ([#27](https://github.com/home-operations/echo/issues/27)) ([50211ba](https://github.com/home-operations/echo/commit/50211ba46f7c5a1c47e3dfb8601279f7b66806f2))
* **renovate:** inherit shared toolchain + chart-docs presets ([#24](https://github.com/home-operations/echo/issues/24)) ([4577ea0](https://github.com/home-operations/echo/commit/4577ea0a08a06899898e3b8df294c450495671b7))

## [0.1.3](https://github.com/home-operations/echo/compare/0.1.2...0.1.3) (2026-06-24)


### Features

* caller-controlled response shaping and pretty-print ([#23](https://github.com/home-operations/echo/issues/23)) ([8507eb7](https://github.com/home-operations/echo/commit/8507eb72290282fad423f19dc7f4d4654344fce3))
* **container:** update image mirror.gcr.io/curlimages/curl (8.20.0 → 8.21.0) ([#22](https://github.com/home-operations/echo/issues/22)) ([3bbc295](https://github.com/home-operations/echo/commit/3bbc295555ed38b7929ed6854b8edfe6ae718c73))


### Miscellaneous Chores

* **mise:** Update tool oxfmt (0.55.0 → 0.56.0) ([#20](https://github.com/home-operations/echo/issues/20)) ([231f094](https://github.com/home-operations/echo/commit/231f09430ce2f4c017c522522c0af459085260b6))
* **mise:** Update tool zizmor (1.25.2 → 1.26.1) ([#18](https://github.com/home-operations/echo/issues/18)) ([e4ebc1a](https://github.com/home-operations/echo/commit/e4ebc1a6ea6f86bc231dde4a49b921707bc18829))
* update Renovate configuration for Go toolchain ([71012e8](https://github.com/home-operations/echo/commit/71012e80787583e628fe25c2a01a97dd2dc70d54))

## [0.1.2](https://github.com/home-operations/echo/compare/0.1.1...0.1.2) (2026-06-18)


### Features

* serve metrics and health probes on 8081 ([#17](https://github.com/home-operations/echo/issues/17)) ([40712fd](https://github.com/home-operations/echo/commit/40712fde1866e5f15bdb753a934fff4315ad9eac))


### Miscellaneous Chores

* **mise:** update tool helm (4.2.1 → 4.2.2) ([#14](https://github.com/home-operations/echo/issues/14)) ([c4b8cbd](https://github.com/home-operations/echo/commit/c4b8cbdcf072c065e87df1ba188b96d3e0a3411b))

## [0.1.1](https://github.com/home-operations/echo/compare/0.1.0...0.1.1) (2026-06-16)


### Features

* **server:** log healthz/ping/metrics requests at debug level ([#12](https://github.com/home-operations/echo/issues/12)) ([b5e862a](https://github.com/home-operations/echo/commit/b5e862a4b700d228e2e1e335fd82bf471a65c1da))


### Bug Fixes

* **deps:** update module github.com/coder/websocket (v1.8.14 → v1.8.15) ([#7](https://github.com/home-operations/echo/issues/7)) ([e87d80c](https://github.com/home-operations/echo/commit/e87d80c46b2965fb603354e5dfaa4aac81293374))


### Miscellaneous Chores

* **mise:** update tool oxfmt (0.54.0 → 0.55.0) ([#11](https://github.com/home-operations/echo/issues/11)) ([242512e](https://github.com/home-operations/echo/commit/242512ed8e6bffadbb32280efcec0d5497e63675))


### Code Refactoring

* **echo:** use strings.Cut in isJSON ([#13](https://github.com/home-operations/echo/issues/13)) ([8ef7c2d](https://github.com/home-operations/echo/commit/8ef7c2d3c6c6d9d6889e9e03d86959015f7f14e8))

## 0.1.0 (2026-06-15)


### Features

* **container:** update image mirror.gcr.io/curlimages/curl (8.11.1 → 8.20.0) ([#6](https://github.com/home-operations/echo/issues/6)) ([3cb0647](https://github.com/home-operations/echo/commit/3cb06472c22029f89242923ede1705e132888502))
* echo request server with an OCI Helm chart ([b943f86](https://github.com/home-operations/echo/commit/b943f86f28ab134a2b44a57f270737a3d02642ea))


### Bug Fixes

* **chart:** render ECHO_MAX_BODY_BYTES as an integer, not scientific notation ([5199c00](https://github.com/home-operations/echo/commit/5199c001d75ddd23c95ec3ab4ef6dc51c5c9992d))


### Miscellaneous Chores

* Remove failure diagnostics step from e2e ([a416a50](https://github.com/home-operations/echo/commit/a416a50d0575b57e3eb22551642ec172b9de6401))
