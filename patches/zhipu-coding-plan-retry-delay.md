# Zhipu Coding Plan Retry Delay Patch

This local patch makes session-level retry waits for the `zhipuai-coding-plan` provider use a fixed `5000ms` delay. It avoids long exponential waits such as `retrying in 4m 12s attempt #8` while leaving other providers unchanged.

## Files

- Patch file: `patches/zhipu-coding-plan-retry-delay.patch`
- Runtime code: `packages/opencode/src/session/retry.ts`
- Test code: `packages/opencode/test/session/retry.test.ts`

## Apply After Updating opencode

Run from the opencode repository root:

```sh
git apply patches/zhipu-coding-plan-retry-delay.patch
```

If the test hunk conflicts after an upstream update, apply the runtime hunk manually in `packages/opencode/src/session/retry.ts` first. The essential change is:

```ts
export const ZHIPUAI_CODING_PLAN_RETRY_DELAY = 5000
```

and inside `SessionRetry.policy(...)`, replace the `wait` calculation with:

```ts
const wait =
  opts.provider === "zhipuai-coding-plan"
    ? ZHIPUAI_CODING_PLAN_RETRY_DELAY
    : delay(meta.attempt, SessionV1.APIError.isInstance(error) ? error : undefined)
```

## Verify

Run the focused retry test from `packages/opencode`:

```sh
bun test test/session/retry.test.ts --timeout 30000
```

Optional typecheck from the repository root:

```sh
bun turbo typecheck
```

## Build A Patched Binary

For the currently checked out version, build a single-platform binary from `packages/opencode`:

```sh
OPENCODE_VERSION=1.17.9 bun run script/build.ts --single --skip-install
```

The binary is written to:

```text
packages/opencode/dist/opencode-linux-x64/bin/opencode
```

Prefer testing this binary directly before replacing any installed `opencode` executable.

## Notes

- This is not configurable through `opencode.json`; the retry delay lives in session retry code.
- This patch targets provider id `zhipuai-coding-plan`, matching the custom provider configured as `zhipuai-coding-plan/glm-5.2`.
- Reinstalling or upgrading `opencode-ai` can overwrite a locally replaced binary, so reapply and rebuild after updates.
