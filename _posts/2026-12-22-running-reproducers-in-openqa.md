---
layout: post
title: "Running a bug reporter's reproducer in openQA, and wiring it into your own tooling"
date: 2026-12-22
---

Bug reports usually come with a reproducer: a script attached to the report, a
handful of shell commands in a comment, a small C program. To find out whether
the problem reproduces, someone has to run it — on the right product, with the
right image and packages, and then report back. That is exactly the loop openQA
closes for tests.

openQA now lets an operator start such a _custom test_ from the web UI
(_Create … → Custom test_) or with one API call. This post shows what the
feature does, what it looks like in practice on openqa.opensuse.org with three
real bug reports, and how to integrate it into external tooling such as a bug
tracker bot, a CI pipeline or a chat command.

## What a custom test is

A custom test boots a configured, pre-installed image and runs code in a
console. The code can be

- a script downloaded with `CUSTOM_TEST_URL`,
- shell commands run before and after with `CUSTOM_TEST_PRE_COMMANDS` and
  `CUSTOM_TEST_POST_COMMANDS`, or
- a test module of your own in Perl, Python or Lua (`code=` plus `language=`).

Instance defaults (test distribution, image, boot module, console, CPU model,
and any extra job setting in upper case) live in a `[custom_test]` section of
`openqa.ini`, so a call only needs the reproducer itself:

```ini
[custom_test]
casedir = https://github.com/os-autoinst/os-autoinst-distri-opensuse.git
needles_dir = https://github.com/os-autoinst/os-autoinst-needles-opensuse.git
distri = opensuse
version = Tumbleweed
machine = 64bit
hdd = custom-test-tumbleweed.qcow2
schedule = tests/boot/boot_to_desktop
DESKTOP = textmode
console = root-console
qemucpu = host
```

The result follows the usual openQA semantics: **a failed job means the problem
reproduces, a passed job means the fix works**. A failed download is reported
as such and is not a reproduced problem. Job done hooks are disabled, and group,
priority, publishing and retry settings are not inherited, so custom tests do
not disturb the results of a base job.

## Three real reproducers

All jobs below ran on openqa.opensuse.org on a current Tumbleweed text-mode
image, with only the pre-commands shown.

**Bug 1293799 — nfsdcld busy loop after stopping nfs-server.** The report carries
`reproduce_nfsdcld_loop.sh` as an attachment. The job fetches it from the
Bugzilla REST API, decodes it and runs it:

```sh
curl -sf 'https://bugzilla.opensuse.org/rest/bug/attachment/894381?include_fields=data' \
  -o /tmp/a.json
sed -e 's/.*"data": *"//' -e 's/".*//' /tmp/a.json | base64 -d > /tmp/repro.sh
chmod +x /tmp/repro.sh && /tmp/repro.sh
```

Job https://openqa.opensuse.org/tests/6407181 (passed):

```
### stopping nfs-server (the trigger)
RESULT: no loop on kernel 7.3.8-1-default
```

The report was about kernel 7.3.7-1; this image ships 7.3.8-1 and the loop is
gone — a green job that confirms the fix.

**Bug 1282332 — pNFS flexfiles write/close stall.** A setup script exports a
loopback NFS 4.1 share, a C reproducer creates, writes and closes 100 files and
exits non-zero when a `close()` takes longer than one second.

Job https://openqa.opensuse.org/tests/6407182 (passed):

```
== Mounting 127.0.0.1:/srv/nfs_repro at /mnt/repro (vers=4.1, proto=tcp) ==
Done: 100 files, 0 slow closes (>1000ms), max close=2.6 ms, avg close=0.91 ms
```

**Bug 1291197 — `rpm --import` rejects armor without a trailing newline.** Still
open, and this one is red:

```sh
curl -s https://pgp.mongodb.com/opsmanager-10.0.asc -o /tmp/key.asc
tail -c 1 /tmp/key.asc | od -c
rpm --import /tmp/key.asc
```

Job https://openqa.opensuse.org/tests/6407183 (failed):

```
0000000   -
0000001
error: /tmp/key.asc: key 1 not an armored public key.
```

The key file ends with `-` and no newline, rpm rejects it, the command exits 1
and the job is red: the problem reproduces on the current image.

## The API an external tool actually uses

Everything the web UI does is available over the REST API. A minimal call:

```sh
openqa-cli api --host https://openqa.opensuse.org -X POST custom_tests \
  CUSTOM_TEST_PRE_COMMANDS='rpm -q rpm; uname -r'
```

The response is small and machine-friendly:

```json
{ "id": 6407183, "test_module": "custom_test_5d9b62fc7364.py" }
```

Useful parameters:

| Parameter | Meaning |
| --- | --- |
| `CUSTOM_TEST_URL`, `CUSTOM_TEST_PRE_COMMANDS`, `CUSTOM_TEST_POST_COMMANDS`, `CUSTOM_TEST_CONSOLE`, `CUSTOM_TEST_TIMEOUT` | the reproducer and how to run it |
| `code=` and `language=perl\|python\|lua` | a test module instead of shell commands |
| `schedule=` | boot modules to run before the custom module |
| `job=<id>` | inherit settings and assets from an existing job instead of the instance defaults |
| `dry_run=1` | return the generated module and the derived settings without creating anything |
| any upper case setting (e.g. `_GROUP_ID=42`) | override or extend the job settings |

`dry_run=1` is the integration author's best friend: it validates parameter
names and shows exactly what the job would look like without booting anything.

**Authentication.** The API takes an API key, either through
`~/.config/openqa/client.conf` for `openqa-cli` or as an `X-API-Key` header for
plain HTTP. Custom tests are operator-only: a tool must authenticate with a
service account that has the operator role, not with a developer's personal
account. A non-operator user gets a 403, both from the API and with an operator
permission warning in the web UI.

**Result polling.** `GET /api/v1/jobs/<id>` returns `state` (`scheduled`,
`running`, `done`) and `result` (`passed`, `failed`, `incomplete`, …). The logs
are public per instance policy:

- `https://<instance>/tests/<id>/file/autoinst-log.txt` — the test engine log,
- `https://<instance>/tests/<id>/file/serial0.txt` — the SUT console output,
- `https://<instance>/tests/<id>/file/custom_test.log` — for `CUSTOM_TEST_URL`
  runs, the script's own output.

That is everything an external tool needs: submit, poll, read the log, quote the
job URL back.

## Wiring it into a bug tracker bot

The motivating case is a bot that watches a bug tracker and runs the reproducer
when a triager asks for it. Bugzilla offers no outbound webhooks to consumers,
so the shape is a polling loop:

```mermaid
sequenceDiagram
    participant Bugzilla
    participant Bot
    participant openQA
    Bot->>Bugzilla: GET /rest/bug?last_change_time=<t>&include_fields=id,last_change_time,keywords,flags
    Bot->>Bugzilla: GET /rest/bug/<id>/comment?new_since=<t>
    Bugzilla-->>Bot: trigger comment or flag
    Bot->>Bugzilla: GET attachment metadata and content
    Bot->>openQA: POST /api/v1/custom_tests (job=<product base job>, code/commands)
    openQA-->>Bot: {"id": …, "test_module": …}
    loop until done
        Bot->>openQA: GET /api/v1/jobs/<id>
    end
    Bot->>openQA: GET /tests/<id>/file/serial0.txt
    Bot->>Bugzilla: POST /rest/bug/<id>/comment (job URL, result, log link)
```

Trigger conventions worth supporting, because triagers work in different ways:

- a comment whose first token is `openqa-reproducer`, with optional
  `job=<id>`, `image=<asset>` or `group=<id>` arguments;
- the keyword `openqa-reproducer` or an `openqa?` flag, so a triager can react
  without reading comments.

Extraction should prefer a marked attachment (shell-script MIME type or a
description containing "reproducer") and fall back to the fenced code block of
the triggering comment. Binaries and archives should be rejected unless the
instance opts in.

Creation then needs only what a human would pass: the content (or a URL), the
instance's product image, and the bug reference. `job=<id>` is the practical way
to pick a product image per bug: osd alone serves several SLE versions, and
`[custom_test]` holds a single image.

Reporting back is a plain Bugzilla comment: job URL, pass/fail meaning, and the
`serial0.txt` or `custom_test.log` link. The bot never changes bug status,
product or flags.

Guardrails matter because attachments are untrusted code:

- a dedicated service account with an operator API key, and Bugzilla trigger
  rights limited to an allow list of accounts,
- dedicated workers or an instance without secrets, since the reproducer runs
  as root on the SUT,
- size and type limits on attachments, per-bug and per-product rate limits,
- no credentials in job settings or module code; the generated module is served
  from the instance's asset route and readable like any other job asset.

## Other integrations that fall out of the same API

- **CI gate**: run the reproducer from the bug or the PR as a job, poll it in
  the pipeline and fail the pipeline when the job is red. A green job after a
  fix commit is the "fix verified" proof the tracker can link to.
- **Chat**: a slash command that posts to `custom_tests` and replies with the
  job URL once the state is `done`.
- **Test authoring**: `dry_run=1` plus `code=` turns the API into a quick way to
  try a module before adding it to a test distribution.
- **Bookmarks and forms**: the form takes `job=<id>` as a query parameter and
  pre-fills the boot schedule from that job or from the instance defaults, so a
  ticket can link straight to a form a human only has to submit.

## Current deployment state

- The feature is merged and live on openqa.opensuse.org and openqa.suse.de.
- openqa.opensuse.org now has the `[custom_test]` defaults above: a call with
  only the reproducer resolves image, console, CPU model and `DESKTOP`.
- Custom test module code is delivered to the worker as a job asset. On
  distributed instances (asset cache instead of a shared factory) the worker
  needs the os-autoinst fix from
  https://github.com/os-autoinst/os-autoinst/pull/3156; until that is released,
  an instance can either provide its own module via `[custom_test] module` or
  use the worker's `OS_AUTOINST_GIT_REPO` support to build the fix per job, as
  the examples in this post did.
- openqa.suse.de runs an older os-autoinst than the fix, so its custom tests
  will follow once the next package is deployed.

## Try it

```sh
openqa-cli api --o3 -X POST custom_tests \
  CUSTOM_TEST_PRE_COMMANDS='rpm -q rpm; uname -r' dry_run=1

openqa-cli api --o3 -X POST custom_tests \
  CUSTOM_TEST_URL=https://example.org/reproducer.sh \
  CUSTOM_TEST_POST_COMMANDS='journalctl -b --no-pager' \
  CUSTOM_TEST_TIMEOUT=600
```

Then open the job URL, or fetch the JSON, and let the result decide what you tell
the reporter: red means the problem still reproduces, green means it is gone.

<script type="module">
  import mermaid from 'https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs';
  mermaid.initialize({startOnLoad: false});
  document.querySelectorAll('pre > code.language-mermaid').forEach((code) => {
    const div = document.createElement('div');
    div.className = 'mermaid';
    div.textContent = code.textContent;
    code.parentElement.replaceWith(div);
  });
  mermaid.run({querySelector: '.mermaid'});
</script>
