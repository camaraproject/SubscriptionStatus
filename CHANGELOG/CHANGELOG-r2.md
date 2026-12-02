# Changelog SubscriptionStatus

<!-- TOC:START -->
## Table of Contents
- [r2.2](#r22)
- [r2.1](#r21)
<!-- TOC:END -->

**Please be aware that the project will have frequent updates to the main branch. There are no compatibility guarantees associated with code in any branch, including main, until it has been released. For example, changes may be reverted before a release is published. For the best results, use the latest published release.**

The below sections record the changes for each API version in each release as follows:

* for an alpha release, the delta with respect to the previous release
* for the first release-candidate, all changes since the last public release
* for subsequent release-candidate(s), only the delta to the previous release-candidate
* for a public release, the consolidated changes since the previous public release

# r2.2

## Release Notes

This release candidate contains the definition and documentation of
* subscription-status 0.2.0-rc.2

The API definition(s) are based on
* Commonalities r4.4 (0.9.0)
* Identity and Consent Management r4.2 (0.5.0)

## subscription-status 0.2.0-rc.2

**subscription-status 0.2.0-rc.2 is a release-candidate version of this API.**

Changes documented below are compared to version 0.2.0-rc.1.

- API definition **with inline documentation**:
  - [View it on ReDoc](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/camaraproject/SubscriptionStatus/r2.2/code/API_definitions/subscription-status.yaml&nocors)
  - [View it on Swagger Editor](https://camaraproject.github.io/swagger-ui/?url=https://raw.githubusercontent.com/camaraproject/SubscriptionStatus/r2.2/code/API_definitions/subscription-status.yaml)
  - OpenAPI [YAML spec file](https://github.com/camaraproject/SubscriptionStatus/blob/r2.2/code/API_definitions/subscription-status.yaml)

### Breaking changes

* Added the `429 TOO_MANY_REQUESTS` error response to the API definition by referencing `TooManyRequests429` from Commonalities r4.4. API consumers must be prepared to receive and handle this new error response (e.g. on spike arrest or quota policy enforcement) by @chinaunicomyangfan in https://github.com/camaraproject/SubscriptionStatus/pull/51

### Added

* Added the `429 TOO_MANY_REQUESTS` error response to the API definition by referencing `TooManyRequests429` from Commonalities r4.4 by @chinaunicomyangfan in https://github.com/camaraproject/SubscriptionStatus/pull/51
* Extended the test plan to 18 scenarios: happy-path scenarios for each subscription state (all services active, Voice/SMS inbound suspended, Voice/SMS outbound suspended, data service suspended, data service throttled, and two services suspended at the same time), a scenario where the subject is identified by the access token, the common phoneNumber error scenarios from the Commonalities `C02` template, three separate 401 scenarios (no `Authorization` header, expired access token, invalid access token), scenarios for the 403, 429 and undeclared-property errors, and `Content-Type` / `x-correlator` response header assertions in every scenario by @chinaunicomyangfan in https://github.com/camaraproject/SubscriptionStatus/pull/51

### Changed

* Aligned the API definition with Commonalities r4.4: `x-camara-commonalities` updated to `0.9.0`, the mandatory `info.description` templates re-copied from `code/common/info-description-templates.yaml`, and the local `Generic400/401/403/404/422` responses replaced by references to the r4.4 catalogue responses (`BadRequest400`, `Unauthenticated401`, `PermissionDenied403`, `IdentifierNotFound404`, `PhoneNumberIdentifier422`); the local `components/responses` section and the unused `ErrorInfo` schema were removed. The API contract is unchanged by @chinaunicomyangfan in https://github.com/camaraproject/SubscriptionStatus/pull/51
* Improved the terminology for consistency with the other KYC APIs: "end user" instead of "user"/"subscriber", "mobile network operator" instead of "operator", "mobile subscription status" instead of "business subscription status", and "current mobile subscription status identified by a phone number" in the API description by @chinaunicomyangfan in https://github.com/camaraproject/SubscriptionStatus/pull/51

### Fixed

* Corrected the punctuation and spacing of the Customer Service Troubleshooting use case by @chinaunicomyangfan in https://github.com/camaraproject/SubscriptionStatus/pull/51

### Removed

* N/A

**Full Changelog**: https://github.com/camaraproject/SubscriptionStatus/compare/r2.1...r2.2

# r2.1

## Release Notes

This release candidate contains the definition and documentation of
* subscription-status 0.2.0-rc.1

The API definition(s) are based on
* Commonalities 0.8.0
* Identity and Consent Management 0.5.0

## subscription-status 0.2.0-rc.1

**subscription-status 0.2.0-rc.1 is a release-candidate version of this API.**

Changes documented below are compared to version 0.1.0.

- API definition **with inline documentation**:
  - [View it on ReDoc](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/camaraproject/SubscriptionStatus/r2.1/code/API_definitions/subscription-status.yaml&nocors)
  - [View it on Swagger Editor](https://camaraproject.github.io/swagger-ui/?url=https://raw.githubusercontent.com/camaraproject/SubscriptionStatus/r2.1/code/API_definitions/subscription-status.yaml)
  - OpenAPI [YAML spec file](https://github.com/camaraproject/SubscriptionStatus/blob/r2.1/code/API_definitions/subscription-status.yaml)

### Breaking changes

* Renamed the endpoint path from `/retrive-subscription-status` to `/retrieve-subscription-status`, including the corresponding OAuth2 scope `subscription-status:retrieve-subscription-status`, tag and `operationId` (typo fix with impact on API consumers) by @chinaunicomyangfan in https://github.com/camaraproject/SubscriptionStatus/pull/36
* Aligned the phone number identification behaviour with the CAMARA guidelines: when a three-legged access token is used, the optional `phoneNumber` MUST NOT be provided in the request body; if it is provided anyway, the server now responds with `422 UNNECESSARY_IDENTIFIER` instead of `403 INVALID_TOKEN_CONTEXT` by @chinaunicomyangfan in https://github.com/camaraproject/SubscriptionStatus/pull/36

### Added

* Added a test scenario for the `422 UNNECESSARY_IDENTIFIER` error when a phone number is unnecessarily provided with a three-legged access token by @chinaunicomyangfan in https://github.com/camaraproject/SubscriptionStatus/pull/36

### Changed

* Renamed the endpoint path from `/retrive-subscription-status` to `/retrieve-subscription-status`, including the corresponding OAuth2 scope, tag and `operationId` by @chinaunicomyangfan in https://github.com/camaraproject/SubscriptionStatus/pull/36
* Aligned the phone number identification behaviour with the CAMARA guidelines: when a three-legged access token is used, the optional `phoneNumber` MUST NOT be provided in the request body; if it is provided anyway, the server now responds with `422 UNNECESSARY_IDENTIFIER` by @chinaunicomyangfan in https://github.com/camaraproject/SubscriptionStatus/pull/36
* Aligned the API definition with Commonalities r4.3 and ICM r4.2 requirements for the Sync26 meta-release: `x-camara-commonalities` updated to `0.8.0`, common schemas (`PhoneNumber`, `ErrorInfo`, `x-correlator`, `securitySchemes`) now referenced from `CAMARA_common.yaml`, mandatory documentation sections marked with `CAMARA:MANDATORY` markers by @chinaunicomyangfan in https://github.com/camaraproject/SubscriptionStatus/pull/36
* Request bodies with undeclared properties are now rejected with `400 INVALID_ARGUMENT` (`additionalProperties: false` on request and response schemas) by @chinaunicomyangfan in https://github.com/camaraproject/SubscriptionStatus/pull/36
* Updated the error catalogue: removed the `403 INVALID_TOKEN_CONTEXT` error response and updated the `422 UNNECESSARY_IDENTIFIER` example description by @chinaunicomyangfan in https://github.com/camaraproject/SubscriptionStatus/pull/36

### Fixed

* Fixed the typo in the endpoint path, OAuth2 scope, tag and `operationId` (`retrive` -> `retrieve`) by @chinaunicomyangfan in https://github.com/camaraproject/SubscriptionStatus/pull/36

### Removed

* Removed the `403 INVALID_TOKEN_CONTEXT` error response from the API definition, following the alignment with the CAMARA phone number identification guidelines by @chinaunicomyangfan in https://github.com/camaraproject/SubscriptionStatus/pull/36

**Full Changelog**: https://github.com/camaraproject/SubscriptionStatus/compare/r1.2...r2.1

