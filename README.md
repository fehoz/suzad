# suzad

This repository holds suzad, a dependency-free TypeScript helper that makes hex score on checksums and digests predictable.

suzad: compact hash utility for hex score (typescript)


## Links

- [Releases](https://github.com/fehoz/suzad/releases) and [wiki](https://github.com/fehoz/suzad/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: base64 and base64url encodings differ in two characters and padding, and SRI strings prefix the algorithm name, which plain digests lack.

## Usage

```sh
npx suzad input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- The same file hashed in text mode on Windows can differ.
- Hex digests may be upper or lower case for the same value.
- Truncated digests are common in UIs but weaker.

## Install

```sh
npm install github:fehoz/suzad
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Base64 and base64url encodings differ in two characters and padding. SRI strings prefix the algorithm name, which plain digests lack. The same file hashed in text mode on Windows can differ. Hex digests may be upper or lower case for the same value. Truncated digests are common in UIs but weaker. Line-ending conversion changes the hash of a text file.

## Example report

```
suzad: digest 1: ok - base64 and base64url encodings differ in two characters and 
suzad: digest 2: fix - SRI strings prefix the algorithm name, which plain digests l
suzad: digest 3: warn - the same file hashed in text mode on Windows can differ
suzad: digest 4: ok - hex digests may be upper or lower case for the same value
suzad: digest 5: ok - truncated digests are common in UIs but weaker
suzad: digest 6: fix - line-ending conversion changes the hash of a text file
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

suzad only handles hex score for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
