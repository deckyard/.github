<p align="center">
  <img src="https://raw.githubusercontent.com/deckyard/.github/main/profile/deckyard.svg" width="128" height="128" alt="Deckyard">
</p>

# Deckyard - community decks for Jennifer

Deckyard is a home for **decks** - libraries for the
[Jennifer](https://github.com/jennifer-language/jennifer) language - that are
maintained by the community. It is **not part of the Jennifer project**: the
project ships the language and its standard library, and Deckyard looks after
the decks around it.

Deckyard is **community-based, but curated**. The `@deckyard` scope is a
collection held to a high standard, not an open shelf: a deck joins only after
review, and only when it meets every requirement below and keeps meeting them.

- a named maintainer who uses what the deck wraps;
- a test suite that runs in CI without accounts or network, and checks of the
  requests a client sends, not only of the answers it parses;
- documentation that CI checks against the code, with every export in a
  cheatsheet;
- strict input validation, typed errors and a size cap and deadline on
  everything read from outside;
- the shared Deckyard CI layer, so a fix to how decks are built and checked
  reaches every deck at once.

Smaller decks that meet the same requirements but serve a narrower audience
live in Deckyard's sister organisation, [Skiffyard](https://github.com/skiffyard).

## Decks

| # | Deck | What it does |
|--:|---|---|
| 1 | [`@deckyard/abif`](https://github.com/deckyard/deck-abif) | Applied Biosystems ABIF files: Sanger traces (.ab1), fragment-analysis runs (.fsa) and 3500 HID runs (.hid), with traces, dyes, base calls and run metadata |
| 2 | [`@deckyard/anthropic`](https://github.com/deckyard/deck-anthropic) | A client for Anthropic's Claude Messages API: tool use, thinking, prompt caching, token counting and message batches |
| 3 | [`@deckyard/astm`](https://github.com/deckyard/deck-astm) | The ASTM protocol of clinical lab instruments (CLSI LIS01-A2 / LIS02-A2): results, orders and host queries over TCP or serial |
| 4 | [`@deckyard/bioinformatics`](https://github.com/deckyard/deck-bioinformatics) | Sequence manipulation for DNA, RNA and protein |
| 5 | [`@deckyard/cloudstorage`](https://github.com/deckyard/deck-cloudstorage) | One file API over Koofr, Seafile, OneDrive, WebDAV and S3: put, get, listDir, stat, exists, mkdirAll, remove, move and copy |
| 6 | [`@deckyard/codehost`](https://github.com/deckyard/deck-codehost) | One API over GitHub, GitLab and Forgejo: repositories, issues, pull and merge requests, releases, branches, tags, files and commit statuses |
| 7 | [`@deckyard/discord`](https://github.com/deckyard/deck-discord) | Discord webhooks and bot API: slash commands and buttons through the interactions endpoint, and gateway events for messages, reactions and members |
| 8 | [`@deckyard/docker`](https://github.com/deckyard/deck-docker) | A client for the Docker Engine API (and Podman's): containers, images, networks, volumes, exec and system |
| 9 | [`@deckyard/docs`](https://github.com/deckyard/deck-docs) | Read, edit and write word-processing documents: DOCX, ODT and RTF over one document model, with a doctree bridge |
| 10 | [`@deckyard/epub`](https://github.com/deckyard/deck-epub) | Read and write EPUB books: metadata, chapters, table of contents, images and styles |
| 11 | [`@deckyard/escl`](https://github.com/deckyard/deck-escl) | Network document scanners over eSCL (AirScan, Mopria): discovery, capabilities, scans to pages, files or PDF |
| 12 | [`@deckyard/exif`](https://github.com/deckyard/deck-exif) | Read, change and strip EXIF metadata in JPEG, PNG and WebP: tags, GPS, dates, thumbnails and privacy stripping |
| 13 | [`@deckyard/fhir`](https://github.com/deckyard/deck-fhir) | An HL7 FHIR R4 / R5 REST client: search with paging, versioned updates, transactions, operations, SMART backend services |
| 14 | [`@deckyard/forensicgenetics`](https://github.com/deckyard/deck-forensicgenetics) | STR match probabilities, kinship and paternity likelihood ratios, pedigrees, mtDNA / Y-STR lineage markers |
| 15 | [`@deckyard/forgejo`](https://github.com/deckyard/deck-forgejo) | Forgejo REST API (Codeberg or self-hosted): repositories, issues, pull requests, releases with assets, files |
| 16 | [`@deckyard/frigate`](https://github.com/deckyard/deck-frigate) | Frigate NVR REST API: events, review items, recordings, clips and snapshots, exports, camera switches, config and stats |
| 17 | [`@deckyard/fsm`](https://github.com/deckyard/deck-fsm) | Finite state machines: guards, hooks, definition checks, TOML/YAML/JSON loading, Mermaid and Graphviz diagrams |
| 18 | [`@deckyard/gemini`](https://github.com/deckyard/deck-gemini) | A client for the Google Gemini API: generate content with tools, structured output and thinking, embeddings, files, context caching |
| 19 | [`@deckyard/geo`](https://github.com/deckyard/deck-geo) | GPX, KML, KMZ, GeoJSON and GML over one point model, with geodesy, track statistics, geohashes and map tiles |
| 20 | [`@deckyard/git`](https://github.com/deckyard/deck-git) | Git repositories through the git command line: status, history, branches and remotes, hardened for untrusted input |
| 21 | [`@deckyard/github`](https://github.com/deckyard/deck-github) | A client for the GitHub REST and GraphQL API: repositories, issues, pull requests, releases with assets, branches, tags, files and Actions |
| 22 | [`@deckyard/gitlab`](https://github.com/deckyard/deck-gitlab) | A client for the GitLab REST and GraphQL API: projects, issues, merge requests, pipelines, releases, branches, tags and files |
| 23 | [`@deckyard/gotify`](https://github.com/deckyard/deck-gotify) | Push notifications to a Gotify server |
| 24 | [`@deckyard/hl7`](https://github.com/deckyard/deck-hl7) | HL7 v2 messages: parse, read and build with terser paths, acknowledgements, and an MLLP client and server |
| 25 | [`@deckyard/influxdb`](https://github.com/deckyard/deck-influxdb) | InfluxDB 1.x, 2.x and 3.x: line-protocol writes, InfluxQL and Flux queries |
| 26 | [`@deckyard/jellyfin`](https://github.com/deckyard/deck-jellyfin) | A client for the Jellyfin media server: libraries, search, resume and next up, played marks, images, users, tasks, sessions |
| 27 | [`@deckyard/jsonpath`](https://github.com/deckyard/deck-jsonpath) | RFC 9535 JSONPath queries, checked against the official compliance test suite |
| 28 | [`@deckyard/jsonschema`](https://github.com/deckyard/deck-jsonschema) | Validate JSON values against JSON Schema draft 2020-12, checked against the official test suite |
| 29 | [`@deckyard/koofr`](https://github.com/deckyard/deck-koofr) | A client for the Koofr cloud storage API: mounts, files, search, public links, receivers and the trash |
| 30 | [`@deckyard/llm`](https://github.com/deckyard/deck-llm) | One chat API over OpenAI, Anthropic and Gemini: neutral requests, replies, tool loops, streaming and one error type |
| 31 | [`@deckyard/mactelnet`](https://github.com/deckyard/deck-mactelnet) | MAC-Telnet: a RouterOS console by MAC address, to bootstrap a router with no IP |
| 32 | [`@deckyard/magick`](https://github.com/deckyard/deck-magick) | Image processing through the ImageMagick 7 command line, with safe defaults for untrusted images |
| 33 | [`@deckyard/mikrotik`](https://github.com/deckyard/deck-mikrotik) | The MikroTik RouterOS API: commands, queries and /listen streams over TCP or api-ssl |
| 34 | [`@deckyard/money`](https://github.com/deckyard/deck-money) | Exact currency amounts in minor units: ISO 4217 currencies, rounding modes, allocation, exchange |
| 35 | [`@deckyard/mp3`](https://github.com/deckyard/deck-mp3) | ID3v2.2/2.3/2.4 and ID3v1.1 tags, artwork, MPEG frame and VBR analysis, M3U/M3U8 playlists |
| 36 | [`@deckyard/ngs`](https://github.com/deckyard/deck-ngs) | Streaming NGS file formats, read QC, interval arithmetic and pipeline orchestration |
| 37 | [`@deckyard/oauthext`](https://github.com/deckyard/deck-oauthext) | Vendor OAuth2 over the bundled `oauth` module: Google and Microsoft presets, Google service accounts |
| 38 | [`@deckyard/onedrive`](https://github.com/deckyard/deck-onedrive) | OneDrive and SharePoint document libraries through Microsoft Graph: files, uploads, delta, sharing, versions |
| 39 | [`@deckyard/onvif`](https://github.com/deckyard/deck-onvif) | IP cameras and NVRs over ONVIF: discovery, device, media streams and snapshots, PTZ, imaging and events |
| 40 | [`@deckyard/openai`](https://github.com/deckyard/deck-openai) | A client for OpenAI-compatible APIs (OpenAI, Ollama, vLLM, OpenRouter, Azure): chat with tools and structured output, embeddings, models |
| 41 | [`@deckyard/prometheus`](https://github.com/deckyard/deck-prometheus) | Prometheus metrics in the text exposition format, and queries against its HTTP API |
| 42 | [`@deckyard/protobuf`](https://github.com/deckyard/deck-protobuf) | Protocol Buffers by schema: descriptors from a FileDescriptorSet, messages as canonical ProtoJSON |
| 43 | [`@deckyard/proxmox`](https://github.com/deckyard/deck-proxmox) | A client for the Proxmox VE API: guests, power, snapshots, storage and tasks |
| 44 | [`@deckyard/routeros`](https://github.com/deckyard/deck-routeros) | A friendly layer over the MikroTik RouterOS API |
| 45 | [`@deckyard/seafile`](https://github.com/deckyard/deck-seafile) | A client for the Seafile Web API: libraries, files, links, trash, tokens and search |
| 46 | [`@deckyard/sealbox`](https://github.com/deckyard/deck-sealbox) | One-call encryption formats on top of `crypto`: sealed boxes, encrypt-then-MAC, Fernet |
| 47 | [`@deckyard/sheets`](https://github.com/deckyard/deck-sheets) | ODS, XLSX and Gnumeric over one cell model, with a CSV bridge |
| 48 | [`@deckyard/slack`](https://github.com/deckyard/deck-slack) | Post messages to Slack through an Incoming Webhook |
| 49 | [`@deckyard/statfiles`](https://github.com/deckyard/deck-statfiles) | Readers for SPSS, Stata and SAS data files: .sav, .zsav, .por, .dta, .xpt and .sas7bdat with value labels and missing codes |
| 50 | [`@deckyard/statsd`](https://github.com/deckyard/deck-statsd) | StatsD over UDP: counters, gauges, timings and sets, with DogStatsD tags and batching |
| 51 | [`@deckyard/synology`](https://github.com/deckyard/deck-synology) | Synology DSM Web API: File Station, virtual machines, users and shares, administration, Container Manager |
| 52 | [`@deckyard/telegram`](https://github.com/deckyard/deck-telegram) | A Telegram Bot API client |
| 53 | [`@deckyard/unraid`](https://github.com/deckyard/deck-unraid) | A client for the Unraid GraphQL API: array, disks, shares, Docker containers, VMs, notifications |
| 54 | [`@deckyard/vies`](https://github.com/deckyard/deck-vies) | EU VAT number validation through the European Commission's VIES service, with offline syntax checks and a consultation number as proof |
| 55 | [`@deckyard/virtualbox`](https://github.com/deckyard/deck-virtualbox) | Oracle VirtualBox 7 through VBoxManage: machines, power, snapshots, clones, OVA import and export, guest control |
| 56 | [`@deckyard/vmware`](https://github.com/deckyard/deck-vmware) | A client for the vSphere Automation REST API of vCenter: inventory and VM power |

Each deck's README links its documentation and says which Jennifer version it
needs.

## Using a deck

Decks are installed with [jvc](https://jvc.jennifer-lang.dev/), Jennifer's
package manager:

```sh
jvc add @deckyard/geo
```

```jennifer
import "@deckyard/geo/" as geo;
```

## Publishing your own deck

You do not need Deckyard to release a deck. Put it in a public GitHub
repository, claim the scope matching your GitHub username (or one of your
organisations), tag the release with the manifest's version and publish it to
the [registry](https://registry.jennifer-lang.dev) with jvc:

```sh
jvc login
jvc claim yourname
git tag 0.1.0 && git push origin 0.1.0
jvc publish
```

`jvc publish` runs the same local quality gate (lint, tests, docblocks) and
publishes the tagged commit; anyone can then `jvc add @yourname/yourdeck`.
That is the right path for most decks, and where every new deck starts. A
deck is promoted to `@deckyard` only when it has a noticeable user base,
recently, and the current Deckyard maintainers vote for it.

A smaller deck that meets the same technical requirements, but serves a
narrower audience, has a home in [Skiffyard](https://github.com/skiffyard),
Deckyard's sister organisation for small decks: one maintainer's review is
enough to join it, and a deck there that gathers users can be promoted to
Deckyard later.

## Getting involved

Every deck welcomes co-maintainers, and some are looking for one - see the
`help wanted` label. Fixes, tests and documentation are welcome everywhere.
[IDEAS.md](https://github.com/deckyard/.github/blob/main/IDEAS.md) collects
ideas for new decks and for changes to existing ones.
[CONTRIBUTING.md](https://github.com/deckyard/.github/blob/main/CONTRIBUTING.md)
explains how a deck is maintained, how a deck is promoted to Deckyard, and
what happens to a deck that loses its maintainer.

Report a security problem privately through the deck's **Security** tab, not as
a public issue.

## Trademarks

Third-party product and company names on this page and in the decks may be
trademarks of their respective owners;
[docs/trademarks.md](https://github.com/jennifer-language/jennifer/blob/main/docs/trademarks.md)
lists the ones the Jennifer docs name. Deckyard is an independent project,
not affiliated with, sponsored or endorsed by any of them.
