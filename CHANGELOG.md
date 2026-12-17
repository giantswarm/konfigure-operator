# Chaqngelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Update github.com/prometheus/client_golang to v1.25.0 (giantswarm/konfigure-operator#126)

## [1.4.0] - 2026-11-25

### Security

- Only reconcile Konfigurations in the privileged namespaces, set with the new `--privileged-namespaces` flag and `privilegedNamespaces` Helm value (default `giantswarm,flux-giantswarm`). Konfigurations in other namespaces are refused with reason `NamespaceNotAllowed` on their `Ready` condition and do not get the operator's finalizer. ConfigMaps and Secrets they rendered earlier are left in place. The operator exits at startup on an invalid privileged namespace. See [docs/privileged-namespaces.md](docs/privileged-namespaces.md).
- Validate the GitRepository and KonfigurationSchema references and the destination namespace as DNS-1123 names, in the operator for every Konfiguration (reason `InvalidReference`) and in the CRD in `config/crd/bases`. On Kubernetes before 1.30, delete existing Konfigurations with invalid values before upgrading the CRD; see the Upgrading section of the docs.

### Changed

- Add the `io.giantswarm.application.audience` and `io.giantswarm.application.managed` annotations and `keywords` to `Chart.yaml`, as the chart metadata standard requires.
- Make pre-commit pass with `golangci-lint` 2.15.0: exclude `goconst` from test files, name the shared metric labels as constants, and requeue after adding the finalizer with `RequeueAfter` instead of the deprecated `Requeue` (SA1019).

### Fixed

- Fix ARM64 images.

## [1.3.0] - 2026-10-20

### Added

- Added the `reconcile.giantswarm.io/requestedAt` annotation: changing its value triggers an immediate reconcile, and the handled value is reported in `status.lastHandledReconcileAt`.

## [1.2.2] - 2026-07-08

### Added

- Added `--schema-fetch-timeout` to make the `KonfigurationSchema` fetches using `.spec.raw.remote.url` configurable.
  Defaults to `30s`.
- Added `--schema-fetch-idle-conn-timeout` to make the `KonfigurationSchema` fetches using `.spec.raw.remote.url`
  configurable. Defaults to `30s`.
- Added `extraArgs` to Helm values to allow passing additional arguments to the controller. Defaults to `[]`.
- Added error logging to the schema fetching client on non 200 responses.

## [1.2.2-rc.2] - 2026-07-07

### Added

- Added `--schema-fetch-timeout` to make the `KonfigurationSchema` fetches using `.spec.raw.remote.url` configurable.
  Defaults to `30s`.
- Added `--schema-fetch-idle-conn-timeout` to make the `KonfigurationSchema` fetches using `.spec.raw.remote.url`
  configurable. Defaults to `30s`.
- Added `extraArgs` to Helm values to allow passing additional arguments to the controller. Defaults to `[]`.

## [1.2.2-rc.1] - 2026-07-03

### Added

- Added timeout of 10s and idle connection timeout as 10s to the HTTP client fetching the konfiguration schema.
- Added error logging to the schema fetching client on non 200 responses.

### Removed

- Removed `helm.sh/chart` label from common labels.

## [1.2.1] - 2026-04-29

### Changed

- Update Architect Orb.

## [1.2.0] - 2026-04-28

### Added

- Remote schema validation after downloading.

## [1.1.0] - 2026-01-20

### Changed

- Switch to using `.Chart.AppVersion` instead of `.Chart.Version`.

## [1.0.2] - 2026-01-16

### Changed

- Migrate Chart.yaml annotations to new format as per https://docs.giantswarm.io/reference/platform-api/chart-metadata/

## [1.0.1] - 2025-09-05

### Added

- Document `Konfiguration` and `KonfigurationSchema` CRDs.
- Add `docs/examples/crs` folder with examples for the above CRs. Used in [Giant Swarm CRD docs](https://docs.giantswarm.io/reference/platform-api/crd/).

## [1.0.0] - 2025-09-02

### Removed

- Remove `ManagementClusterConfiguration` CRD and it's control loop.
  -  Replaced with the Generalized Configuration System with `Konfiguration` and `KonfigurationSchema` CRDs.

### Changed

- Bump `konfigure` to `v2.0.0`.

## [0.9.0] - 2025-08-26

### Added

- Support Generalized Configuration System via new `Konfiguration` and `KonfigurationSchema` CRDs
  - Bump `konfigure` to `v1.2.0`

## [0.8.0] - 2025-07-22

### Removed

- Remove `.spec.sources.flux.service` object from MCC

## [0.7.0] - 2025-07-18

### Changed

- Bump `konfigure` to `v1.1.0`.
  - Align usage of `fluxupdater` module.

### Added

- Add deprecation warning to the description of `.spec.sources.flux.service` of `ManagementClusterConfiguration` CRD.

## [0.6.0] - 2025-06-27

### Added

- Add support for `configuration.giantswarm.io/reconcile` label on generated config maps and secrets. When set to `disabled`, the resource
  will not be regenerated on reconciliation loops of the `ManagementClusterConfiguration` CR. Other values or absence of the label will
  normally reconcile and regenerate the resources on each run. Skipped resources will be marked on the `ManagementClusterConfiguration` CR
  status under `.disabledReconciles` field.

## [0.5.1] - 2025-05-14

## [0.5.0] - 2025-04-30

### Added

- Add push releases to CAPx root collection repositories.

## [0.4.0] - 2025-04-30

### Changed

- Push to `control-plane-catalog` instead of `giantswarm`.

## [0.3.1] - 2025-04-24

### Fixed

- Fixed triggering reconciliation after adding finalizer to `ManagementClusterConfiguration` CRs.

## [0.3.0] - 2025-04-11

### Added

- Use a single `CiliumNetworkPolicy` to access Kubernetes API and allow traffic within the cluster.

### Removed

- Remove `NetworkPolicy` that only allowed access to the Flux `source-controller`. Replaced with above `CiliumNetworkPolicy`.

## [0.2.0] - 2025-04-11

### Added

- Support `.spec.reconciliation.suspend` on `ManagementClusterConfiguration` CRD.
- Support Helm chart value `.image.pullPolicy`, defaults to: `IfNotPresent`.

## [0.1.2] - 2025-03-28

### Fixed

- Fix map filtering logic used to respect external annotations and labels on generated resources.

## [0.1.1] - 2025-03-28

### Added

- Respect external labels on generated resources. An annotation or label is considered internal
  when it is prefixed with `configuration.giantswarm.io`. The state of internal annotations and labels is enforced
  on each reconciliation.

## [0.1.0] - 2025-03-12

### Added

- Initial implementation according to: https://github.com/giantswarm/rfc/pull/108

[Unreleased]: https://github.com/giantswarm/konfigure-operator/compare/v1.4.0...HEAD
[1.4.0]: https://github.com/giantswarm/konfigure-operator/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/giantswarm/konfigure-operator/compare/v1.2.2...v1.3.0
[1.2.2]: https://github.com/giantswarm/konfigure-operator/compare/v1.2.2-rc.2...v1.2.2
[1.2.2-rc.2]: https://github.com/giantswarm/konfigure-operator/compare/v1.2.2-rc.1...v1.2.2-rc.2
[1.2.2-rc.1]: https://github.com/giantswarm/konfigure-operator/compare/v1.2.1...v1.2.2-rc.1
[1.2.1]: https://github.com/giantswarm/konfigure-operator/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/giantswarm/konfigure-operator/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/giantswarm/konfigure-operator/compare/v1.0.2...v1.1.0
[1.0.2]: https://github.com/giantswarm/konfigure-operator/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/giantswarm/konfigure-operator/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/giantswarm/konfigure-operator/compare/v0.9.0...v1.0.0
[0.9.0]: https://github.com/giantswarm/konfigure-operator/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/giantswarm/konfigure-operator/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/giantswarm/konfigure-operator/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/giantswarm/konfigure-operator/compare/v0.5.1...v0.6.0
[0.5.1]: https://github.com/giantswarm/konfigure-operator/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/giantswarm/konfigure-operator/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/giantswarm/konfigure-operator/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/giantswarm/konfigure-operator/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/giantswarm/konfigure-operator/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/giantswarm/konfigure-operator/compare/v0.1.2...v0.2.0
[0.1.2]: https://github.com/giantswarm/konfigure-operator/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/giantswarm/konfigure-operator/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/giantswarm/konfigure-operator/compare/v0.1.0...v0.1.0
