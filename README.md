# vitest-nodejs-compat-repro

Repro showing that vitest no longer functions when using `nodejs_compat` with a compat date of `2025-09-21` or later, with a different error if you use a compat date of `2025-10-01` or later.

## Steps to repro

1. install dependencies

```sh
npm install
```

2. run tests

```sh
npm run test
```

3. adjust `wrangler.jsonc` for additional validation:

| compat date | compat flags  | outcome | error                                           |
| ----------- | ------------- | ------- | ----------------------------------------------- |
| 2025-09-20  | nodejs_compat | success |                                                 |
| 2025-09-21  | nodejs_compat | failed  | Error: The Console method is not implemented    |
| 2025-09-21  |               | success |                                                 |
| 2025-10-01  | nodejs_compat | failed  | TypeError: vm.\_setUnsafeEval is not a function |
| 2025-10-01  |               | success |                                                 |

This appears to be caused by 2 compat flags [becoming default](https://github.com/cloudflare/workerd/blob/main/src/workerd/io/compatibility-date.capnp#L1050-L1062) on these respective dates:

```capnp
enableNodeJsConsoleModule @120 :Bool
	$compatEnableFlag("enable_nodejs_console_module")
	$compatDisableFlag("disable_nodejs_console_module")
	$impliedByAfterDate(name = "nodeJsCompat", date = "2025-09-21");
# Enables the Node.js console module. It is required to use this flag with
# nodejs_compat (or nodejs_compat_v2).

enableNodeJsVmModule @121 :Bool
	$compatEnableFlag("enable_nodejs_vm_module")
	$compatDisableFlag("disable_nodejs_vm_module")
	$impliedByAfterDate(name = "nodeJsCompat", date = "2025-10-01");
# Enables the Node.js non-functional stub vm module. It is required to use this flag with
# nodejs_compat (or nodejs_compat_v2).
```
