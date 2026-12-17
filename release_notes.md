# Introduction

This is the release note for MCAL AM26xx 26.02.00.04 done on 17-Dec-2026.
The MCAL package consists of MCAL Driver & Applications for AM26xx family of devices. The MCAL modules are compliant to AUTOSAR specification versioned **4.3.1**.
Note: This release note describes the changes from previously released version. For details on previous release notes, refer `${MCAL_INSTALL_PATH}/relnotes_archive` folder.

## Licensing
Refer to manifest file [mcal_manifest.html](./mcal_manifest.html) and [license.md](./license.md) present in installation base path

## Getting Started
The AM263x [HTML][am263x_user_guide_label] /AM263Px [HTML][am263px_user_guide_label] /AM261x [HTML][am261x_user_guide_label] User Guide provides the documentation and references necessary to begin development on TI's platforms using AM263x/AM263Px/AM261x.
This document details about the supported driver, installation, dependencies, build instructions, steps to run example applications. This release package also includes module specific User Guides, test reports, configurator User Guide and memory footprint details.

## Dependencies

### Tools and Compilers
- Code Composer Studio: 21.1.0
- TI ARM CLANG Compiler Version: 5.1.1
- Elektrobit Tresos Studio: 29.3 (EB\_Tresos\_ACG8.8.12\_Installer.zip). Please use link to request access to EB Tresos Studio and License: [Click Here][eb_tresos_download_label]

# What’s New

## New in this Release

<style>
  table, th, td {
    border: 1px solid black; /* Adds a 1px solid black border to the table, headers, and data cells */
    border-collapse: collapse; /* Collapses adjacent borders into a single line */
  }
</style>
<table>
  <thead>
    <tr>
      <th style="text-align: left;">Feature</th>
      <th style="text-align: left;">Module</th>
      <th style="text-align: left;">Supported Platforms</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Added AM261x ZNC package support for PORT</td>
      <td>PORT</td>
      <td>AM261x ZNC package support added. Refer User-guide for details</td>
    </tr>
    <tr>
      <td>Added AM261x ZEJ package support for PORT</td>
      <td>PORT</td>
      <td>AM261x ZEJ package support added. Refer User-guide for details</td>
    </tr>
  </tbody>
</table>

## Compatibility

<table>
  <thead>
    <tr>
      <th style="text-align: left;">Module</th>
      <th style="text-align: left;">Compatibility Information</th>
      <th style="text-align: left;">Recommended/Expected Updates in Customer Application</th>
    </tr>
  </thead>
  <tbody>
  <tr>
  <td>CAN</td>
  <td>Added FIFO mode support through <code>CAN_MULTIPLEXED_TRANSMISSION_ENABLE</code> macro. This macro now actively controls transmission mode: <code>STD_OFF</code> = FIFO mode (new), <code>STD_ON</code> = Queue mode (previous behavior). Previously this macro existed but was unused—driver only supported Queue mode.</td>
  <td>Regenerate CAN configuration files from SysConfig. Explicitly set <code>CAN_MULTIPLEXED_TRANSMISSION_ENABLE</code>: use <code>STD_OFF</code> for FIFO mode or <code>STD_ON</code> to maintain Queue mode behavior. The default is now <code>STD_OFF</code> (FIFO mode).</td>
</tr>
  </tbody>
</table>

## Platform Specific Source Folder Information

Internal Files are organized in V0, V1, V2 and V3 folders. The below table lists the associated V0/V1/V2/V3 files to be used as per device.

```{eval-rst}
+------------+--------+---------+--------+
| Module     | AM263x | AM263Px | AM261x |
+------------+--------+---------+--------+
| ADC        | V0     | V0      | V0     |
| CAN        | V0     | V0      | V0     |
| CDD CMPSS  | am263  | am263px | am261  |
| CDD FLC    | NA     | am263px | am261  |
| CDD DMA    | V0     | V0      | V0     |
| CDD EPWM   | V0     | V0      | V0     |
| CDD I2C    | V0     | V0      | V0     |
| CDD IPC    | V0     | V0      | V2     |
| CDD UART   | V0     | V0      | V0     |
| DIO        | V0     | V0      | V0     |
| ETH        | V0     | V0      | V0     |
| ETHTRCV    | V0     | V0      | V0     |
| FLS        | V0     | V2      | V2     |
| FSIRX/TX   | V0     | V0      | V0     |
| GPT        | V0     | V0      | V0     |
| ICU        | V0     | V0      | V0     |
| LIN        | V0     | V0      | V0     |
| MCU        | V0     | V2      | V3     |
| PORT       | V0     | V0      | V0     |
| PWM        | V0     | V0      | V0     |
| SPI        | V0     | V0      | V0     |
| WDG        | V0     | V0      | V0     |
+------------+--------+---------+--------+
```

## Module Version

```{eval-rst}
+------------+----------+
| Module     | Version  |
+------------+----------+
| ADC        | 10.02.03 |
| CAN        | 10.04.02 |
| CDD_CMPSS  | 01.00.04 |
| CDD_FLC    | 01.00.04 |
| CDD_DMA    | 10.02.02 |
| CDD_FSIRX  | 10.03.02 |
| CDD_FSITX  | 10.03.02 |
| CDD_I2C    | 11.00.03 |
| CDD_IPC    | 10.02.03 |
| CDD_PWM    | 10.03.03 |
| CDD_UART   | 10.02.03 |
| DIO        | 10.03.02 |
| ETH        | 10.03.03 |
| ETHTRCV    | 10.04.00 |
| FLS        | 11.01.01 |
| GPT        | 10.02.03 |
| ICU        | 10.02.03 |
| LIN        | 10.05.00 |
| MCU        | 10.03.02 |
| PORT       | 11.00.00 |
| PWM        | 10.02.02 |
| SPI        | 10.03.02 |
| WDG        | 11.01.00 |
+------------+----------+
```

## Drivers Supported

<table>
  <thead>
    <tr>
      <th style="text-align: left;">Drivers</th>
      <th style="text-align: left;">Modules</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Micro controller Drivers</td>
      <td>GPT, WDG, MCU (with PWM XBAR, Output XBAR)</td>
    </tr>
    <tr>
      <td>Memory Driver</td>
      <td>FLS</td>
    </tr>
    <tr>
      <td>Communication Driver</td>
      <td>CAN, ETH, ETHTRCV, LIN, SPI</td>
    </tr>
    <tr>
      <td>I/O Drivers</td>
      <td>ADC, DIO, ICU, PORT, PWM</td>
    </tr>
    <tr>
      <td>CDD</td>
      <td>CMPSS, DMA, FLC, FSI, I2C, IPC, EPWM, UART</td>
    </tr>
  </tbody>
</table>

## Platforms Supported

```{eval-rst}
+---------+-----------------------------------+-------------------------+-------------+---------------+
|   SOC   |         Test Platform             | HOST (OS)               | Target (OS) | Supported CPU |
+---------+-----------------------------------+-------------------------+-------------+---------------+
| AM263x  | AM263x (am263x-cc)                | Build: Windows / Linux  | Baremetal   | R5F           |
+---------+-----------------------------------+ EB Configurator: Windows|             |               |
| AM263Px | AM263Px Control Card (am263px-cc) |                         |             |               |
|         +-----------------------------------+                         |             |               |
|         | AM263Px Launchpad (am263px-lp)    |                         |             |               |
|         +-----------------------------------+                         |             |               |
|         | AM263Px SIP Package (am263px-sip) |                         |             |               |
+---------+-----------------------------------+                         |             |               |
| AM261x  | AM261x ZCZ (am261x-som) - default |                         |             |               |
|         +-----------------------------------+                         |             |               |
|         | AM261x ZNC (PACKAGE=ZNC)          |                         |             |               |
|         | AM261x ZEJ (PACKAGE=ZEJ)          |                         |             |               |
+---------+-----------------------------------+-------------------------+-------------+---------------+
```

# Fixed Defects

<table>
  <thead>
    <tr>
      <th style="text-align: left;">ID</th>
      <th style="text-align: left;">Summary</th>
      <th style="text-align: left;">Module</th>
      <th style="text-align: left;">Severity</th>
      <th style="text-align: left;">Applicable Platforms</th>
      <th style="text-align: left;">Description of Fix</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>MCAL-42502</td>
      <td>CAN mailbox size is incremented incorrectly</td>
      <td>CAN</td>
      <td>Major</td>
      <td>AM263x, AM263Px, AM261x</td>
      <td>Rx FIFO size is now incremented once per mailbox instead of once per HW filter</td>
    </tr>
    <tr>
      <td>MCAL-42338</td>
      <td>AM26x MCAL CAN driver doesn't support FIFO mode</td>
      <td>CAN</td>
      <td>Minor</td>
      <td>AM263x, AM263Px, AM261x</td>
      <td>Both FIFO and Queue mode are now supported. Please refer compatibility section for more details.</td>
    </tr>
    <tr>
      <td>MCAL-43326</td>
      <td>Rx FIFO acknowledge index not wrapped in Can_mcanReadRxFIFO</td>
      <td>CAN</td>
      <td>Minor</td>
      <td>AM263x, AM263Px, AM261x</td>
      <td>MCAN_writeRxFIFOAck() now rejects an acknowledge index equal to the Rx FIFO size. Valid indexes are 0 to size-1</td>
    </tr>
    <tr>
      <td>MCAL-42510</td>
      <td>Incorrect Implementation of EPWM_setDeadBandControlShadowLoadMode() function</td>
      <td>CDD PWM</td>
      <td>Major</td>
      <td>AM263x, AM263Px, AM261x</td>
      <td>Corrected the register bit mask to enable the intended functionality</td>
    </tr>
    <tr>
      <td>MCAL-43184</td>
      <td>AM261 PWM MCAL Loadmode Enum incorrect names</td>
      <td>CDD PWM</td>
      <td>Minor</td>
      <td>AM263x, AM263Px, AM261x</td>
      <td>The different load mode enum names were misleading in plugins, though the values remain same. The enum names are now updated.</td>
    </tr>
    <tr>
      <td>MCAL-41777</td>
      <td>Software getting stuck in Eth_processTxBuffDesc</td>
      <td>ETH</td>
      <td>Minor</td>
      <td>AM263x, AM263Px, AM261x</td>
      <td>SchM entry and exit was divided into 2 different function which led to exit call before entry for custom usecases</td>
    </tr>
    <tr>
      <td>MCAL-41779</td>
      <td>ETH: unbalanced critical section implementation in TX and RX packet processing</td>
      <td>ETH</td>
      <td>Minor</td>
      <td>AM263x, AM263Px, AM261x</td>
      <td>Split the large SchM exclusive areas in the Eth RX/TX descriptor processing paths into short, granular critical sections</td>
    </tr>
    <tr>
      <td>MCAL-42563</td>
      <td>FLS PHY APP SIP Fails if DMA and PHY is turned on</td>
      <td>FLS</td>
      <td>Major</td>
      <td>AM263Px, AM261x</td>
      <td>PHY was disabled before DMA read completion, this is now corrected.</td>
    </tr>
    <tr>
      <td>MCAL-42668</td>
      <td>AM263x/AM263Px: ICU version missing in Plugin template</td>
      <td>ICU</td>
      <td>Minor</td>
      <td>AM263x, AM263Px</td>
      <td>The plugin config template files are now fixed for both am263x and am263px platforms</td>
    </tr>
    <tr>
      <td>MCAL-42269</td>
      <td>Port parameter PULL INHIBIT doesn't update register correctly</td>
      <td>Port</td>
      <td>Minor</td>
      <td>AM263x, AM263Px, AM261x</td>
      <td>Macro values are now inverted to write the correct value to the register bit</td>
    </tr>
    <tr>
      <td>MCAL-42394</td>
      <td>Build error when SpiEnableCs is off</td>
      <td>Spi</td>
      <td>Major</td>
      <td>AM263x, AM263Px, AM261x</td>
      <td>Fixed the build issue when SpiEnableCs is not selected in EB; it now defaults to SPI_CS_VIA_PERIPHERAL_ENGINE</td>
    </tr>
    <tr>
      <td>MCAL-42660</td>
      <td>Job notification to be sent before Start of next job</td>
      <td>Spi</td>
      <td>Minor</td>
      <td>AM263x, AM263Px, AM261x</td>
      <td>Job end notification was sent after scheduling/start of next job, its fixed to have it before start of next job</td>
    </tr>
    <tr>
      <td>MCAL-42417</td>
      <td>Pre_integration: Add DEM check macro for WDG</td>
      <td>WDG</td>
      <td>Minor</td>
      <td>AM263x, AM263Px, AM261x</td>
      <td>Added guard around Wdg_reportDemError() function</td>
    </tr>
  </tbody>
</table>

# Open Defects

<table>
  <thead>
    <tr>
      <th style="text-align: left;">ID</th>
      <th style="text-align: left;">Summary</th>
      <th style="text-align: left;">Module</th>
      <th style="text-align: left;">Severity</th>
      <th style="text-align: left;">Applicable Platforms</th>
      <th style="text-align: left;">Workaround</th>
      <th style="text-align: left;">Comments</th>
    </tr>
    <tr>
      <td>MCAL-32422</td>
      <td>Cdd_Ipc: Safe IPC not working</td>
      <td>CDD IPC</td>
      <td>Minor</td>
      <td>AM263x, AM263Px, AM261x</td>
      <td>NA</td>
      <td>Safe IPC is not validated. This feature shall be depricated in future release.</td>
    </tr>
    <tr>
      <td>MCAL-42396</td>
      <td>Inconsistency of CanTimeoutDuration object between plugin and driver</td>
      <td>CAN</td>
      <td>Minor</td>
      <td>AM263x, AM263Px, AM261x</td>
      <td>CanTimeoutDuration is not a time unit: the driver uses (value x 1000) as a CPU-cycle-based software loop count (e.g. 20 gives about 20,000 cycles, roughly 50 us at 400 MHz). Set the value as (required cycles / 1000).</td>
      <td>Fix will be available in next release.</td>
    </tr>
  </thead>
  <tbody>
  </tbody>
</table>

# Known Limitations

<table>
  <thead>
    <tr>
      <th style="text-align: left;">Summary</th>
      <th style="text-align: left;">Description</th>
      <th style="text-align: left;">Module</th>
      <th style="text-align: left;">Applicable Platforms</th>
      <th style="text-align: left;">Workaround</th>
      <th style="text-align: left;">Comments</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Unmapped memory sections with link time optimization</td>
      <td>
          With compiler link time optimization enabled, rodata like switch block lookup table goes to section like .rodata..Lswitch.table.Mcu_SystemInit.<br>
          This mapping cannot be controlled by section attributes.
      </td>
      <td>Memmap</td>
      <td>AM263x, AM263Px, AM261x</td>
      <td>NA</td>
      <td>This is a known compiler limitation</td>
    </tr>
    <tr>
      <td>ADC-R specific checks in configurator</td>
      <td>
          ADC-R instance in AM263Px supports only 4 channels (other instances support 6 channels).<br>
          These checks are not performed in the EB configurator. Users need to ensure they select the right configuration based on the AM263Px TRM
      </td>
      <td>ADC</td>
      <td>AM263Px</td>
      <td>NA</td>
      <td>NA</td>
    </tr>
    <tr>
      <td>Multiple Interrupt sources to single Interrupt Xbar line not supported</td>
      <td>Connecting Multiple Interrupt sources to single Interrupt Xbar line is not supported</td>
      <td>MCU</td>
      <td>AM263x, AM263Px, AM261x</td>
      <td>Use single interrupt source to a XBar</td>
      <td>Minor(Limitation)</td>
    </tr>
  </tbody>
</table>

# Validation

Examples are validated with SBL Prebuilt binary of MCU+SDK available at ti.com.
For details refer test reports available in mcal_docs/csp/<platform> folder.

## Functional Safety Artifacts (CSP) Status

CSP - Compliance Support Package

<table>
  <thead>
    <tr>
      <th style="text-align: left;">Sr. No.</th>
      <th style="text-align: left;">Work Product</th>
      <th style="text-align: left;">Availability</th>
      <th style="text-align: left;">Where to Find Artifacts</th>
      <th style="text-align: left;">Comments</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>Customer Docs: User Guide</td>
      <td>Yes</td>
      <td>Installer: mcal_docs\userguide\*platform*\index.html</td>
      <td>
          User Guide is present in installer as well as below TI software-dl locations
          <ol>
            <li>[AM263x Userguide][am263x_user_guide_label]</li>
            <li>[AM263Px Userguide][am263px_user_guide_label]</li>
            <li>[AM261x Userguide][am261x_user_guide_label]</li>
          </ol>
      </td>
    </tr>
    <tr>
      <td>2</td>
      <td>SW Manifest</td>
      <td>Yes</td>
      <td>Installer:mcal_manifest.html</td>
      <td>SW manifest is present in installer</td>
    </tr>
    <tr>
      <td>3</td>
      <td>
        Static Analysis Report
        <ol>
          <li>Static</li>
          <li>HIS</li>
          <li>MISRA-C</li>
        </ol>
      </td>
      <td>Yes</td>
      <td>Installer: mcal_docs\csp\*platform*\mcal_static_analysis_report.html</td>
      <td></td>
    </tr>
    <tr>
      <td>4</td>
      <td>Test Reports: Test Cases and Test Results</td>
      <td>Yes</td>
      <td>Installer: mcal_docs\csp\*platform*\mcal_test_report.html</td>
      <td></td>
    </tr>
    <tr>
      <td>5</td>
      <td>
        Dynamic Analysis Report
        <ol>
          <li>MCDC</li>
          <li>Branch</li>
          <li>Region</li>
          <li>Line</li>
          <li>Function</li>
        </ol>
      </td>
      <td>Yes</td>
      <td>CSP: Dynamic_Analysis_Report\</td>
      <td>This is applicable only for 26.01.00.07 certified release.</td>
    </tr>
    <tr>
      <td>6</td>
      <td>
        Bi-directional Traceability Report
        <ol>
          <li>MRD→SPS</li>
          <li>SPS→SW Arch →SW Design Doc→SW Units (Code)</li>
          <li>MRD→SPS→Test Case</li>
          <li>Test Case→Arch Test Case→Design</li>
        </ol>
      </td>
      <td>Yes</td>
      <td>CSP: Traceability_Report\</td>
      <td>This is applicable only for 26.01.00.07 certified release.</td>
    </tr>
    <tr>
      <td>7</td>
      <td>SW FMEA</td>
      <td>Yes</td>
      <td>CSP: AM26xx_MCAL_Software_FMEA.xlsx</td>
      <td>This is applicable only for 26.01.00.07 certified release.</td>
    </tr>
    <tr>
      <td>8</td>
      <td>Detailed Design Document</td>
      <td>Yes</td>
      <td>CSP: Software Detailed Design Documents\</td>
      <td>This is applicable only for 26.01.00.07 certified release.</td>
    </tr>
    <tr>
      <td>9</td>
      <td>Software Product Specification: List of functional, safety requirements for SW components</td>
      <td>Yes</td>
      <td>CSP: AM26xx MCAL Software Product Specification-v86-20261016_013257.pdf</td>
      <td>This is applicable only for 26.01.00.07 certified release.</td>
    </tr>
    <tr>
      <td>10</td>
      <td>SW Safety Manual</td>
      <td>Yes</td>
      <td>CSP: AM26xx MCAL Functional Safety Manual-v52-20261022_003707.pdf</td>
      <td>This is applicable only for 26.01.00.07 certified release.</td>
    </tr>
    <tr>
      <td>11</td>
      <td>SW Checksum</td>
      <td>Yes</td>
      <td>CSP: mcal_am263x_checksums.md</td>
      <td>This is applicable only for 26.01.00.07 certified release.</td>
    </tr>
  </tbody>
</table>

# Release Types

AM26xx MCAL releases follow a tiered support model with three release types: Early Adopter (EA), Short Term Support (STS), and Long Term Support (LTS). Each release type serves different customer needs and provides varying levels of support, quality assurance, and maintenance.

## How to Identify Release Type

The release type for each AM26xx MCAL release can be identified through the following methods:

Release Notes Introduction Section: Every release note’s Introduction section will specify the release type (EA, STS, or LTS) for that particular release.

## EA (Early Adopter)

Early Adopter releases are intended for customers who want early access to new features and capabilities before they are fully validated. These releases allow customers to evaluate new functionality and provide feedback during the development cycle.

Example Use Cases:
- Early evaluation of new features
- Proof-of-concept development
- Providing feedback to the development team
- Planning for future integration

## STS (Short Term Support)

Short Term Support releases provide a stable platform with validated features suitable for development and integration activities. These releases offer improved quality assurance compared to EA releases but are not intended for production deployment.

Example Use Cases:
- Development and integration activities
- System validation and testing
- Pre-production evaluation
- Feature completeness verification

## LTS (Long Term Support)

Long Term Support releases are production-ready releases that provide the highest level of quality assurance, safety certification support, and long-term maintenance. These releases are recommended for production deployment in automotive and safety-critical applications.

Example Use Cases:
- Production deployment
- Safety-critical applications
- Automotive production systems
- Applications requiring long-term stability and support

## Release Type Comparison

<table>
  <thead>
    <tr>
      <th style="text-align: left;">Topic</th>
      <th style="text-align: left;">EA (Early Adopter)</th>
      <th style="text-align: left;">STS (Short Term Support)</th>
      <th style="text-align: left;">LTS (Long Term Support)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Quality</td>
      <td>Baseline Quality</td>
      <td>Baseline Quality (new features)</td>
      <td>Functional Safety (if applicable)</td>
    </tr>
    <tr>
      <td>Testing</td>
      <td>Best Effort</td>
      <td>>95% pass</td>
      <td>>95% pass</td>
    </tr>
    <tr>
      <td>Safety CSP</td>
      <td>NA</td>
      <td>NA</td>
      <td>Yes (if FSQ)</td>
    </tr>
    <tr>
      <td>Safety Certification</td>
      <td>NA</td>
      <td>NA</td>
      <td>Yes (Internal / External)</td>
    </tr>
    <tr>
      <td>Maintenance</td>
      <td>No</td>
      <td>No</td>
      <td>Will maintain until next LTS release</td>
    </tr>
    <tr>
      <td>Bug Fix / Patch Release</td>
      <td>No</td>
      <td>Bugs that are prioritized will be fixed in the next release; no backporting to STS releases</td>
      <td>Bug fixes on the LTS maintenance branch will be prioritized based on the severity of the bug</td>
    </tr>
    <tr>
      <td>Feature Addition</td>
      <td>Yes</td>
      <td>Yes</td>
      <td>New features will be added in an LTS release, but post LTS release, new features will not be backported to the LTS maintenance branch</td>
    </tr>
    <tr>
      <td>Production Ready</td>
      <td>No</td>
      <td>Not recommended for Production</td>
      <td>Recommended for Production</td>
    </tr>
  </tbody>
</table>

# CI/CD Strategy

AM26xx MCAL is also available on GitHub.
- AM263X - [https://github.com/TexasInstruments/mcal_am263x](https://github.com/TexasInstruments/mcal_am263x)
- AM263PX - [https://github.com/TexasInstruments/mcal_am263px](https://github.com/TexasInstruments/mcal_am263px)
- AM261X - [https://github.com/TexasInstruments/mcal_am261x](https://github.com/TexasInstruments/mcal_am261x)

These GitHub repositories always reflect the leading and bleeding edge of MCAL development, providing early access to the latest features, fixes, and improvements as they are developed.

Disclaimer: The GitHub repositories contain software that is not fully tested and may include bugs, errors, or defects that could cause system instability or unexpected behavior. Always review and validate code before use in any application.

Official releases are published under the Releases section of the GitHub repository. These correspond to the versioned releases documented in these release notes and have undergone the quality and testing criteria.

# Software Bill of Materials

<table>
  <thead>
    <tr>
      <th style="text-align: left;">Component Type</th>
      <th style="text-align: left;">Component Name</th>
      <th style="text-align: left;">Production or Reference</th>
      <th style="text-align: left;">Process Compliance</th>
      <th style="text-align: left;">Certification</th>
      <th style="text-align: left;">Distribution</th>
      <th style="text-align: left;">Comments</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Tools</td>
      <td>${MCAL_INSTALL_PATH}/build/*</td>
      <td>Reference</td>
      <td>Demo Quality</td>
      <td>No</td>
      <td>github</td>
      <td></td>
    <tr>
      <td>Documentation</td>
      <td>${MCAL_INSTALL_PATH}/mcal_docs/*</td>
      <td>Reference</td>
      <td>Baseline Quality</td>
      <td>Yes</td>
      <td>github</td>
      <td></td>
    <tr>
      <td>Drivers</td>
      <td>${MCAL_INSTALL_PATH}/mcal/*</td>
      <td>Production</td>
      <td>Baseline Quality</td>
      <td>Yes</td>
      <td>github</td>
      <td>Functional Safety Quality and Certification will be available in future releases. Please refer to device roadmap for details.</td>
    <tr>
      <td>Examples</td>
      <td>${MCAL_INSTALL_PATH}/mcal/examples/*</td>
      <td>Reference</td>
      <td>Demo Quality</td>
      <td>No</td>
      <td>github</td>
      <td></td>
    <tr>
      <td>Tools</td>
      <td>${MCAL_INSTALL_PATH}/mcal_config/plugins/*</td>
      <td>Production</td>
      <td>Baseline Quality</td>
      <td>Yes</td>
      <td>github</td>
      <td>Functional Safety Quality and Certification will be available in future releases. Please refer to device roadmap for details.</td>
    </tr>
  </tbody>
</table>

# Support

For technical support and additional assistance, visit E2E or contact local TI Field Application Engineer.

# Versioning
Each package version is composed of 4 period-delimited numbers - represented here by the fields MM, mm, pp and bb [MM.mm.pp.bb].
The table below provides a descriptive reference regarding package version numbering.

<table>
  <thead>
    <tr>
      <th style="text-align: left;">Digit</th>
      <th style="text-align: left;">Meaning</th>
      <th style="text-align: left;">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>MM</td>
      <td>Major revision</td>
      <td>Indicates the last two digits of the annual year of the release (e.g., 2026 → 26). Incremented each year with the first release of that year.</td>
    </tr>
    <tr>
      <td>mm</td>
      <td>Minor revision</td>
      <td>Incremented when the new version has changed but not in a major way. For example, some minor changes in the API or feature set or bug fixes. Reset to 00 for any change to MM revision</td>
    </tr>
    <tr>
      <td>pp</td>
      <td>Patch revision</td>
      <td>Incremented for patch/bug fix releases from any Major or Minor releases. Reset to 00 for any change to MM or mm revisions</td>
    </tr>
    <tr>
      <td>bb</td>
      <td>Build revision</td>
      <td>Incremented for each release delivery build. Reset to 01 for any change to MM, mm or pp revisions</td>
    </tr>
  </tbody>
</table>

TI is a global semiconductor design and manufacturing company. Innovate with 100,000+ analog ICs and embedded processors, along with software, tools and the industry‘s largest sales/support staff.
[© Copyright 1995-2026][copyright_label], Texas Instruments Incorporated. All rights reserved.

[Trademarks][trademark_label] | [Privacy Policy][policy_label] | [Terms of use][terms_use_label] | [Terms of sale][terms_sale_label]

[am263x_user_guide_label]:https://software-dl.ti.com/mcu-plus-sdk/esd/PLATFORM_SW_MCAL/AM263x/latest/index.html "AM263x User Guide"
[am263px_user_guide_label]:https://software-dl.ti.com/mcu-plus-sdk/esd/PLATFORM_SW_MCAL/AM263P/latest/index.html "AM263Px User Guide"
[am261x_user_guide_label]:https://software-dl.ti.com/mcu-plus-sdk/esd/PLATFORM_SW_MCAL/AM261x/latest/index.html "AM261x User Guide"
[eb_tresos_download_label]:https://www.ti.com/secureresources/PROCESSOR-SDK-MCAL-EB-TRESOS "EB Tresos Download"
[copyright_label]:https://www.ti.com/corp/docs/legal/copyright.shtml "TI Copyright"
[trademark_label]:https://www.ti.com/corp/docs/legal/trademark/trademrk.htm "Trademarks"
[policy_label]:https://www.ti.com/corp/docs/legal/privacy.shtml "Privacy Policy"
[terms_use_label]:https://www.ti.com/corp/docs/legal/termsofuse.shtml "Terms of use"
[terms_sale_label]:https://www.ti.com/lsds/ti/legal/termsofsale.page "Terms of sale"
