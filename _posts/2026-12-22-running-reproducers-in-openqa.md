---
layout: post
title: "Running a bug reporter's reproducer in openQA, and wiring it into your own tooling"
date: 2026-12-22
---

Bug reports arrive with a reproducer attached: a shell script, a few commands
pasted into a comment, a small C program. Someone still has to run it on the
right product, with the right image and packages, and write back what happened.
That is manual work in the middle of a triage queue, and it is exactly the kind
of work openQA is good at.

openQA can now run such a reproducer as a _custom test_: the instance boots a
pre-installed image, runs the script or commands in a console, and the job
result tells you whether the problem reproduces. What follows is three
reproducers from real bug reports, run on openqa.opensuse.org, and then how to
drive the same API from a bug tracker bot, a CI pipeline or a chat command.

## Three real reproducers

Each job below was submitted with one API call that carried only the reproducer.
The image, console, boot module and CPU model come from the instance defaults,
explained [further down](#setting-up-an-instance).

### Bug 1293799: nfsdcld busy loop after stopping nfs-server

The [report](https://bugzilla.opensuse.org/show_bug.cgi?id=1293799) carries
`reproduce_nfsdcld_loop.sh` as an attachment. The job fetches it from the
Bugzilla REST API, decodes it and runs it as the post-command block:

```sh
curl -sf 'https://bugzilla.opensuse.org/rest/bug/attachment/894381?include_fields=data' \
  -o /tmp/a.json
sed -e 's/.*"data": *"//' -e 's/".*//' /tmp/a.json | base64 -d > /tmp/repro.sh
chmod +x /tmp/repro.sh && /tmp/repro.sh
```

[Job 6407181](https://openqa.opensuse.org/tests/6407181) (passed):

```
### stopping nfs-server (the trigger)
RESULT: no loop on kernel 7.3.8-1-default
```

The report was about kernel 7.3.7-1; this image ships 7.3.8-1 and the loop is
gone — a green job that confirms the fix.

### Bug 1282332: pNFS flexfiles write/close stall

Two [attachments](https://bugzilla.opensuse.org/show_bug.cgi?id=1282332): a
setup script that exports a loopback NFS 4.1 share, and a C reproducer that
creates, writes and closes 100 files and exits non-zero when a `close()` takes
longer than one second.

[Job 6407182](https://openqa.opensuse.org/tests/6407182) (passed):

```
== Mounting 127.0.0.1:/srv/nfs_repro at /mnt/repro (vers=4.1, proto=tcp) ==
Done: 100 files, 0 slow closes (>1000ms), max close=2.6 ms, avg close=0.91 ms
```

### Bug 1291197: `rpm --import` rejects armor without a trailing newline

Still open, and this one is red:

```sh
curl -s https://pgp.mongodb.com/opsmanager-10.0.asc -o /tmp/key.asc
tail -c 1 /tmp/key.asc | od -c
rpm --import /tmp/key.asc
```

[Job 6407183](https://openqa.opensuse.org/tests/6407183) (failed):

```
0000000   -
0000001
error: /tmp/key.asc: key 1 not an armored public key.
```

The key file ends with `-` and no newline, rpm rejects it, the command exits 1
and the job is red: the
[problem](https://bugzilla.opensuse.org/show_bug.cgi?id=1291197) reproduces on
the current image.

## What a custom test is

What the three jobs did is the whole feature: boot a pre-installed image, run
code in a console, report a result. The code can be

- a script downloaded with `CUSTOM_TEST_URL`,
- shell commands run before and after with `CUSTOM_TEST_PRE_COMMANDS` and
  `CUSTOM_TEST_POST_COMMANDS`, or
- a test module of your own in Perl, Python or Lua (`code=` plus `language=`).

The result follows the usual openQA semantics: **a failed job means the problem
reproduces, a passed job means the fix works**. A failed download is reported as
such and is not a reproduced problem. Job done hooks are disabled, and group,
priority, publishing and retry settings are not inherited, so a custom test does
not disturb the results of a base job.

## Setting up an instance

An instance declares once what a custom test boots: test distribution, image,
boot module, console and CPU model. Everything else in a call is the reproducer.
The section for openqa.opensuse.org looks like this:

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

The image is a current Tumbleweed qcow2 republished under a stable name, so the
section does not change with every snapshot. It has to be refreshed with new
snapshots: its zypper repositories point at openQA repository assets that are
cleaned up after a while, and an old image then fails to install packages. `schedule` boots the system before
the custom module starts, `DESKTOP = textmode` tells the test distribution that
the image has no graphical desktop, and `console` and `qemucpu` match the
image. Any key in upper case is passed to the job as a setting, which is how
instance-specific variables get in without a per-instance code change.

## The API an external tool actually uses

Everything the web UI does is available over the REST API. A minimal call
(`--o3` is the configured alias for openqa.opensuse.org):

```sh
openqa-cli api --o3 -X POST custom_tests \
  CUSTOM_TEST_PRE_COMMANDS='rpm -q rpm; uname -r'
```

The response is small and machine-friendly:

```json
{ "id": 6407183, "test_module": "custom_test_5d9b62fc7364.py" }
```

Useful parameters:

| Parameter                                                                                                                | Meaning                                                                           |
| ------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------- |
| `CUSTOM_TEST_URL`, `CUSTOM_TEST_PRE_COMMANDS`, `CUSTOM_TEST_POST_COMMANDS`, `CUSTOM_TEST_CONSOLE`, `CUSTOM_TEST_TIMEOUT` | the reproducer and how to run it                                                  |
| `code=` and `language=perl\|python\|lua`                                                                                 | a test module instead of shell commands                                           |
| `schedule=`                                                                                                              | boot modules to run before the custom module                                      |
| `job=<id>`                                                                                                               | inherit settings and assets from an existing job instead of the instance defaults |
| `dry_run=1`                                                                                                              | return the generated module and the derived settings without creating anything    |
| any upper case setting (e.g. `_GROUP_ID=42`)                                                                             | override or extend the job settings                                               |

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

- `https://openqa.opensuse.org/tests/<id>/file/autoinst-log.txt` — the test
  engine log,
- `https://openqa.opensuse.org/tests/<id>/file/serial0.txt` — the SUT console
  output,
- `https://openqa.opensuse.org/tests/<id>/file/custom_test.log` — for
  `CUSTOM_TEST_URL` runs, the script's own output.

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
to pick a product image per bug: openqa.suse.de alone serves several SLE
versions, and `[custom_test]` holds a single image.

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

- The feature is merged ([openQA PR 8202](https://github.com/os-autoinst/openQA/pull/8202),
  [os-autoinst PR 3149](https://github.com/os-autoinst/os-autoinst/pull/3149)) and
  live on openqa.opensuse.org and openqa.suse.de.
- openqa.opensuse.org now has the `[custom_test]` defaults above: a call with
  only the reproducer resolves image, console, CPU model and `DESKTOP`.
- Custom test module code is delivered to the worker as a job asset. The worker
  fix for distributed instances,
  [os-autoinst PR 3156](https://github.com/os-autoinst/os-autoinst/pull/3156),
  merged on 2026-12-16 and runs on openqa.opensuse.org, so a call with only the
  reproducer works end to end there. The three jobs above were run just before
  that package landed and therefore still carried the job settings explicitly.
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
