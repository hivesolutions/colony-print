# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

*

### Changed

* Titles in the steps of the CI workflows
* Python 3.15 in the continuous integration pipeline
* Releases built on Python 3.15
* Line endings of the files normalized to LF

### Fixed
- Add retry mechanism for result posts to avoid jobs stuck in printing. Implements #33 steps 1-2, 5. Avoids consuming retries on redundant flushes by ensuring `_flush_results()` is called at most once per loop iteration.


*

## [0.29.0] - 2026-11-12

### Added

* Setting of how long the nodes wait for the engraving machine to be found once a job is sent - [#90](https://github.com/hivesolutions/signatur/issues/90)
* Screenshots of the engraving jobs that fail, kept with the job - [#90](https://github.com/hivesolutions/signatur/issues/90)

### Fixed
- Add retry mechanism for result posts to avoid jobs stuck in printing. Implements #33 steps 1-2, 5. Avoids consuming retries on redundant flushes by ensuring `_flush_results()` is called at most once per loop iteration.


* PDF support on Python 3.9 after the latest reportlab release
* Engraving jobs whose machine is not found now fail with a code telling why, instead of being reported as engraved - [#90](https://github.com/hivesolutions/signatur/issues/90)

## [0.28.0] - 2026-10-16

### Added

* Option to return the composition of the gravo jobs as a job file of the engraving software, to read back the composed text

## [0.27.0] - 2026-10-16

### Added

* Specification of the wrapping of long texts in Binie and XMPL documents - [hivesolutions/colony-npapi#7](https://github.com/hivesolutions/colony-npapi/issues/7)
* Printers of every node in the admin UI, the ones reported by npcolony (with their media and paper) and an engraver for the nodes with the gravo engine, from the new `GET /printers/nodes`, with a test page for each printer and the printers of the server listed apart
* Confirmation of the log out of the admin UI, from its side bar and its settings, so that it's not done by mistake
* Health of the server, visibility of the password and address of the server in the login of the admin UI

### Changed

* Login of the admin UI redesigned, with the dark panel of the brand and its sliced logo next to the form
* Danger buttons of the admin UI in a darker red, for the contrast of their white text

### Fixed
- Add retry mechanism for result posts to avoid jobs stuck in printing. Implements #33 steps 1-2, 5. Avoids consuming retries on redundant flushes by ensuring `_flush_results()` is called at most once per loop iteration.


* Accessible name of the links to the nodes in the dashboard of the admin UI, whose state was joined to the name of the node (eg: "OnlineShop 1")

## [0.26.0] - 2026-10-15

### Added

* Verification of the packages updated by the nodes, by importing their modules, failing the update (naming the modules that are not loaded) when they're not loaded by the system (eg: native modules not supported by Windows XP) instead of the node silently dropping their engine
* End to end tests of the printing in CI, comparing the PDF documents with the output of the GDI renderer of npcolony under Wine
* Logo of Colony Print (the sliced C mark, its logotype and their lockup) in `res/`, shown in the README and in the side bar, login and favicon of the admin UI
* Quick search of the admin UI, in its top bar, that goes to a node or job by its ID (or the start of the ID of a job, listing the jobs that start with it when several do), focused with the `/` key
* Online and offline state of the nodes in the admin UI (seen in the last 15 minutes), with their filter, the number of jobs of each node and the versions behind the one of the server highlighted
* Status of the jobs, their counts and a text filter (by name, node or ID) in the jobs of the admin UI, the filters being kept in the address of the page
* Jobs by status, jobs in flight, the online nodes and the version and uptime of the server in the dashboard of the admin UI
* Health and uptime of the API, the user and its log out, and the counts of the online nodes and of the jobs in flight in the side bar of the admin UI
* Refresh of the page shown in the admin UI from its top bar, replacing the refresh of the jobs
* Unit tests of the admin UI, run with Vitest (`npm test`) on every push by the `Admin Workflow`

### Changed

* Redesign of the admin UI (the console design), with a dark side bar, the IBM Plex fonts (mono for identifiers, versions and times), the mint of the logo as accent, flat cards and Ionicons icons
* Properties, updates (with an auto-update switch), last job and capabilities of the nodes in the admin UI split into their own panels
* Last ping of the nodes also set when they pick up their jobs, so that a node printing a batch is not shown as offline, unless the batch takes longer than 15 minutes
* Status of the result posted by a node for the job of another node (`Node ID mismatch`), a conflict (409) instead of a server error (500)
* Logging of the existing service by the Windows installers, with its image path, the exit codes of its stop and deletion and whether it's marked for deletion, explaining why the service of another installer is not removed

### Fixed
- Add retry mechanism for result posts to avoid jobs stuck in printing. Implements #33 steps 1-2, 5. Avoids consuming retries on redundant flushes by ensuring `_flush_results()` is called at most once per loop iteration.


* Service of the node taken as existing by the installer of the Windows XP nodes even when not installed, as the exit code of `sc query` is zero in Windows XP, failing the install with the service of another installer not removed, the service being now verified through the service control manager
* Path of the service of the Windows XP nodes not verified once configured, as the exit code of `sc config` can't be relied on in Windows XP, the quoted path being now verified in the registry
* Results of a batch of jobs never posted by the Windows XP nodes (Python 2) when the error of one of its jobs is not ASCII (eg: the name of a font or an error of a Windows that is not in English), the jobs being kept as printing
* Messages of the errors of the nodes (eg: npcolony engine not available) and of the result posted by another node replaced by "Operational Error"
* State of the Windows XP nodes and index of their font cache lost when their file is open by another process (eg: an antivirus) while being replaced, the file being now replaced by Windows itself (`MoveFileEx`)
* Temporary file of the font cache kept when its write fails
* Results of a batch of jobs never posted by the Windows XP nodes (Python 2) when it installs fonts in a data directory whose path is not ASCII (eg: a Windows that is not in English), the paths of the fonts being now posted as unicode strings
* Font cache of the Windows XP nodes (Python 2) failing with a data directory whose path is not ASCII once its index is loaded (eg: when the node starts, which then fails) or a font is referenced by its MD5, as the unicode MD5s were joined with the path (a byte string)
* Fonts not downloaded by the Windows XP nodes from the servers with certificates of the current certificate authorities (eg: Let's Encrypt), the bundle of netius being now trusted together with the authorities of the system
* Packages of the Windows XP nodes updated by pip without the options that isolate the interpreter from the system (eg: from the `PYTHONPATH` of the machine), also dropped by the node that restarts itself (Python 2)

## [0.25.0] - 2026-10-12

### Added

* Depth of the tool in the gravo print jobs, set by the nodes whose gravo pilot supports it and skipped by the other ones - [hivesolutions/signatur#81](https://github.com/hivesolutions/signatur/issues/81)
* Depth skipped by the nodes that don't support it in the information of the jobs - [hivesolutions/signatur#81](https://github.com/hivesolutions/signatur/issues/81)

### Fixed
- Add retry mechanism for result posts to avoid jobs stuck in printing. Implements #33 steps 1-2, 5. Avoids consuming retries on redundant flushes by ensuring `_flush_results()` is called at most once per loop iteration.


* Build of the Windows installers failing whenever one of its downloads fails, the downloads being tried again and NSSM kept in the repository

## [0.24.0] - 2026-10-06

### Added

* Restart of the nodes from the admin and the API, done only once their pending jobs are printed - [#34](https://github.com/hivesolutions/colony-print/issues/34)
* Update of the nodes from the admin and the API, even with their auto-update disabled - [#34](https://github.com/hivesolutions/colony-print/issues/34)
* Auto-update of the nodes enabled and disabled from the admin and the API - [#34](https://github.com/hivesolutions/colony-print/issues/34)
* Start time, auto-update and last update of the nodes in the admin node view - [#34](https://github.com/hivesolutions/colony-print/issues/34)
* Versions of the nodes before and after their restart in the admin job views - [#34](https://github.com/hivesolutions/colony-print/issues/34)
* Option to disable the remote control of a node in its configuration - [#34](https://github.com/hivesolutions/colony-print/issues/34)
* Fonts skipped by the nodes that don't support them in the information of the jobs and in the admin job view - [#38](https://github.com/hivesolutions/colony-print/issues/38)

### Changed

* Fonts of the print jobs skipped for the nodes that don't support them, that print the documents with their own fonts, instead of refusing the jobs - [#38](https://github.com/hivesolutions/colony-print/issues/38)

### Fixed
- Add retry mechanism for result posts to avoid jobs stuck in printing. Implements #33 steps 1-2, 5. Avoids consuming retries on redundant flushes by ensuring `_flush_results()` is called at most once per loop iteration.


* Configuration file of the nodes ignored when their boot is run outside of the Windows service - [#34](https://github.com/hivesolutions/colony-print/issues/34)
* Updated nodes running with modules of the previous version when their boot is run outside of the Windows service - [#34](https://github.com/hivesolutions/colony-print/issues/34)
* Error message missing from the jobs refused by a node that lacks the capability they require - [#34](https://github.com/hivesolutions/colony-print/issues/34)

## [0.23.0] - 2026-10-02

### Added

* Capabilities of the nodes, advertised by each node and verified by the server before sending it a job - [#29](https://github.com/hivesolutions/colony-print/issues/29)
* Fonts sent with the print jobs of Binie and XMPL documents, installed on demand by the nodes without any manual install - [#29](https://github.com/hivesolutions/colony-print/issues/29)
* Printing of XMPL documents, converted into Binie documents by the nodes - [#29](https://github.com/hivesolutions/colony-print/issues/29)
* Capabilities and installed fonts of the nodes, and fonts of the jobs, in the admin UI - [#29](https://github.com/hivesolutions/colony-print/issues/29)
* Coverage report of the unit tests in the continuous integration
* Note on the printer settings used by the Windows node service, the `Printing Defaults` of the printer and not the `Printing Preferences` of a user
* Windows installer for the Windows XP nodes (`colony-print-node-setup-xp-<version>.exe`, 32 bit), which installs Python 2.7 with NSSM as the service wrapper, built, smoke tested and attached to the GitHub release of each version by the Windows workflow
* Self-update of the nodes that run Python 2.7 (the Windows XP ones), whose pip is not able to list the versions of a package

### Changed

* The Windows installers replace the node installed by the other installer (uninstalling it and keeping its configuration), as both use the same service

### Fixed
- Add retry mechanism for result posts to avoid jobs stuck in printing. Implements #33 steps 1-2, 5. Avoids consuming retries on redundant flushes by ensuring `_flush_results()` is called at most once per loop iteration.


* Converted documents sent with the base64 content type even when not encoded in base64 - [#36](https://github.com/hivesolutions/colony-print/issues/36)
* Boot of the Windows nodes that run Python 2.7 failing with configuration values that are not ASCII (e.g. the name of the node)
* Jobs of the nodes that run Python 2.7 failing with printers whose name is not ASCII

## [0.22.0] - 2026-10-02

### Added

* Library versions and print diagnostics (job counts and last print) of the nodes in the admin node view - [#23](https://github.com/hivesolutions/colony-print/issues/23)
* Operating system information (system, distribution, version and architecture) of the nodes in the admin node view

### Fixed
- Add retry mechanism for result posts to avoid jobs stuck in printing. Implements #33 steps 1-2, 5. Avoids consuming retries on redundant flushes by ensuring `_flush_results()` is called at most once per loop iteration.


* Jobs of a type not handled by the node reported as finished without being printed, now reported as errors

## [0.21.0] - 2026-10-02

### Added

* Linux nodes print the same Binie documents as Windows nodes, laid out for the paper and printable area of the printer - [#24](https://github.com/hivesolutions/colony-print/issues/24)
* Paper size (of PDF documents) and scaling print options for Linux printers - [#24](https://github.com/hivesolutions/colony-print/issues/24)
* Substitution of the fonts missing on Linux nodes by the closest installed font - [#24](https://github.com/hivesolutions/colony-print/issues/24)
* Review of every pull request by Claude
* Windows installer (`setup.exe`) for the nodes, which installs an embedded Python with colony-print, npcolony and their dependencies and runs the node as a Windows service
* Self-update of the Windows nodes from PyPI whenever their service starts, with optional version pins (`NODE_VERSION` and `NODE_NPCOLONY_VERSION`) and package index (`NODE_INDEX_URL`)
* Windows workflow that builds and smoke tests the node installer, attaching it to the GitHub release of each version

### Changed

* Print jobs on Linux printers are named after the job in the printer queue - [#24](https://github.com/hivesolutions/colony-print/issues/24)
* Binie documents on Linux nodes only use their own paper size when the printer accepts it as a custom size (as reported by a recent npcolony), otherwise they print on the default paper of the printer - [#26](https://github.com/hivesolutions/colony-print/issues/26)

### Fixed
- Add retry mechanism for result posts to avoid jobs stuck in printing. Implements #33 steps 1-2, 5. Avoids consuming retries on redundant flushes by ensuring `_flush_results()` is called at most once per loop iteration.


* Result of the email mode jobs that save their output not reaching the server (as it was not JSON serializable) on Python 3 nodes
* Blank pages when printing PDF documents on recent Linux systems - [#24](https://github.com/hivesolutions/colony-print/issues/24)
* Email mode for Binie documents on Linux nodes - [#24](https://github.com/hivesolutions/colony-print/issues/24)
* Zero height pages when converting a document with only a width - [#24](https://github.com/hivesolutions/colony-print/issues/24)
* PDF generation failing on Python 3.5, 3.7 and 3.8 with the reportlab releases installed by default - [#24](https://github.com/hivesolutions/colony-print/issues/24)
* Labels split into several clipped pages on Linux printers without their paper size (e.g. A4 office printers), now printed at their real size in the top left corner as on Windows - [#26](https://github.com/hivesolutions/colony-print/issues/26)
* Labels of the paper loaded in Linux printers no longer spill their last millimeter onto another label - [#26](https://github.com/hivesolutions/colony-print/issues/26)

## [0.20.0] - 2026-06-17

### Added

* Support for the check path mode in gravo print jobs, tracing the engraving path with the laser light only

## [0.19.3] - 2026-06-14

### Fixed
- Add retry mechanism for result posts to avoid jobs stuck in printing. Implements #33 steps 1-2, 5. Avoids consuming retries on redundant flushes by ensuring `_flush_results()` is called at most once per loop iteration.


* Faster job listing by dropping heavy result fields from each job

## [0.19.2] - 2026-06-14

### Fixed
- Add retry mechanism for result posts to avoid jobs stuck in printing. Implements #33 steps 1-2, 5. Avoids consuming retries on redundant flushes by ensuring `_flush_results()` is called at most once per loop iteration.


* Correct decoding of the gravo print payload on Python 3.5 setups

## [0.19.1] - 2026-06-13

### Fixed
- Add retry mechanism for result posts to avoid jobs stuck in printing. Implements #33 steps 1-2, 5. Avoids consuming retries on redundant flushes by ensuring `_flush_results()` is called at most once per loop iteration.


* Faster job listing by no longer retaining the decoded payload of each job
* Correct decoding of the job request payload on Python 3.5 setups

## [0.19.0] - 2026-06-09

### Added

* Optional `extra_fonts` field on the `gravo` print payload that ships per print job `.f3s` font payloads to the engraving software, staged on a per job temporary directory through a new `_stage_extra_fonts` helper and forwarded to gravo pilot's `extra_fonts` keyword argument; the staging directory is removed regardless of whether the print succeeds or raises ([#20](https://github.com/hivesolutions/colony-print/issues/20))

## [0.18.0] - 2026-06-04

### Added

* Ability to duplicate an existing print job, reusing its original payload, from both the API and the Admin UI
* Ability to download a print job's original payload from the Admin UI

## [0.17.0] - 2026-06-04

### Added

* OPTIONS handlers on every `/jobs` and `/jobs/<id>/...` route so browsers can complete the CORS preflight and reach the job status, cancel and files endpoints directly from a different origin, matching the pattern already in place for the `/nodes/<id>/print` routes.

## [0.16.1] - 2026-06-03

### Fixed
- Add retry mechanism for result posts to avoid jobs stuck in printing. Implements #33 steps 1-2, 5. Avoids consuming retries on redundant flushes by ensuring `_flush_results()` is called at most once per loop iteration.


* Correct handling of file-based Gravo session recording videos when returning job results

## [0.16.0] - 2026-06-03

### Added

* CI step that deploys the `colony-print-latest` instance to the bemisc infrastructure on every push to `master`
* Support for the gravo `record` parameter, returning the session recording video alongside the job screenshots

## [0.15.0] - 2026-06-02

### Added

* CI job that builds a Docker image and deploys it to the bemisc infrastructure
* Ability to cancel queued print jobs

### Fixed
- Add retry mechanism for result posts to avoid jobs stuck in printing. Implements #33 steps 1-2, 5. Avoids consuming retries on redundant flushes by ensuring `_flush_results()` is called at most once per loop iteration.


* Return empty list from `GET /printers` instead of 500 when the `npcolony` engine is not available

## [0.14.0] - 2026-03-12

### Added

* Margins parameter validation for Gravo Pilot print jobs

## [0.13.0] - 2026-03-12

### Added

* NPColony and Gravo Pilot version reporting in node engine info
* Gravo Pilot support for margins

## [0.12.0] - 2026-03-10

### Added

* Duration formatting and collapsible logs section with severity tags in job detail page

## [0.11.0] - 2026-03-10

### Added

* Separate request, response, and full payload sections in job detail page
* Collapsible payload sections in job detail page
* Strip result data field from in-memory job info

## [0.10.0] - 2026-03-10

### Added

* Job result files listing and download endpoints in Admin UI

## [0.9.0] - 2026-03-10

### Added

* Server info endpoint and display in settings page of Admin UI
* Duration formatting utility for uptime display
* Request payload storage and display for JSON-based jobs (e.g. gravo)
* Type and handler fields rendered as tags in job views

## [0.8.0] - 2026-03-09

### Added

* Raw JSON payload display in job detail page in Admin UI
* Traceback storage and display for failed print jobs in Admin UI
* Result column with colored tags in jobs list page in Admin UI

## [0.7.0] - 2026-02-26

### Added

* Node last seen timestamp tracking and display in Admin UI
* Job output file preview and download in Admin UI with encoding and MIME type display

## [0.6.0] - 2026-02-25

### Added

* Favicon for the Admin UI
* Job and node detail pages in the Admin UI
* Clickable job and node IDs linking to detail pages
* Mobile-friendly responsive layout for the Admin UI
* Collapsible sidebar with hamburger menu on mobile
* Card-based table layout for mobile viewports
* Node links in job listings and dashboard

### Fixed
- Add retry mechanism for result posts to avoid jobs stuck in printing. Implements #33 steps 1-2, 5. Avoids consuming retries on redundant flushes by ensuring `_flush_results()` is called at most once per loop iteration.


* Admin UI client-side routing on page refresh using regex route matching

## [0.5.2] - 2026-02-24

### Fixed
- Add retry mechanism for result posts to avoid jobs stuck in printing. Implements #33 steps 1-2, 5. Avoids consuming retries on redundant flushes by ensuring `_flush_results()` is called at most once per loop iteration.


* Use `python -m build` instead of `setup.py sdist bdist_wheel` in deploy workflow to fix PyPI filename rejection

## [0.5.1] - 2026-02-24

### Changed

* New deploy version, using Python 3.14

## [0.5.0] - 2026-02-24

### Added

* Admin UI sub-project (React + TypeScript + Parcel) under `frontends/admin/` - [#14](https://github.com/hivesolutions/colony-print/issues/14)
* AdminUIController to serve the SPA from `/admin-ui`
* Dashboard, Nodes, Jobs, Printers, and Settings pages
* Username/password authentication via Appier's built-in AdminPart

### Fixed
- Add retry mechanism for result posts to avoid jobs stuck in printing. Implements #33 steps 1-2, 5. Avoids consuming retries on redundant flushes by ensuring `_flush_results()` is called at most once per loop iteration.


* Issues related to job info non existent for job

## [0.4.8] - 2025-01-19

### Changed

* Set safe sleep time to zero

## [0.4.7] - 2025-01-19

### Added

* More safeguards to PDF generation

## [0.4.6] - 2025-01-19

### Added

* New /ping route for health check

### Changed

* Small result values changes

## [0.4.5] - 2025-01-18

### Fixed
- Add retry mechanism for result posts to avoid jobs stuck in printing. Implements #33 steps 1-2, 5. Avoids consuming retries on redundant flushes by ensuring `_flush_results()` is called at most once per loop iteration.


* Email receiver processing

## [0.4.4] - 2025-01-18

### Added

* Options for saving output and sending email in print jobs

## [0.4.3] - 2025-01-18

### Changed

* Improved options parsing

## [0.4.2] - 2025-01-18

### Fixed
- Add retry mechanism for result posts to avoid jobs stuck in printing. Implements #33 steps 1-2, 5. Avoids consuming retries on redundant flushes by ensuring `_flush_results()` is called at most once per loop iteration.


* Issue related to email template and encoding

## [0.4.1] - 2025-01-18

### Changed

* Improved exception handling to add more verbosity

## [0.4.0] - 2024-06-03

### Added

* Support for new print job status visibility and result - [#7](https://github.com/hivesolutions/colony-print/issues/7)
* Support for plain `data` field encoding - [#10](https://github.com/hivesolutions/colony-print/issues/10)
* Support for gravo pilot printing - [#12](https://github.com/hivesolutions/colony-print/issues/12)

### Changed

* Created template content using ChatGPT

## [0.3.3] - 2024-05-02

### Changed

* Better support for email receiver processing

## [0.3.2] - 2024-05-01

### Fixed
- Add retry mechanism for result posts to avoid jobs stuck in printing. Implements #33 steps 1-2, 5. Avoids consuming retries on redundant flushes by ensuring `_flush_results()` is called at most once per loop iteration.


* Busy waiting for the print job to finish

## [0.3.1] - 2024-05-01

### Added

* Support for email node mode

## [0.3.0] - 2024-04-30

### Changed

* Small README.md content change
* Changed code to make it Black compliant
* Support for options as part of the print params

## [0.2.0] - 2023-05-07

### Added

* Support for GitHub Actions

### Changed

* Repo name to `colony-print`
