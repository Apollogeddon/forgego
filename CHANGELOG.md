# Changelog

## [2.1.3](https://github.com/Apollogeddon/forgego/compare/v2.1.2...v2.1.3) (2026-12-17)


### Bug Fixes

* **ci:** upload the pages artifact a job before deploy, so deploy-pages finds it listed ([8f4e4fd](https://github.com/Apollogeddon/forgego/commit/8f4e4fd5f640043ae52b43db5f9ac09178c927f1))
* **ci:** upload the pages artifact a job before deploy, so deploy-pages finds it listed ([332462c](https://github.com/Apollogeddon/forgego/commit/332462cd656efa81a2283a83ee324f5383030d42))
* **deps:** bump the dependencies group with 2 updates ([#88](https://github.com/Apollogeddon/forgego/issues/88)) ([508876f](https://github.com/Apollogeddon/forgego/commit/508876f80b56ef15fb09ac21ddd9aab65f78fc75))

## [2.1.2](https://github.com/Apollogeddon/forgego/compare/v2.1.1...v2.1.2) (2026-11-26)


### Bug Fixes

* **ci:** fail a pull request only on the osv findings and called vulnerabilities it adds ([d3795f2](https://github.com/Apollogeddon/forgego/commit/d3795f2be21e01916d03bface75f896bbc9178f0))
* **ci:** open patch's pull request with the release app's token when one is set, so its checks run ([ca64d7e](https://github.com/Apollogeddon/forgego/commit/ca64d7e67e131975f43c4b09f90dac2c3363b992))
* **deps:** bump the dependencies group with 2 updates ([#70](https://github.com/Apollogeddon/forgego/issues/70)) ([9affd26](https://github.com/Apollogeddon/forgego/commit/9affd2617017cf4e1ba0b53875ec2d438493de34))
* **deps:** bump the go_modules group across 3 directories with 2 updates ([#75](https://github.com/Apollogeddon/forgego/issues/75)) ([b04cc0d](https://github.com/Apollogeddon/forgego/commit/b04cc0dcf22343b89cb499948bad2423b785476d))
* **project:** strip a token from the git remote's userinfo, so init never prints it in an error ([f188ccc](https://github.com/Apollogeddon/forgego/commit/f188ccc88f5fafa81dc257a50c23285ba03a1d4a))
* **tools:** run go generate and sync for the go.opentelemetry.io/otel 1.47.0 bump in hugo and task ([1a07e0f](https://github.com/Apollogeddon/forgego/commit/1a07e0fd29807e60af6e92d1371f4b0529564ebe))
* unblock auto-patching, stop leaking remote tokens, and land the otel tool bumps ([755ac9d](https://github.com/Apollogeddon/forgego/commit/755ac9dde6be890105d7904a427602627046940f))

## [2.1.1](https://github.com/Apollogeddon/forgego/compare/v2.1.0...v2.1.1) (2026-11-02)


### Bug Fixes

* **ci:** set up the latest patch of go.mod's Go release, so a Go security fix reaches CI unasked ([03191bd](https://github.com/Apollogeddon/forgego/commit/03191bdda97ae740d1e8f3f1634e489dceb9a14a))
* **deps:** bump go.yaml.in/yaml/v3 ([#64](https://github.com/Apollogeddon/forgego/issues/64)) ([9a37ac9](https://github.com/Apollogeddon/forgego/commit/9a37ac9815eab34386ba0223031c2ee3b975b923))
* let Go and tool security fixes reach a project without waiting on forgego, as forgejs and forgepy do ([f1a235f](https://github.com/Apollogeddon/forgego/commit/f1a235fc3ab7015908ecb41a075b444f377d1351))
* **sync:** keep a tool pin the project raised, so a Dependabot security update to it isn't reverted ([895b623](https://github.com/Apollogeddon/forgego/commit/895b623bd327d424e7d85d0cb5140c1c61caecdb))
* **sync:** lower a pin forgego wrote, and leave the tools' indirect modules to security updates ([b82451c](https://github.com/Apollogeddon/forgego/commit/b82451c0544709b28afec1ca0438716ebb0edd1c))
* **sync:** lower a pin forgego wrote, telling it from one the project changed by a digest line ([16f8923](https://github.com/Apollogeddon/forgego/commit/16f892343d03776656151a0de07b0adae72281bf))
* **tools:** bump github.com/aws/aws-sdk-go-v2/internal/ini ([98648f6](https://github.com/Apollogeddon/forgego/commit/98648f6e789f7b0dd3bed888ecb2a1684eb215d2))
* **tools:** bump github.com/aws/aws-sdk-go-v2/internal/ini from 1.8.4 to 1.8.6 in /tools/hugo ([9b1ce79](https://github.com/Apollogeddon/forgego/commit/9b1ce79135b6ee9de11b756452643378f8cc3480))
* **tools:** bump github.com/go-openapi/swag/jsonname from 0.25.5 to 0.29.2 in /tools/hugo ([e91e480](https://github.com/Apollogeddon/forgego/commit/e91e480712927b690bc8120583b33be4107a2f8f))
* **tools:** bump github.com/go-openapi/swag/jsonname in /tools/hugo ([8166229](https://github.com/Apollogeddon/forgego/commit/81662292f5caf10d369a8a6d5d122eb2ce7511ab))
* **tools:** bump go-jose to v4.1.7 and x/net to v0.62.0, and let Dependabot bump indirect modules ([ca4fcbc](https://github.com/Apollogeddon/forgego/commit/ca4fcbcb63703a7c5a5332f5f5998805e333a1ae))
* **tools:** bump gopkg.in/ini.v1 from 1.67.0 to 1.67.3 in /tools/golangci-lint ([ec1551d](https://github.com/Apollogeddon/forgego/commit/ec1551da902ae162d7641473e7ac21f765a99a84))
* **tools:** bump gopkg.in/ini.v1 in /tools/golangci-lint ([bcd5c20](https://github.com/Apollogeddon/forgego/commit/bcd5c20a42c69fef9df3e88c51392602e4bc33ef))
* **tools:** run go generate and sync for the aws-sdk-go-v2/internal/ini bump in hugo ([4783df4](https://github.com/Apollogeddon/forgego/commit/4783df498bac3183ae43e7a27fccb77d32a35f75))
* **tools:** run go generate and sync for the go-openapi/swag/jsonname bump in hugo ([8f5ef24](https://github.com/Apollogeddon/forgego/commit/8f5ef24cb0889bf5635087e143b6f2022be941c4))
* **tools:** run go generate and sync for the gopkg.in/ini.v1 bump in golangci-lint ([f69a486](https://github.com/Apollogeddon/forgego/commit/f69a486f086cab91d67e145714c96e87aa01fdd2))

## [2.1.0](https://github.com/Apollogeddon/forgego/compare/v2.0.2...v2.1.0) (2026-10-23)


### Features

* **ci:** make the pipelines work on free private and public repositories, and harden them ([#59](https://github.com/Apollogeddon/forgego/issues/59)) ([1cb87ab](https://github.com/Apollogeddon/forgego/commit/1cb87abd37427ea00cbd6bc4113b726b19752ce0))


### Bug Fixes

* **ci:** scan (osv) on github's ubuntu-latest in private repositories, whose runs_on may not run it ([#60](https://github.com/Apollogeddon/forgego/issues/60)) ([628ccfb](https://github.com/Apollogeddon/forgego/commit/628ccfb3b3ddfca3db95221c67a0efbcd1972286))
* **deps:** bump golang.org/x/text ([#57](https://github.com/Apollogeddon/forgego/issues/57)) ([66d6f6d](https://github.com/Apollogeddon/forgego/commit/66d6f6d7657d2cdd0a4841b4c7b6bafb591cedba))

## [2.0.2](https://github.com/Apollogeddon/forgego/compare/v2.0.1...v2.0.2) (2026-10-16)


### Bug Fixes

* drop sync's migrations for v1.0 tool-pin paths and go run FORGEGO Taskfile vars ([#54](https://github.com/Apollogeddon/forgego/issues/54)) ([6504184](https://github.com/Apollogeddon/forgego/commit/65041845e0a5a98b7819083f4b6e265b451a8933))

## [2.0.1](https://github.com/Apollogeddon/forgego/compare/v2.0.0...v2.0.1) (2026-10-16)


### Bug Fixes

* use the /v2 module path so forgego v2 can be installed and pinned ([#52](https://github.com/Apollogeddon/forgego/issues/52)) ([99eb491](https://github.com/Apollogeddon/forgego/commit/99eb49107e918cf5183960a2a7c1c1809a539d55))

## [2.0.0](https://github.com/Apollogeddon/forgego/compare/v1.6.1...v2.0.0) (2026-10-16)


### ⚠ BREAKING CHANGES

* the old pipelines are gone; call the split pipelines from a root .index.yml.

### Features

* **ci:** run main's pipeline after a dependabot auto-merge, through a repository_dispatch ([#47](https://github.com/Apollogeddon/forgego/issues/47)) ([cb9376b](https://github.com/Apollogeddon/forgego/commit/cb9376b2aae4f8f93829599bee877a3aa6e15215))
* split the pipelines by role, with a root .index.yml and two-level job names ([#51](https://github.com/Apollogeddon/forgego/issues/51)) ([8445804](https://github.com/Apollogeddon/forgego/commit/84458040a72506d291d683f616b6c7670ded0d1a))


### Bug Fixes

* **deps:** bump golang.org/x/mod ([#46](https://github.com/Apollogeddon/forgego/issues/46)) ([d6c6c81](https://github.com/Apollogeddon/forgego/commit/d6c6c816fcac4cda3a50c0237e46733284a0c4e9))
* make each subdirectory a valid module path element and refuse a path that isn't valid ([#50](https://github.com/Apollogeddon/forgego/issues/50)) ([774868b](https://github.com/Apollogeddon/forgego/commit/774868b7c52c817a7c43fcb9f26a87c79432c078))
* review 4 findings (worktree module detection, GoReleaser pin, OSV gate, auto-merge author) ([#48](https://github.com/Apollogeddon/forgego/issues/48)) ([6667cbc](https://github.com/Apollogeddon/forgego/commit/6667cbc22f78534049759e8c5763035d1cfef802))

## [1.6.1](https://github.com/Apollogeddon/forgego/compare/v1.6.0...v1.6.1) (2026-10-11)


### Bug Fixes

* **website:** ship Hextra's search script so sites build offline, and move to download-artifact v8 ([720c550](https://github.com/Apollogeddon/forgego/commit/720c550f569f1d99c0be5f701faec4c3fc0dd09b))

## [1.6.0](https://github.com/Apollogeddon/forgego/compare/v1.5.0...v1.6.0) (2026-10-11)


### Features

* check a website's links and accessibility before it deploys ([#43](https://github.com/Apollogeddon/forgego/issues/43)) ([48ad78b](https://github.com/Apollogeddon/forgego/commit/48ad78bc27961d46c32e8fe920bf4cf76422f449))
* run tests and native builds on more than one operating system ([1461af3](https://github.com/Apollogeddon/forgego/commit/1461af332de56a244cfe7618c1ed570723bd6b87))
* run tests and native builds on more than one operating system ([a6fd15a](https://github.com/Apollogeddon/forgego/commit/a6fd15aed679de5ad1db8b4c2b1fdc7d0b18e08e))
* sign release checksums with GPG and let callers run the checks themselves ([#42](https://github.com/Apollogeddon/forgego/issues/42)) ([4967974](https://github.com/Apollogeddon/forgego/commit/496797477a42fd7c5f57b49ce19d096ae01fcde6))


### Bug Fixes

* leave the extra and native-build jobs' names to GitHub, which shows a skipped one plainly ([41cd292](https://github.com/Apollogeddon/forgego/commit/41cd292437c1c0ee1d42b116a69dac30f980cb75))
* leave the extra and native-build jobs' names to GitHub, which shows a skipped one plainly ([7358ccc](https://github.com/Apollogeddon/forgego/commit/7358ccc59bf0bf2900598f74448b571807efbee8))
* tidy forgego's pin in its own directory ([c8184dc](https://github.com/Apollogeddon/forgego/commit/c8184dcc43eeb0484a34318321918870d0effc35))
* tidy forgego's pin in its own directory ([10a72e2](https://github.com/Apollogeddon/forgego/commit/10a72e254666249345833ef2b82fea2c3026cad2))

## [1.5.0](https://github.com/Apollogeddon/forgego/compare/v1.4.0...v1.5.0) (2026-10-10)


### Features

* pin forgego in .forgego/forgego/go.mod so Dependabot proposes each release ([#36](https://github.com/Apollogeddon/forgego/issues/36)) ([10cf252](https://github.com/Apollogeddon/forgego/commit/10cf2524e567ba23128a734c6ed129b10c0111e2))

## [1.4.0](https://github.com/Apollogeddon/forgego/compare/v1.3.0...v1.4.0) (2026-10-10)


### Features

* **ci:** fall back to Go 1.27 without a go.mod, and leave the version to go.mod ([28f830e](https://github.com/Apollogeddon/forgego/commit/28f830e5a6b9f6033deb3417484face998d29261))
* **ci:** fall back to Go 1.27 without a go.mod, and leave the version to go.mod ([4477ef9](https://github.com/Apollogeddon/forgego/commit/4477ef992e29e52578bbc984d7ba28e1d1ecf3eb))

## [1.3.0](https://github.com/Apollogeddon/forgego/compare/v1.2.0...v1.3.0) (2026-10-10)


### Features

* **ci:** request a review on Dependabot's and release-please's pull requests ([9ea4986](https://github.com/Apollogeddon/forgego/commit/9ea498640b316b0beadbc3f657511c92edcb9c2a))
* **ci:** request a review on Dependabot's and release-please's pull requests ([ceda08b](https://github.com/Apollogeddon/forgego/commit/ceda08bcddf0d433c80d770fb95c5111a316cb61))

## [1.2.0](https://github.com/Apollogeddon/forgego/compare/v1.1.1...v1.2.0) (2026-10-10)


### Features

* write repo files on init, and merge Dependabot PRs where auto-merge isn't offered ([#29](https://github.com/Apollogeddon/forgego/issues/29)) ([fd8f756](https://github.com/Apollogeddon/forgego/commit/fd8f756f1b422687508cddac301c76c192707aa5))

## [1.1.1](https://github.com/Apollogeddon/forgego/compare/v1.1.0...v1.1.1) (2026-10-10)


### Bug Fixes

* **ci:** merge Dependabot PRs to branches without protection rules ([53b1183](https://github.com/Apollogeddon/forgego/commit/53b11835ec4b15a7b0666b617d04a1f57dfe2020))
* **ci:** merge Dependabot PRs to branches without protection rules ([840fe2e](https://github.com/Apollogeddon/forgego/commit/840fe2ee63a754376dcb03c8fa9042783b452680))

## [1.1.0](https://github.com/Apollogeddon/forgego/compare/v1.0.6...v1.1.0) (2026-10-09)


### Features

* **ci:** add a system_packages input for cgo projects ([7aae37e](https://github.com/Apollogeddon/forgego/commit/7aae37e2d0a52c056a2e3cb3eddc702c7a950eb2))
* **ci:** add a system_packages input for cgo projects ([2e0ca19](https://github.com/Apollogeddon/forgego/commit/2e0ca19d5489e67b854916da623a5ee94e55ce14))

## [1.0.6](https://github.com/Apollogeddon/forgego/compare/v1.0.5...v1.0.6) (2026-10-09)


### Bug Fixes

* **ci:** keep counting releases_created for a root package, where release_created can be unset ([68ea434](https://github.com/Apollogeddon/forgego/commit/68ea434b243c14e1b81769475fc1f0acd923f088))
* **ci:** use working_directory in version.yml ([99cb192](https://github.com/Apollogeddon/forgego/commit/99cb19261b5969e66ccf36751a97b872b889915f))

## [1.0.5](https://github.com/Apollogeddon/forgego/compare/v1.0.4...v1.0.5) (2026-10-08)


### Bug Fixes

* **ci:** leave Dependabot's GitHub Actions updates for a person to merge ([e1ac352](https://github.com/Apollogeddon/forgego/commit/e1ac352bc01943019d1e413f88cf51e2b0ceb33f))

## [1.0.4](https://github.com/Apollogeddon/forgego/compare/v1.0.3...v1.0.4) (2026-10-08)


### Bug Fixes

* **deps:** upgrade gotestsum's x/mod and x/text past known vulnerabilities ([da702eb](https://github.com/Apollogeddon/forgego/commit/da702eb765990ae33fcd6cca1f2814a4281f8c19))

## [1.0.3](https://github.com/Apollogeddon/forgego/compare/v1.0.2...v1.0.3) (2026-10-08)


### Bug Fixes

* auto-merge a Dependabot PR that only waits on checks nobody requires ([4fc82b3](https://github.com/Apollogeddon/forgego/commit/4fc82b34f63ec7dcbb186403b09d9f30e5f60743))

## [1.0.2](https://github.com/Apollogeddon/forgego/compare/v1.0.1...v1.0.2) (2026-10-08)


### Bug Fixes

* auto-merge Dependabot PRs through the API, so a runner needs no gh CLI ([d68b82b](https://github.com/Apollogeddon/forgego/commit/d68b82b975a632cdf21115274163dd045680f58c))

## [1.0.1](https://github.com/Apollogeddon/forgego/compare/v1.0.0...v1.0.1) (2026-10-08)


### Bug Fixes

* release a backend as a draft, so GoReleaser can attach its binaries ([862a0fd](https://github.com/Apollogeddon/forgego/commit/862a0fd202f74ed89e2dc87054c7ed5e4d81fb7e))

## 1.0.0 (2026-10-08)


### Features

* a type task, and run_tests and auto_patch inputs on website.yml ([25705a7](https://github.com/Apollogeddon/forgego/commit/25705a7c1771c56b2efba42c32d038cf353b30f9))
* give a project on an older Go a toolchain its tools can run on ([61af1b9](https://github.com/Apollogeddon/forgego/commit/61af1b9000a3d983ff7545d5ee8012469d418dba))
* name a module inside a repository by its subdirectory, and take a global -C ([50e4d89](https://github.com/Apollogeddon/forgego/commit/50e4d89c8cd74ce55678ebf7eec97fc22ffaa718))
* reusable workflows for services, libraries, websites and images ([e1ece77](https://github.com/Apollogeddon/forgego/commit/e1ece77119240e69278d844d92f2ea943cfaffd2))
* scaffold backend, library and website projects with forgego init ([81c8f1d](https://github.com/Apollogeddon/forgego/commit/81c8f1d5f58974a38349a9eaf9a9d322e890b562))
* scaffold Go projects with forgego init ([eadc721](https://github.com/Apollogeddon/forgego/commit/eadc7213e7afcfdefafc48490bd6b02ee90172b4))


### Bug Fixes

* address the code review of the scaffolder ([62348b2](https://github.com/Apollogeddon/forgego/commit/62348b29a1eb5362e7f07da993b5a4bdb27df894))
* install a .deb without systemd, and refuse a v2+ library release Go can't fetch ([aef076c](https://github.com/Apollogeddon/forgego/commit/aef076ceca62552e967ca94c9cbf3f8132482b05))
* keep CI working for a project scaffolded with --no-linting ([b29799f](https://github.com/Apollogeddon/forgego/commit/b29799f55928d1651a2eabbf11eae8e5cf7b382d))
* pin each tool in .forgego/&lt;tool&gt;/go.mod so secret scanners skip its go.sum ([d290f25](https://github.com/Apollogeddon/forgego/commit/d290f25078b6e6d646556a793bcd37de2a603e41))
* run the git hooks through the pinned lefthook ([d8e178f](https://github.com/Apollogeddon/forgego/commit/d8e178f95be9ab9b5d0f416d8e71278d1d92f802))
* use gitleaks' [allowlist] table, which the 8.24 in gitleaks-action reads ([bce5407](https://github.com/Apollogeddon/forgego/commit/bce54075b6c7b4ff2cadd7887015c7423dca883d))
