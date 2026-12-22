# hovuf
@reboot and other macros are not portable across schedulers. Time zones must be explicit or the host clock decides.

Daylight-saving transitions can skip or repeat a scheduled hour.

## Docs

- [Usage guide](./USAGE.md)
- [Design notes](./DESIGN.md)

## Why

Please include the exact input that misbehaves; edge cases are the whole point of this tool. Need range step for cron schedules without pulling in a framework? Range step checks for cron schedules (typescript, single file, no dependencies)

## Install



```sh
npm install github:fehoz/hovuf
```



The parser never guesses silently; it reports ambiguity. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Usage



```sh
npx hovuf input.cron
```



Or from code:



```ts
import { run } from "./index";

const status = run(["--fix", "data.cron"]);
console.log(status);
```



Two details cause most bugs here.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N expressions |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- @reboot and other macros are not portable across schedulers.
- Some implementations accept seconds as a sixth field and others reject it.
- Quiet hours spanning midnight need wrap-around logic.

## FAQ

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

Findings are sorted so output is stable.

## Contributing

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Background

Locale-specific formats are detected but not converted. Quiet hours spanning midnight need wrap-around logic. hovuf does that one job in plain TypeScript. Some implementations accept seconds as a sixth field and others reject it. Add a fixture and an expected report for every bug you fix. No runtime dependencies.

## Example report



```
hovuf: expression 1: fix - daylight-saving transitions can skip or repeat a scheduled h
hovuf: expression 2: fix - time zones must be explicit or the host clock decides
hovuf: expression 3: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
hovuf: expression 4: ok - @reboot and other macros are not portable across schedulers
```



## Testing

First, daylight-saving transitions can skip or repeat a scheduled hour. The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation.

## Design choices

Tested with Node 20+. Second, time zones must be explicit or the host clock decides. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
