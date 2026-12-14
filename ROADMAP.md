# AOSAR project roadmap

English | [简体中文](ROADMAP.zh-CN.md) | [Project overview](README.md)

AOSAR starts with Classic basic software (BSW). The first goal is to configure a
CAN receive path, verify signal values on a host and integrate the same portable
modules on an MCU. An MCU + MPU T-Box is the first intended application. Product
configuration and board dependencies belong in the integration project.

**Current status**　[Classic](https://github.com/aosars/aosar-classic) passes
RX-01 through RX-08 on Windows and Linux. Host builds can switch between
two- and three-route ECU configurations without changing BSW sources or
module build files.

Version labels below help plan work. Dates, tags and compatibility commitments
require separate review.

## Technical direction and ownership

- **Standards**
  - **Direction** — Use
    [AUTOSAR CP R26-11](https://www.autosar.org/standards/classic-platform/)
    as the initial reference, implement independently by requirement and
    document deviations.
  - **Under review** — Module APIs, applicable clauses, test evidence and
    permitted use of external material.
- **Classic**
  - **Direction** — Portable C11 implementation with C99-compatible external
    interfaces. Configuration selects modules, routes and platform bindings.
  - **Under review** — Resource budgets, execution contexts, callbacks and
    recovery.
- **Configuration tools**
  - **Direction** — Rust CLI and GUI sharing the model, validation and C
    generation.
  - **Under review** — Schema details, GUI framework, import scope and
    distribution.
- **OS and MCU**
  - **Direction** — Reuse an existing OS first. Isolate the OS, MCAL and SDK
    through SchM and platform bindings.
  - **Under review** — First board, OS, toolchain and vendor driver
    combination.

`aosar` owns project direction and the
[shared contribution policy](CONTRIBUTING.md). `aosar-classic` owns the
[architecture and module boundaries](https://github.com/aosars/aosar-classic/blob/main/docs/architecture.md),
configuration requirements and
[stage acceptance criteria](https://github.com/aosars/aosar-classic/blob/main/docs/roadmap.md).
Both repositories keep English and Chinese documents in sync and prepare
bilingual release notes before each release.

## Classic milestones

- **Current host tests** — Check the [public types][types] and verify the two
  default routes through `CanIf → LSduR → PduR → Com` against the [receive
  contract][rx].
- **v0.1** — Verify host reception with two interchangeable handwritten ECU
  configurations and link a host program without test dependencies.
- **v0.2** — Verify multiple signals per I-PDU, transmit requests, busy
  handling, confirmation and controller state changes.
- **After reception and transmission** — Replace handwritten configuration
  with Rust CLI output. Repeat RX-01 through RX-08 and verify stable handles
  and rejection of invalid input in RX-09.
- **v0.3** — Verify real CAN traffic on one evaluated MCU, OS and driver
  combination.
- **v0.4** — Exercise selected UDS services through CanTp and Dcm.
- **v0.5** — Verify persistence through NvM, MemIf, Fee and target storage
  drivers.
- **v0.6** — Coordinate startup, shutdown and communication modes through
  EcuM, BswM, ComM and CanSM.
- **v0.7** — Verify network wake-up, continued activity and sleep with CanNm.
- **v0.8** — Connect a sample application to verified BSW services through a
  minimal RTE.
- **v0.9** — Configure, generate and regression-test the same reference ECU
  using both CLI and GUI.
- **v1.0** — Reproduce builds and tests for a published module, configuration
  and platform matrix with compatibility, deviation and migration notes.

## Configuration and platform evolution

- **Tools**　The proposed `aosar-configurator` would start with a CLI for
  automated validation of YAML input, an ECUC-inspired model, checks and C
  generation. The GUI would use the same Rust core for editing, reference
  navigation, diagnostic locations and generation previews. See the
  [configuration tool design](https://github.com/aosars/aosar-classic/blob/main/config/README.md).
- **Formats and binding times**　Plan DBC communication matrix import and ARXML
  exchange separately. Start with Pre-Compile, then assess Link-Time and
  Post-Build. Declare coverage for each format and binding time independently.
- **Platforms**　Start with serial host dispatch, then assess the incumbent MCU
  OS or FreeRTOS. Zephyr and AUTOSAR OS are later options. YTM32B1ME05 is a
  candidate. Evaluate driver capabilities, timing, resources, licensing and
  reproducible board tests.
- **Future repositories**　Examples may move to `aosar-examples`. Consider
  `aosar-os` only if verified requirements exceed existing OS capabilities.
  Evaluate Adaptive/SOA and `aosar-adaptive` after validating Classic
  integration boundaries. All these repository names are proposals.

## Standards maintenance and releases

For each reference update, compare affected requirements, interfaces,
configurations and generated outputs. Estimate porting effort and rerun relevant
regressions before deciding what to adopt. Track design, implementation, tests
and deviations by requirement ID. Use MISRA C:2025 as the C coding baseline and
record check results and reasons for deviations. Evaluate ISO 11898, ISO 15765-2
and ISO 14229 by feature. Assess safety and cybersecurity goals per project
against applicable standards such as ISO 26262 and ISO/SAE 21434.

AOSAR-owned code and documentation use [Apache-2.0](LICENSE). Review use and
distribution terms for external standards, tools, operating systems and vendor
materials separately. AOSAR claims neither full AUTOSAR compliance nor
functional safety certification.

[types]: https://github.com/aosars/aosar-classic/blob/main/docs/foundation-types.md
[rx]: https://github.com/aosars/aosar-classic/blob/main/docs/rx-contract.md
