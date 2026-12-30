> [!NOTE]
> **Moved to `genesis-suite`.** Keep your current installation. For updates and new issues, use the maintained project. This repository preserves the previous version and its history.
>
> **[Open genesis-suite](../../../../genesis-suite/tree/codex/initial-release/modules/genesis-evidence-collector)** · [Download this component only](../../../../genesis-suite/releases/download/standalone-2026.12/genesis-evidence-collector.zip)

![Evidence Collector](docs/cover.svg)

# Evidence Collector

Check whether a file, its test results and its reviewer’s decision **all describe the same version**. A missing review or a changed file leaves a visible gap before handoff.

**Node.js 20+ · Built-in modules only · MIT · No daemon or model account required**

[Why use it](#why-use-it) · [Quickstart](#quickstart) · [API and examples](#api-and-examples) · [Limits](#limits)

## Why use it

### Do the file, test and review belong together?

In the example, `code.cjs` exports `42`. A record says two checks passed, and a reviewer approved that file. Edit the code after those checks and the previous records no longer establish that today’s file is ready.

- **Hand off a finished task** — Collect the reviewed files and matching proof for each requirement. A teammate can see which parts still lack an acceptance check.
- **Investigate a green build** — Check how many tests actually ran. An exit code of zero with no tests counted cannot satisfy a required check.

> [!TIP]
> Run `node examples/demo.cjs` to exercise the [sample records](test/index.test.cjs). Compare the complete case with the missing-review and changed-file cases.

Your test runner and reviewer produce the evidence. The collector checks consistency, so the people and systems issuing the records still matter.

## Quickstart

```sh
# Open a terminal inside the extracted project folder.
npm test
npm run demo
```

No dependency installation is needed. Tests use temporary synthetic data and do not contact customers, charge payments or call model providers.

## API and examples

Exports: **collectEvidence**. See [the implementation](index.cjs), [runnable demo](examples/demo.cjs) and [complete input fixtures](test/index.test.cjs).

```js
// Executable synthetic lifecycle fixture; never a claim of real reviewer approval.
const {spawnSync}=require('node:child_process');
console.log('Synthetic Evidence Collector lifecycle with real temporary files and checks.');
const env={...process.env};delete env.NODE_TEST_CONTEXT;
const r=spawnSync(process.execPath,['--test','--test-reporter=tap','test/index.test.cjs'],{cwd:require('node:path').resolve(__dirname,'..'),stdio:'inherit',env,windowsHide:true,timeout:60000});
process.exitCode=r.status===0?0:1;
```

The tests document valid contracts, stale evidence, missing fields and failure behavior. Synthetic fixtures demonstrate mechanics; their values are not measured product-performance results. Use only authorized inputs in a real workflow.

## How it connects

1. **Collect receipts.**
2. **Check current bytes.**
3. **Assemble outcome.**

Use this module independently or find it in the **Genesis Suite**. The suite connects planning, bounded workers, adaptation and evidence. Operational orchestration remains the responsibility of the host application.

## Limits

Receipt hashes prove byte integrity, not truthful authorship or reviewer identity. Your governing runtime still decides acceptance.

Workflow memory and recorded lessons do not train model weights. No claim of doubled quality or 59–90% cost savings has been established by these fixtures. Paired accepted-task measurements are required before making a savings claim.

## Verification and contribution

Run `npm test` before proposing changes. Include a reproducer for a defect and preserve negative tests. GitHub Actions runs the same suite on Linux and Windows. The [MIT license](LICENSE) permits reuse and white-label adaptation; keep its copyright notice.
