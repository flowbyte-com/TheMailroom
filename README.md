![TheMailroom](docs/THEMAILROOM.jpg)

# TheMailroom

> Secure, provider-agnostic IMAP/SMTP MCP server for AI agents.

TheMailroom is an [MCP](https://modelcontextprotocol.org) (Model Context Protocol)
server that lets AI agents work with email accounts over standard `IMAP4rev1`
and `SMTP`. It is designed to be:

- **Secure by default** — read-only unless explicitly enabled; no credentials
  in tool responses, logs, errors or repository files.
- **Provider-independent** — works with any IMAP/SMTP server. Provider
  plugins are not part of the design.
- **Compact and testable** — every protocol backend has a mocked
  counterpart; integration tests run in-process.

## Status

**Phase 1 (Foundation)** is implemented on `main`:

- MCP server over stdio using the official
  [`modelcontextprotocol/go-sdk`](https://github.com/modelcontextprotocol/go-sdk).
- Tool surface: read-only `list_accounts`, `list_mailboxes`,
  `list_messages`, `read_message`, `search_messages`, plus
  authenticated `send_message` (Phase 2.3, merged as PR #12).
- `list_accounts` reports the limits the server actually enforces,
  including the effective list and search scan budget under
  `limits.max_list_scan_messages`.
- A message summary reports `has_attachments` only when the backend
  determined it. The IMAP list and search paths fetch envelopes only,
  so they omit the field rather than assert `false`; `read_message`
  returns the parsed attachment list, which is authoritative.
- YAML configuration with credential-via-command (`pass`, `secret-tool`).
- Permission and limit enforcement server-side.
- An in-memory backend (loads `.eml` files) for tests and local
  development.

**Phase 2 (Mail functionality)** is implemented through Phase 2.3;
production hardening remains future work. **Phase 2.1**
(read-only IMAP correctness + MIME reading) is merged on `main`
(PR #3), and all three **Phase 2.2** priorities are complete:
protocol-level IMAP literal-size enforcement (PR #5), IMAP search
correctness (PR #6), and secure inbound attachment retrieval (PR #8).
The Phase 2.2 documentation closeout is merged as PR #9.

**Phase 2.3 (Outbound submission)** implementation and documentation
closeout are complete on `main`. PR 1 added conditional SMTP
configuration validation, the recipient policy, the confined outbound
attachment resolver, and safer `list_accounts` output. PR 2 added the
standalone, bounded MIME composer. PR 3 added authenticated SMTP
submission and the `send_message` tool. PR 4 was the documentation-only
closeout.

| PR | Scope | Squash commit |
|---|---|---|
| #10 | Outbound security foundations | `bf3618f247928ea1f1d2c687aac1cffd96a89070` |
| #11 | Bounded MIME composer | `ab928c3a33ac5b760ca714c6f915fcbfe4366212` |
| #12 | Authenticated SMTP submission and `send_message` | `d1ecf774809681b2795a01f91182eec15a4b2f3f` |
| #13 | Documentation closeout | `a4851e9159af63026e5593f30988c114d7117261` |

Reply/forward, mailbox mutation and automatic Sent copies remain
future work. The controlled Purelymail smoke-test campaign was executed
on 2026-10-21 and passed. It exercised authenticated SMTP/TLS, MIME and
attachment delivery, Bcc privacy, Message-ID/IMAP interoperability and
preflight controls; the authoritative record and qualifications are in
[`docs/LIVE_SMTP_SMOKE_TEST.md`](docs/LIVE_SMTP_SMOKE_TEST.md). The
campaign is interoperability/smoke-test evidence, not exhaustive
security testing or production certification. Phase 2.3 is not a
production-hardened outbound system; the plan and explicit limitations
are in [`docs/PHASE2.3.md`](docs/PHASE2.3.md).

TheMailroom is a **development milestone, not a
production-hardened release**. The IMAP literal-size
pre-allocation vulnerability is fixed, but the fix depends on a
fork of go-imap that must still be upstreamed or replaced (see
[`docs/PHASE2_DESIGN.md`](docs/PHASE2_DESIGN.md) §8). Inbound
attachment retrieval is merged (PR #8). MIME composition and
authenticated SMTP submission are implemented for `send_message` and
were exercised against Purelymail; production hardening remains
outstanding.

Phase 2.1 ships:

- IMAP4rev1 read-only backend with TLS, EXAMINE-based read-only
  selection, and `BODY.PEEK[]` body fetches (no implicit `\Seen`).
- Strict UIDVALIDITY handling: `uid_validity` is mandatory on
  `read_message`; a stale or missing value is rejected before any
  body is read.
- MIME parsing via `go-message`: plain text, HTML, multipart,
  nested multipart, character encodings, attachment metadata,
  inline attachments, malformed-input handling.
- Per-account safety limits: max message bytes, max attachment
  bytes, max total attachment bytes, max MIME nesting, max MIME
  parts, max attachments.
- Reconnect safety: a fresh EXAMINE re-validates UIDVALIDITY; no
  mutating operation is silently retried.

**Phase 2.2** is complete. The plan and acceptance criteria are in
[`docs/PHASE2.2.md`](docs/PHASE2.2.md); the design is in
[`docs/PHASE2_DESIGN.md`](docs/PHASE2_DESIGN.md) §11.

| Priority | Scope | Status |
|---|---|---|
| 1 | Protocol-level IMAP literal-size enforcement (the §10 requirement) | **DONE** (PR #5) |
| 2 | IMAP search correctness defects | **DONE** (PR #6) |
| 3 | Secure attachment retrieval | **DONE** (PR #8) |

Outbound `send_message` is implemented in Phase 2.3 PR 3, but
reply/forward and mutating mailbox operations remain unimplemented.
Phase 2.3 PR 1 prepared the configuration, recipient-policy, and
confined attachment-resolution foundations; PR 2 added the bounded MIME
composer; PR 3 added the authenticated SMTP sender.

**Phase 3 (Hardening)** covers the remaining production gates. Phase 3
PRs 1-5 and this change add bounded inbound MCP request framing, bounded
IMAP credential commands, bounded list and search workloads, finite IMAP
command and operation deadlines, an aggregate MCP response-size limit,
and an accurate account-limit and summary-metadata shape.
`has_attachments` for IMAP summaries, fuzz tests, installation
docs, and a cross-platform release remain Phase 3 work. The Purelymail smoke test
completed on 2026-10-21; other hardening items remain Phase 3 work. The
smoke test is not production certification.

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md),
[`docs/THREAT_MODEL.md`](docs/THREAT_MODEL.md) and
[`docs/TOOLS.md`](docs/TOOLS.md) for the design.

## Install

TheMailroom is a single static binary, licensed under the AGPL-3.0. See
[`docs/INSTALL.md`](docs/INSTALL.md) for installing a released binary,
verifying its checksum and building from source.

Build it from source:

```sh
make build
./dist/themailroom -version
```

Cross-platform builds use the standard Go toolchain. No CGo is required.
`make release` builds the release artifacts for every supported platform,
`make verify` checks them and `make smoke` runs a clean-install smoke
test. See [`docs/RELEASE.md`](docs/RELEASE.md) for the release
procedure.

## First run

> **Version note.** The published `v1.0.0-rc.1` predates `setup`, `doctor`
> and `-preset`. Use a build from a later commit or release for the workflow
> below; check with `themailroom setup -h`.

`themailroom setup` writes a configuration through a short interview. It
never asks for or stores a plaintext password: it records a credential
command, which is run only when the server or a network diagnostic needs the
secret.

```sh
themailroom setup -config /etc/themailroom/themailroom.yaml
```

It asks for the account id and address, the IMAP host, TLS mode, port,
username and credential command, and then whether to enable sending. The
defaults are the safe ones: read-only, verified TLS, and no attachment
sending. The `send` capability is granted only if you answer yes, and
`attachment_send` is never granted by setup.

The generated file is validated with the same loader the server uses before
it is written, so a configuration that setup accepts is one the server will
load. An existing file is never replaced unless you pass `-force`; a
symbolic link is always refused, because writing through it would modify a
file you did not name. Because forced replacement renames over the
destination, `-force` is only permitted in a directory that group and other
users cannot write to; otherwise another user could change the entry between
the check and the rename.

On POSIX systems the file is created with mode `0600`, regardless of the
process umask. On Windows the standard library cannot set an access control
list, and a new file inherits its directory's ACL, so setup cannot guarantee
that the file is readable only by its owner. It refuses to write there and
tells you how to create the file and restrict it with `icacls` instead of
claiming a protection that does not exist.

A preset can fill in a provider's recommended servers as interview defaults.
Presets are optional and never selected automatically:

```sh
themailroom setup -preset purelymail
```

See [`docs/PROVIDERS.md`](docs/PROVIDERS.md) for the Purelymail defaults, the
STARTTLS alternative, app passwords and custom domains. Every preset value
stays editable, and the preset changes nothing outside the interview.

Setup never opens a network connection, never runs a credential command and
never starts the server. Afterwards, validate the file and then test
connectivity as a separate, explicit step:

```sh
themailroom doctor -config /etc/themailroom/themailroom.yaml
themailroom doctor -config /etc/themailroom/themailroom.yaml -network
```

The `-network` run does execute the credential command, because
authentication needs it.

For an agent, [`skills/themailroom/SKILL.md`](skills/themailroom/SKILL.md) is
a portable Agent Skill covering the same workflow and the operating rules.
It is a self-contained file that can be copied out of a checkout; see
[`docs/INSTALL.md`](docs/INSTALL.md#install-the-agent-skill) for the
installation procedure. [`docs/ACCEPTANCE.md`](docs/ACCEPTANCE.md) defines the
reproducible onboarding acceptance and the separate, authorised
live-provider check.

## Configure

Create a configuration file by hand if you prefer (default:
`./themailroom.yaml`), or let `themailroom setup` write one. The schema is
documented in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md#29-configuration-internalconfig)
and validated on startup. The minimal example uses the in-memory backend:

```yaml
# themailroom.yaml
server:
  log_level: info
  max_request_bytes: 33554432             # optional inbound frame cap; 32 MiB default, max 128 MiB
  max_response_bytes: 33554432            # optional tool-result cap; 32 MiB default, max 128 MiB

accounts:
  - id: personal
    backend: memory                       # for dev / tests
    email: user@example.test
    mailbox_root: ./testdata/messages     # directory of .eml files
    permissions:
      - read
```

For real IMAP/SMTP, see [`examples/themailroom.yaml`](examples/themailroom.yaml).

### Credential handling

TheMailroom supports two credential sources, in order of preference:

1. **`password_command`** — an external command whose stdout is the
   password. This is the recommended path because secrets never live in
   the config file.

   ```yaml
   imap:
     host: imap.example.test
     username: user@example.test
     password_command: ["pass", "email/imap"]   # gpg/pass
   ```

2. **`password`** — a literal string in the config. Use only as a last
   resort; the file should be unreadable to other users
   (`chmod 600 themailroom.yaml`).

No matter which mechanism is used, the server does not print a resolved
password. For both IMAP and SMTP, credential-command output is bounded to
8 KiB of stdout, stderr is discarded rather than captured, and the run is
bounded by a timeout and by the caller's cancellation. Neither the
command's stdout nor its stderr is ever included in an error, a log or an
MCP response; only the exit status and the timeout or cancellation
classification are kept. Logs go to stderr so they do not contaminate the
stdio JSON-RPC stream.

### App passwords and 2FA

Provider-issued app passwords are accepted as ordinary opaque password
strings. Use the provider's app password as the value of `password`, or
return it from `password_command`; there is no separate `app_password`
field. Use the exact provider-issued value. `password_command` output has
trailing CR/LF trimmed but preserves internal spaces and punctuation.

IMAP and SMTP credentials are independent. They may use different
usernames, different app passwords, or different credential sources:

```yaml
imap:
  username: user@example.test
  password_command: ["pass", "email/imap"]
smtp:
  username: user@example.test
  password_command: ["pass", "email/smtp"]
```

App passwords are compatible with TheMailroom's supported mechanisms:
IMAP uses `LOGIN` over verified TLS, and SMTP uses AUTH PLAIN after
verified TLS. Providers that require OAuth2/XOAUTH2 or another
unsupported mechanism are not usable with app passwords alone. This
includes, for example, Microsoft 365 tenants where basic authentication
is disabled and Google Workspace domains where app passwords are
disabled by policy. IMAP servers that require `AUTHENTICATE` instead of
`LOGIN`, SMTP servers that do not advertise AUTH PLAIN, and passkey-only
accounts without an app-password feature are likewise unsupported.
OAuth2 remains deferred (see
[`docs/PHASE2_DESIGN.md`](docs/PHASE2_DESIGN.md) §6).

A literal `password` is stored in plaintext in the config file. Prefer
`password_command`, and restrict the config file (`chmod 600
themailroom.yaml`). TheMailroom does not provide a keyring or enforce
file permissions.

### Permissions

Every capability is disabled by default. To enable anything beyond read,
add it explicitly:

```yaml
permissions:
  - read
  - send           # required for send_message outbound submission
  - modify         # flag, move, archive
  - delete         # move to Trash or expunge
  - attachment_send  # required to send messages that include local attachments
```

The server refuses any operation whose capability is missing,
independently of what the MCP client requests.

Accounts with `send` must have a complete, secure SMTP configuration:
host, port, exactly one of `password` / `password_command`, and either
`tls: true` (implicit TLS) or `starttls: true` (mandatory STARTTLS).
Plaintext SMTP is rejected. Read-only accounts are not forced to
configure SMTP.

Outbound recipient and attachment controls are configured per account:

```yaml
allowed_recipients:              # optional exact allow-list; empty = any
  - alice@example.test
  - Sales@example.test           # local-part case is significant
limits:
  max_recipients: 50             # unique To + Cc + Bcc recipients
  max_attachment_bytes: 6291456  # decoded bytes per local attachment
  max_total_attachment_bytes: 26214400
  max_list_scan_messages: 10000 # messages one list or search operation may fetch
imap:
  operation_allowance: 30s       # fixed part of an operation's time budget
  control_command_timeout: 30s   # ceiling of one control command
  transfer_rate: 65536           # assumed minimum inbound rate, bytes/second
  max_operation_timeout: 900s    # cap on the derived operation deadline
attachment_send_paths:
  - /srv/themailroom/outbound    # absolute, existing directory
```

The IMAP deadlines are finite and always active; zero means "use the
default", and a value outside the accepted range is rejected at start-up
rather than silently clamped. `imap.operation_allowance` (default 30 s,
accepted range 1 s to 300 s) is the fixed part of an operation's time
budget and is also the time an operation may wait for the account.
`imap.control_command_timeout` (default 30 s, range 1 s to 120 s) bounds
one control command - LOGIN, EXAMINE, CAPABILITY or NOOP.
`imap.transfer_rate` (default 65 536 bytes per second, range 4 096 to
16 777 216) is the assumed minimum sustainable inbound transfer rate; it
is how the time budget of a data-transferring command is derived from
that command's byte allowance, so the deadline follows the account's own
limits instead of a fixed number. `imap.max_operation_timeout` (default
900 s, range 60 s to 3 600 s) caps the derived end-to-end operation
deadline.

The wait for the account is bounded separately by
`imap.operation_allowance`: an operation that cannot acquire the account
within it fails with the `ImapTimeout` error code instead of queueing
indefinitely behind the operation in progress. The operation deadline
starts when the account is acquired and covers the connection
establishment, the authentication and every command of the operation. A
cancelled operation is reported with the `Canceled` code. After a
successful operation the connection carries no deadline, so it can be
reused; the idle aggregate byte budget remains the idle protection.

`list_messages` is ordered by internal date, newest first. IMAP UIDs
ascend but are unrelated to internal dates, so an exact page can only be
produced by examining every message in the mailbox.
`limits.max_list_scan_messages` (default 10 000, hard maximum 1 000 000)
bounds that work: it caps the number of messages one operation may
fetch and process. The effective budget is reported by `list_accounts`
under `limits.max_list_scan_messages`, so the number an operator reads
is the number the server enforces. The bound is enforced twice: the
server-reported mailbox size is checked in the EXAMINE response before
any FETCH is sent, and the messages the server actually delivers are
counted during the FETCH, so a server that under-reports its size is
caught while the listing runs. A mailbox over the limit is refused with
the `RateLimited` error code and a message naming the budget and the
recourse — raise `limits.max_list_scan_messages`; no partial or
approximate page is returned. The `since` / `before` filters narrow the
result but not the work: they run after the preflight and after the
fetch, so they cannot make an oversized mailbox listable and are not
offered as a recourse.

`search_messages` evaluates its criteria on the server, so a query can
match an arbitrarily large number of messages — an empty query matches
every message in the mailbox. The same
`limits.max_list_scan_messages` limit bounds the client's share of that
work — the messages it fetches and processes — but not the server's own
evaluation of the criteria, which is server-side computation the client
cannot observe or limit. The UIDs the server returns are counted, and a
search that matches more messages than the limit allows is refused with
the `RateLimited` error code before the server is asked for any message
bodies; the messages delivered in the follow-up fetch are counted as
well. No partial or approximate result is returned. Unlike the listing
refusal, narrowing the query does help here, because the server
evaluates the criteria, so the error says so.

A second, independent bound protects the IMAP client itself. The IMAP
reader turns a response into a slice of fields before the application
sees it, so the pinned `go-imap` fork caps what one response may cost:
the number of fields, the size of an atom or a quoted string, the total
number of bytes, and the nesting depth of the lists. The backend
enables those limits and derives them from the same account limits, so
a hostile server cannot make the client allocate an unbounded response.
A response that exceeds one of them is refused with the `RateLimited`
error code and the connection is closed, because the response stream is
no longer trustworthy. The limit is per response. A separate aggregate
budget bounds the inbound protocol bytes one operation may consume,
including the unsolicited responses a server sends while the
operation's commands run; it is armed per operation from the same
account limits, so a server that floods is cut off before the flood is
parsed. The accounting is coordinated: one monotonic counter, one
window, one mutex, and a read that is re-validated against the window
in force when it completes, so a read that began under one allowance
cannot deliver bytes past another. A connection that received exactly
the permitted amount is not treated as having received more, and the
connection stays unusable after a genuine violation. The refusal is
reported with the `RateLimited` error code and with a recourse that
matches the operation: a search can be narrowed, because the server
evaluates the criteria, while a summary listing cannot, because its
date filters run in the client after the fetch and do not reduce the
server's work; a mailbox enumeration has no narrower form, and a raw
message fetch is bounded by the message size. A violation detected
between operations is reported as an idle-connection violation; one
detected during a small active operation is not. Mailbox enumeration
now has an aggregate protocol-byte limit of
its own (4 MiB), where it had none; the final mailbox-count policy is
deferred to the enumeration hardening work. Neither byte limit bounds the
work the server does to evaluate a search, nor the duration of the
client's local CPU work. The IMAP operation and command deadlines are a
separate, always-active time bound: they bound the network wait, not the
local MIME parse or summary assembly. See the deadline settings above.

Recipient matching is exact after RFC 5322 parsing: local-part case is
preserved and significant, while domain case is not. There are no
wildcard or substring rules. Local attachment references are relative
paths resolved only inside `attachment_send_paths`; absolute paths,
traversal, symlink escapes and non-regular files are rejected. The
outbound resolver, recipient policy, MIME composer and SMTP sender are
wired into `send_message`. Preflight runs completely before any SMTP
connection: account lookup, `send`, a raw recipient count/byte budget,
recipient policy and limits, `attachment_send` when needed, confined
attachment resolution, MIME composition and final `max_message_bytes`
enforcement. The composer
bounds header preparation by the same limit, omits Bcc from headers and
returns the Message-ID used by the sender.

`send_message` uses one short-lived SMTP connection per call. It supports
implicit TLS or mandatory STARTTLS, verifies the configured hostname and
certificate, requires TLS 1.2+, and authenticates only with AUTH PLAIN
after TLS. All unique To/Cc/Bcc recipients are sent as envelope `RCPT TO`
before DATA; Bcc never appears in headers. A successful result means the
SMTP server accepted the message after DATA, not that it reached every
mailbox. There is no automatic Sent copy, durable queue, prepared-message
replay API or retry, and SMTPUTF8 envelope submission is unsupported. A
failure after DATA begins is reported as an ambiguous submission with the
original Message-ID and must not be retried automatically.

## Diagnose

`themailroom doctor` checks a configuration without starting the server.
Local checks are the default and never touch the network. They report
configuration discovery, parsing and validation, account completeness,
catch inconsistent settings the loader accepts, report credential sources
by kind without revealing them, and warn when the configuration file is
readable by group or other.

```sh
themailroom doctor -config /etc/themailroom/themailroom.yaml
```

Network diagnostics are explicitly opt-in. `-network` resolves the
configured hosts, opens TCP connections, verifies TLS certificates and
host names, and authenticates over IMAP and SMTP. It never sends a
message, never fetches a message body and never mutates a mailbox: the
IMAP check reuses the read-only mailbox listing, and the SMTP check stops
after authentication. The whole network phase is bounded by `-timeout`
(30 seconds by default).

```sh
themailroom doctor -config /etc/themailroom/themailroom.yaml -network
```

Every check is reported as `ok`, `warn`, `fail` or `skip`, with a
remediation line for warnings and failures. The command exits `0` when no
check failed, `1` when a check failed and `2` on a usage error, so it can
gate a deployment script.

A credential is never printed. A `password_command` is reported by its
executable name only, because its arguments can name where the secret
lives. The local checks do not execute the command; `-network` does,
because authentication needs the credential. TLS verification is never
disabled, and no flag can turn it off.

## Run

```sh
./bin/themailroom -config /etc/themailroom/themailroom.yaml
```

The process serves on stdio and exits when the parent closes stdin or
sends `SIGINT`/`SIGTERM`. All diagnostic output goes to stderr.

## Pointing an MCP client at TheMailroom

Example for Claude Desktop (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "themailroom": {
      "command": "/usr/local/bin/themailroom",
      "args": ["-config", "/etc/themailroom/themailroom.yaml"]
    }
  }
}
```

Other MCP clients use the same `command` + `args` shape.

## Security

TheMailroom treats all email content as untrusted data. Message bodies
are returned as separate `text` and `html` fields; they are never
concatenated into a string that could be confused with instructions.

Outbound submission is authenticated and TLS-only. Credentials are
never placed in tool responses or logs, SMTP server responses are mapped
to typed errors, and ambiguous post-DATA outcomes are never reported as
definite non-delivery or retried. The full threat catalogue and
mitigations are in [`docs/THREAT_MODEL.md`](docs/THREAT_MODEL.md).

Inbound stdio MCP frames are capped by `server.max_request_bytes`
(default 32 MiB; hard maximum 128 MiB). The limit counts UTF-8 payload
bytes excluding LF or CRLF framing and is enforced before the SDK's JSON
decoder allocates the message. The 128 MiB upper bound is four times the
default and leaves room for JSON escaping of a default-size 25 MiB
message while keeping a single decoder allocation bounded. Exactly the
limit is accepted; one more byte closes the connection without
dispatching a tool. Each physical line must contain one complete JSON
value; multi-line pretty-printed JSON is rejected. The setting is
independent of an account's `max_message_bytes`: one bounds a single
pre-decode MCP allocation, the other bounds email content after parsing.
It is a per-frame allocation boundary, not an aggregate process-memory
limit. Successful tool results are capped separately by
`server.max_response_bytes` (default 32 MiB; hard maximum 128 MiB). The
count includes the structured result, the SDK's JSON text mirror and a
fixed result-envelope allowance. It does not bound the client-controlled
JSON-RPC request ID or transport framing, so the complete wire frame may
be larger; the guarantee is on the successful tool-result payload, not on
an arbitrary transport frame. `read_message` shortens text and HTML on
UTF-8 rune boundaries and sets `truncated: true`; `read_attachment`, list
and search results that cannot fit return `RateLimited` without partial
content. The SDK handler queue, concurrent in-flight requests, tool-level
argument amplification and schema size/count limits remain separate Phase
3 hardening concerns.

**IMAP client dependency.** TheMailroom depends on
`github.com/flowbyte-com/go-imap` `v1.2.1-themailroom.6`, a
narrow fork of `github.com/emersion/go-imap` v1.2.1 that adds
protocol-level IMAP literal-size enforcement (the cap is applied
before the literal buffer is allocated). The fork is pinned by
version; there is no `replace` directive. **Maintenance
requirement:** the fork must be upstreamed to
`github.com/emersion/go-imap` or replaced with a different IMAP
client that exposes a literal-size cap natively. A long-term
dependency on a personal fork is itself a maintenance risk. See
[`docs/PHASE2_DESIGN.md`](docs/PHASE2_DESIGN.md) §8 and the
fork's `CHANGES.md`.

Reporting security issues: please open a private issue or email the
maintainer before public disclosure.

## Development

```sh
go test ./...           # all unit tests
go vet ./...            # static analysis
go test -race ./...     # with race detector
make check              # the same gates as CI
```

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for the layered
design.

## Changelog

[`CHANGELOG.md`](CHANGELOG.md) records what changed in each release.

## License

[AGPL-3.0](LICENSE).
