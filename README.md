<p align="center"><img src="docs/presentation/images/banner-en.png" alt="HiTechCloud SSL Certificates for Blesta: Blesta packages backed by HiTechCloud SSL Certificates, ordered and renewed for you"></p>

# HiTechCloud SSL Certificates for Blesta

**English** · [Tiếng Việt](README.vi.md)

Blesta module `hitechcloud_ssl` for companies that resell HiTechCloud: Sectigo and other SSL certificates. The customer orders and pays in Blesta; the module orders the service on your [my.hitechcloud.vn](https://my.hitechcloud.vn) account through the public User API and pays it from your credit. Shared code comes from [hitechcloud-blesta-core](https://github.com/hitechcloudvn/hitechcloud-blesta-core) and is already inside the release zip.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/hitechcloud-blesta-ssl-en.pptx), [PDF](docs/presentation/hitechcloud-blesta-ssl-en.pdf)

<p align="center"><img src="docs/presentation/images/features-en.png" alt="What the Blesta module does: Order from addService; HiTechCloud tab; Renewal; Product import; Explicit suspension; Upgrade and cancel"></p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Service activated → Order sent → Credit payment → Certificate ordered"></p>

## Requirements

Blesta 5.x / 6.x, PHP 8.2+, a my.hitechcloud.vn account with a personal access token (`hbuat_…`) and enough account credit.

## Install

1. Download `hitechcloud-blesta-ssl-vX.Y.Z.zip` from [Releases](https://github.com/hitechcloudvn/hitechcloud-blesta-ssl/releases) and extract it into `components/modules/` (you get `components/modules/hitechcloud_ssl/` with its dependencies in `vendor/`).
2. Settings → Company → Modules → Available → install **HiTechCloud SSL Certificates**, then add an account: environment **OTE sandbox** first, token, *pay upstream invoices from account credit*.
3. On the module's manage page use **Import products** (markup, rounding, currency/rate); packages are created inactive; review and activate them. Or create a package by hand and pick the HiTechCloud product.

## Function mapping

| Blesta | HiTechCloud User API |
|---|---|
| Module row (account) | Environment (OTE / production), token (stored encrypted), pay with credit; the connection is tested with `GET /details` when saved |
| Package | HiTechCloud product (picked from the catalogue), optional config options JSON, suspension mode, cancellation mode |
| `addService` (use_module) | `POST /order/{id}` with the cycle of the package term, hostname and config options, then `POST /invoice/{id}/credit`. If the credit payment fails the upstream ids are kept (nothing is ordered twice), the admin sees an error message and a *Pay upstream invoice* button on the HiTechCloud tab. |
| `renewService` | `POST /service/{id}/renew` + credit payment; unpaid → error |
| `suspendService` / `unsuspendService` | Not available in the User API: the module **fails** the action unless the product is set to "local only" suspension (the upstream service then keeps running and is billed). |
| `cancelService` | `POST /service/{id}/cancel`, immediate (default) or at end of period |
| `uncancelService` | Not in the User API → error |
| `changeServicePackage` | `POST /service/{id}/upgrade` + credit payment |
| Service info, HiTechCloud tab | Upstream details |
| Import products | Module manage page: creates inactive packages with marked-up prices, one per HiTechCloud cycle (1/3/6 months, 1-5 years) |

## Limitations

- Operations the User API does not offer **fail with a clear error** instead of pretending to succeed.
- The upstream service is billed to your HiTechCloud account when it is created.
- On OTE, writes are simulated and some endpoints answer `501 ote_not_simulated`.

## Tested

This module was **not** run inside a real Blesta installation: Blesta is commercial software and no licence was available for testing. What was verified: the HiTechCloud calls it makes, run on OTE (27/12/2026, sandbox account): order of product 1698 + credit payment, details, renewal + credit payment, suspension per group, cancellation; the Blesta glue (module rows, package meta, addService/renew/suspend/cancel/change package, error handling) is covered by unit tests with Blesta stubbed and a mock HTTP handler, in CI. Please try it on a staging Blesta with the OTE environment first and report problems.

## License

MIT

## Project documents

[License](LICENSE) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md) · [Changelog](CHANGELOG.md)
