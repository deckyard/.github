# Deck ideas

Ideas for new decks and for changes to existing ones. An idea leaves this
page when its deck is published or when it is turned down; the
[registry](https://registry.jennifer-lang.dev/) lists the published decks. A
deck's design notes live in its own repository (`docs/design.md`).

Most service decks are thin clients over core `http` / `rest` and `json`: a
login or token step, a generic `call` and a few conveniences, never a fat
typed wrapper. Where an idea needs something the interpreter does not have
yet, it names the core gap, and the entry in Jennifer's
[roadmap](https://github.com/jennifer-language/jennifer/blob/main/docs/roadmap.md)
once there is one.

- [New decks](#new-decks)
  - [Cloud and SaaS](#cloud-and-saas)
  - [Clusters and HPC](#clusters-and-hpc)
  - [Crypto and tokens](#crypto-and-tokens)
  - [Documents and data formats](#documents-and-data-formats)
  - [Downloads and torrents](#downloads-and-torrents)
  - [Genetics](#genetics)
  - [Home and LAN devices](#home-and-lan-devices)
  - [Mail](#mail)
  - [Money and payments](#money-and-payments)
  - [Remote access](#remote-access)
- [Changes to existing decks](#changes-to-existing-decks)

## New decks

### Cloud and SaaS

| Deck | Idea |
| ---- | ---- |
| `alexa` | Custom Alexa skills served from a `web` app, with an HTTPS endpoint instead of AWS Lambda: `skill(applicationId)` with `onLaunch`, `onIntent(name, handler)` and `onSessionEnded`, and `serveSkill(ctx)` doing Amazon's request check before anything is parsed. The check: the `SignatureCertChainUrl` must be `https://s3.amazonaws.com/echo.api/...` (port 443, normalised path); the chain is fetched (and cached) and verified, valid now, with `echo-api.amazon.com` in the SAN (**core gap:** core has no certificate-chain verification, only `crypto.verify` over a known key); `Signature-256` is verified over the raw body with RSA-SHA256 (`crypto.verify`); the request timestamp must be within 150 s; the skill's application id must match. Response builders for plain and SSML speech, reprompts, simple and standard cards, session attributes and ending the session; slot values with their entity-resolution ids; dialog delegation later. Second step: Proactive Events (notifications from Amazon's fixed schemas, never free text, user permission, Login with Amazon client credentials through `oauthext`) and the Reminders API. Out: smart home skills (they need an AWS Lambda endpoint) and the unofficial "post a message to my Echo" services. Check against Amazon's current documentation first; Alexa is being reworked around Alexa+. Tests with signed request fixtures and a local test CA standing in for the chain. |
| `aws` | A **generic** AWS client, not per-service wrappers: one entry point per wire protocol - JSON 1.0 / 1.1 (`X-Amz-Target`: DynamoDB, SQS, KMS, Secrets Manager, CloudWatch Logs), Query (form `Action=`, XML responses: STS, SNS, SES v1), REST-JSON / REST-XML (Lambda, SES v2, Route 53) - plus region and endpoint resolution and thin conveniences for the common services (DynamoDB's attribute-value encoding among them). Credentials from static keys, the `AWS_*` variables, `~/.aws/credentials` (a small INI reader), session tokens, STS `AssumeRole` and EC2 IMDSv2; IAM Identity Center later. **Core gap:** SigV4 signing is private to core `s3` and pinned to the `s3` service; `s3` would export an `s3.sign` taking the service, beside `s3.presign`. Tested against the published SigV4 vectors and LocalStack. |
| `firebase` | Firebase over its REST surfaces: Auth ID-token verification (`jwt.verifyJwks` against the securetoken JWKS, with the `iss` / `aud` / `sub` / `auth_time` checks), Admin Auth user management (Identity Toolkit), FCM HTTP v1 push, Firestore REST (a converter between Jennifer values and Firestore's typed values; `runQuery`) and the Realtime Database. Server access through a service account (`oauthext.googleServiceAccount`). Realtime listeners later: Firestore's need gRPC; the Realtime Database's are server-sent events (core `sse`). Tested against the Firebase Emulator Suite. |
| `gdocs` | Google Workspace documents over their REST APIs: Docs (API v1: create, read the structural JSON, edit through `documents.batchUpdate` - text and styles, paragraphs, lists, tables, images, named ranges), Sheets (API v4: values in A1 notation, `spreadsheets.batchUpdate` for sheets, formats and formulas), and Drive (API v3: create, move, share, export to `.docx`, `.odt`, `.xlsx`, `.ods` and PDF, uploads that convert a local `.docx` / `.xlsx`). Slides later. Auth through `oauthext` (`googleServiceAccount`, or the `google` preset with a refresh token). With `@deckyard/sheets` and `@deckyard/docs`, a document is built locally and pushed, or pulled and converted. Backoff on `429` / `503`; the builder does the Docs index arithmetic (UTF-16 offsets, edits from the end). Tests against recorded responses. |
| `spotify` | The Spotify Web API (`https://api.spotify.com/v1`, JSON): catalog search and lookups (artists, albums, tracks), the user's library and playlists (paged through `next`), and remote control of the user's devices (now playing, play, pause, skip, queue, volume). Client credentials for the catalog; authorization code with PKCE and refresh-token rotation for user data (`oauthext`), the scopes asked per feature. Backoff on `429` with `Retry-After`. Metadata and control only, never audio. Constraints to check against Spotify's current terms first: playback control needs Premium, new apps start in a development mode limited to allow-listed users, some endpoints (recommendations, audio features) are closed to new apps, and the developer terms forbid storing content or training models on it. Tests against recorded responses. |
| `twilio` | The Twilio REST API: Basic auth (account SID and auth token), form-encoded requests, JSON responses paged through `next_page_uri`, conveniences for messages, calls and Verify. Webhooks verified by HMAC-SHA1 over the full URL plus the sorted POST parameters. Test credentials and magic numbers make it testable without charges. |

### Clusters and HPC

| Deck | Idea |
| ---- | ---- |
| `slurm` (`@skiffyard`) | The Slurm workload manager through its commands, on the login node or remote over `ssh` below (`BatchMode=yes`, the user's keys, agent, `~/.ssh/config` and jump hosts; a ControlMaster socket the user opened for clusters that ask for a one-time password at every login; host keys never accepted by the deck). One run-an-argv layer under both backends, faked in the tests by `ssh`, `sbatch`, `squeue` and `sacct` scripts replaying recorded output. A job spec as a struct (script, partition, time, nodes, tasks, CPUs per task, memory, `gres`, output and error files, environment) rendered into the `#SBATCH` header, refusing newlines in any value; every value sent through `ssh` quoted by that deck. `submit` (`sbatch --parsable`), `status` (`squeue --json`, `sacct --json` from Slurm 21.08; `--parsable2` with fixed fields before), `wait` by polling with backoff (never `sbatch --wait`, which holds the session for the job's lifetime), the final state from `sacct`, or `scontrol show job` on clusters without accounting (kept only minutes after the end); states COMPLETED, FAILED, CANCELLED, TIMEOUT, OUT_OF_MEMORY, NODE_FAIL, PREEMPTED and the `exit:signal` code as typed fields; `cancel`. A workspace on the shared filesystem the compute nodes see (`mktemp -d` under a configured base such as `$SCRATCH`), files sent and results fetched by pattern through `ssh`, and one call for the round trip: connect, upload, submit, wait, fetch, delete, with `scancel` and the workspace removed on any error (kept on request, for debugging). Job arrays, dependencies (`afterok`) and a `slurmrestd` backend (JWT) later. `exec` and `fs`, default binary only. A CI run against a Slurm cluster in containers as an optional second gate. |

### Crypto and tokens

| Deck | Idea |
| ---- | ---- |
| `cose` | COSE (RFC 9052 / 9053) on core `cbor` and `crypto`: `COSE_Sign1` / `COSE_Sign`, `COSE_Mac0` / `COSE_Mac`, `COSE_Encrypt0` / `COSE_Encrypt`, the protected header as a bstr and the `Sig_structure` / `MAC_structure` / `Enc_structure` built byte-exact; `COSE_Key` and key sets with int labels (`setIntKey`). Algorithms core already has: ES256 / ES384 (`crypto.sign` gives R\|\|S, as COSE wants), EdDSA (Ed25519), PS256.., HMAC 256/64.., A128GCM.., ChaCha20/Poly1305, `direct` and direct+HKDF (`deriveKey`), A128KW.. (RFC 3394 in `.j` over `"aes-ecb-nopad"`). CWT (RFC 8392) claims with the same checks as `jwt.verify` (`exp nbf iss aud`, one pinned algorithm) would come next. Core gaps: `cbor` refuses tags other than 0 / 1 (and the bignum and self-describe tags), so COSE's own tags (16-18, 96-98, CWT's 61) and tags inside a payload wait for [M33.12](https://github.com/jennifer-language/jennifer/blob/main/docs/roadmap.md) (any tag); ECDH-ES / ECDH-SS need `crypto.agree` on the NIST curves, today X25519 only: [M33.11](https://github.com/jennifer-language/jennifer/blob/main/docs/roadmap.md). |
| `jose` | The JOSE parts core `jwt` leaves out: JWE (RFC 7516) compact and JSON serialisation with `RSA-OAEP` / `RSA-OAEP-256` (`crypto.wrap`), `dir`, `A128KW`.. (RFC 3394 in `.j`), `A128GCMKW`.., `PBES2-HS256+A128KW`.. (`deriveKey` pbkdf2), and content encryption `A128GCM`.. and `A128CBC-HS256`.. (`"aes-cbc"` plus HMAC, compared in constant time); general and flattened JWS JSON serialisation with several signatures, detached and unencoded payloads (RFC 7797); building JWKs from keys beyond `jwkPublic` (thumbprints come to core `jwt` in [M33.13](https://github.com/jennifer-language/jennifer/blob/main/docs/roadmap.md)). Nested JWT (sign then encrypt) on top of core `jwt`. Kept out of core `jwt` on purpose: JWE is a large surface with a history of traps (RSA1_5 padding oracles, invalid-curve ECDH, attacker-chosen PBES2 counts), so the deck refuses `RSA1_5` and `zip`, caps `p2c`, and fixes ship without an interpreter release. Same core gap as `cose` for `ECDH-ES` on P-256 / P-384 ([M33.11](https://github.com/jennifer-language/jennifer/blob/main/docs/roadmap.md)); ECDH-ES with X25519 (RFC 8037) works today. |

### Documents and data formats

| Deck | Idea |
| ---- | ---- |
| `pdfread` (name open) | Reads PDFs in pure `.j`, both binaries: trailer, xref tables and streams, object streams, incremental updates; Flate, LZW, ASCII85, ASCIIHex and RunLength filters with PNG / TIFF predictors; document info, XMP, page tree, outline; text through ToUnicode CMaps and the standard encodings; encrypted files (RC4 and AES, R2 to R6) with a password. Image streams handed over undecoded. A tagged PDF (a structure tree, as PDF/UA requires) maps onto a `doctree` through `toDoctree`, its roles (`H1`-`H6`, `P`, `L` / `LI`, `Table`, `Figure` with `Alt`, `Link`) to doctree kinds; an untagged PDF is refused, never guessed from font sizes and positions. Strict: a broken xref is an error; reconstruction, if ever, is a separate call. Caps on objects, nesting and stream sizes. RC4 and LZW from core `crypto` and `compress`. |
| `pdftools` | Reading and changing existing PDFs by driving qpdf (`--json`) and optionally poppler: info, merge, split, rotate, encrypt, linearize, text, render. Passwords through `--password-file`; `exec`, default binary only. |
| `tesseract` | OCR through the Tesseract CLI (the image on stdin): plain text, and words with boxes and confidences from its TSV output, hOCR and ALTO passed through, searchable-PDF output; language, page segmentation and engine modes, `-c` variables, `--list-langs`, the version checked against a supported range. A missing binary or language pack is a typed error; a non-zero exit carries stderr. Scanned PDFs pair with `pdftools`. `exec`, default binary only. |

### Downloads and torrents

| Deck | Idea |
| ---- | ---- |
| `torrent` | BitTorrent metadata only: strict bencode, v1 / v2 / hybrid `.torrent` read and create, info hashes, magnet links, piece verification, HTTP and UDP tracker announce and scrape. Never a peer client. |
| torrent client control (no name yet) | Drives a running Transmission, qBittorrent or Deluge over its RPC or Web API (add, progress, limits, remove), with `torrent` supplying hashes and magnet links. |

### Genetics

| Deck | Idea |
| ---- | ---- |
| `ansinist` (name open) | ANSI/NIST-ITL Type-18 DNA records, the standard for exchanging DNA profiles between agencies: read and write the traditional encoding (tagged fields, GS / RS / US separators) with the Type-1 header and Type-2 text; loci and allele calls to and from a `forensicgenetics` `Profile`. Other biometric record types out of scope; the NIEM XML encoding later. Strict reader with caps. |
| fragment analysis (no name yet) | Capillary-electrophoresis `.fsa` traces to called alleles over `abif`: baseline and pull-up, sizing against the lane standard, GeneMapper ID-X panels and bins, stutter filters, a `Profile` out. `.hid` traces are encrypted, so a 3500 lab needs `.fsa` or GeneMapper exports. Research and QC, not casework. |
| `scf` (name open) | The Staden package's open trace formats: SCF v2 / v3 read and written, ZTR read with its chunk compressions. Traces shaped like `abif`'s, so trace tools work on any vendor's Sanger data. Could be a module of `abif` instead. Pure `.j`, both binaries. |
| `strseq` (name open) | Forensic STR typing by sequencing: reads STRait Razor and FDSTools output, names sequence alleles in the ISFG nomenclature (bracketed repeats, STRNaming) and gives each its length-equivalent CE allele, so a sequenced profile compares with a capillary one; `Profile`s out. FASTQ through `ngs`; vendor exports (ForenSeq UAS) later. Research and QC, not casework. |

### Home and LAN devices

LAN appliances and servers, usually behind a self-signed certificate.

| Deck | Idea |
| ---- | ---- |
| `homeassistant` | Home Assistant with a long-lived token: REST (`/api/...`, bearer) for states, services, history and events; WebSocket (`/api/websocket`, an `auth` message first) for subscriptions and the registries, replies matched by id; a self-signed certificate is trusted through `websocket`'s `tlsOptions.caCert`. |
| `hoymiles` | Hoymiles microinverters through the DTU's local protocol: TCP 10081, a 10-byte `HM` header with CRC-16/MODBUS, a protobuf body, AES-128-GCM on newer firmware. Live data, power limit, on / off, at least 2 s between requests. The protobuf body through core `protobuf`; `net`. |
| `midea` | Midea-family appliances on the LAN: UDP discovery (6445 / 20086), then the V3 "8370" protocol on TCP 6444 around the AES-128-ECB + MD5 frame. First the air conditioner (`0xAC`) and dehumidifier (`0xA1`); token and key from one separate cloud call. `net`. |

### Mail

| Deck | Idea |
| ---- | ---- |
| `brevo` | Brevo API v3 (`api-key` header): transactional mail with templates and attachments, contacts, lists, double opt-in and campaigns. Paging by `limit` / `offset`. |
| `mailgun` | The Mailgun sending API: Basic auth `api:<key>`, US or EU region, `multipart/form-data` messages, events, suppressions; webhooks checked by HMAC-SHA256 in constant time with a maximum age. |
| `mailtrap` | Mailtrap Email Sending (bearer, JSON, templates) and the Email Testing sandbox, whose caught messages are read back to test other mail code in CI. |
| `resend` | The Resend API (bearer): emails with `Idempotency-Key`, batches of 100, scheduling, domains, contacts and broadcasts; Svix-style HMAC-SHA256 webhook signatures; backoff on `429`. |
| `sendgrid` | The SendGrid v3 mail API (no free plan): bearer auth, `/v3/mail/send` with personalizations, attachments and dynamic templates, Event Webhook verification. That signature is ECDSA P-256 in DER over a base64 DER key, while `crypto.verify` takes PEM and the JOSE `R||S` form, so the deck wraps the key and converts the signature with `asn1`. Testable through the API's sandbox mode. |

### Money and payments

| Deck | Idea |
| ---- | ---- |
| `finance` | Financial maths: time value of money in Excel's conventions (`npv`, `irr`, `xirr`, ...), amortisation schedules in `money.Money`, day counts, bond pricing, depreciation, Black-Scholes, returns and risk, one Newton / Brent solver. Depends on `@deckyard/money`; no capability. |
| `marketdata` | FX rates, economic series and prices from providers with an official API (ECB, FRED, Alpha Vantage, Twelve Data) behind one `Series` / `Quote` / `FxRate` model, values kept as the published decimal string. Throttled to free-tier caps, optional `flatdb` cache; `net`. |
| `paypal` | The PayPal REST API: OAuth2 client credentials (core `oauth.clientCredentials`) for a bearer token kept until it expires; live and sandbox hosts; Orders v2, Payments v2 (captures, refunds, authorizations), Subscriptions and Payouts; a `PayPal-Request-Id` per mutating call; PayPal's error object (`name`, `details[]`, `debug_id`) as a typed error. Webhooks verified through `verify-webhook-signature`. Testable with sandbox accounts. |
| `stripe` | The Stripe API: bearer auth, a pinned `Stripe-Version`, an `Idempotency-Key` per mutating call, paging through `has_more` / `starting_after`, Stripe's error object as typed errors. Requests are form-encoded with nested bracket keys (`line_items[0][price]=...`), so the deck carries a `json.Value` to bracket-form encoder. Webhook verification is in core (`webhook.stripeVerify`). Tested against `stripe-mock`. |

### Remote access

| Deck | Idea |
| ---- | ---- |
| `ssh` (`@deckyard`) | A driver for the system OpenSSH (`ssh`, `scp`), not an SSH implementation: the user's keys, agent, `~/.ssh/config`, `ProxyJump`, certificates, FIDO keys and Kerberos come from OpenSSH unchanged. A `Host` struct (destination, port, identity file, jump host, extra `-o` options) and `run(host, argv, opts?)`: the remote argv quoted for the remote shell word by word (`ssh` joins its arguments into one command line, so an unquoted value is a command), stdin, a timeout, exit code and streams in an `os.Result`; 255 (OpenSSH's own failure) told apart from the remote program's exit as a typed error. `BatchMode=yes` by default, so a password or host-key prompt fails instead of hanging; host keys checked against `known_hosts` and never accepted by the deck (`StrictHostKeyChecking=yes`, `accept-new` only on request). ControlMaster: `openMaster` / `closeMaster` on a socket in a private directory, so many calls share one login and a cluster that asks for a one-time password asks once (the user can open the master themselves and pass the socket). Files: `upload` / `download` of a directory as a tar stream through one connection (`tar` on both ends), `scp` for single files, a remote `mktemp -d` workspace removed by `cleanup`; size caps on what is fetched. Tests with a fake `ssh` that records its argv and replays answers, the quoting checked against a real `sh`; an optional gate against an `sshd` container. `exec` and `fs`, default binary only. Users: `virtualbox` first, whose `remote(prefix)` runs `VBoxManage` under an `["ssh", "user@host"]` prefix with its own `sh` quoting (`\` and `!` refused), a deadline that ends only the local client, no shared login and no test against a real `ssh`; the deck's quoting keeps virtualbox's rules, so moving `remote` onto it changes nothing a caller sees. Then `slurm`, `docker`'s `ssh://` addresses (below), and any deck that today can only reach a host's API. |

## Changes to existing decks

### `@deckyard/docker`: `ssh://` addresses

`client` refuses `ssh://user@host` with a hint, so a daemon elsewhere is
reached only through a tunnel the user builds or an https socket proxy.
Docker's own client takes `ssh://` (as `DOCKER_HOST` and contexts write it)
and runs `docker system dial-stdio` on the remote host over `ssh`, speaking
HTTP to the daemon through that process's stdin and stdout.

- **Over `@deckyard/ssh`:** the address parsed as Docker parses it
  (`ssh://[user@]host[:port][/socket]`), the login, host-key and
  ControlMaster rules from `ssh`; the remote host needs the `docker` CLI, as
  for Docker's client. `exec` joins the deck's `net`.
- **Core gap:** `http` speaks over TCP only, neither over a Unix socket (the
  same gap as `unix://`) nor over a child process's pipes:
  [M33.16](https://github.com/jennifer-language/jennifer/blob/main/docs/roadmap.md)
  (a child's stdin and stdout as a `net.Conn`) and
  [M33.17](https://github.com/jennifer-language/jennifer/blob/main/docs/roadmap.md)
  (`http` over a `unix:` socket, and `http.connectOver` a given
  connection). `unix://` needs only M33.17.
- **Not a forwarded loopback port** (`ssh -L 127.0.0.1:N:/var/run/docker.sock`)
  as the default, although it works today through the `tcp://` path: the
  daemon's socket is root on the remote host, and a loopback port gives that
  to every local user. At most an opt-in for a single-user machine, named as
  such.
- **Tests:** a fake `ssh` that runs a stub `dial-stdio` answering recorded
  daemon responses; the address parser against Docker's forms.
- **Wait for** the `ssh` deck and Jennifer 0.32.0 (M33.16, M33.17).
