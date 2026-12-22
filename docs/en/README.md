<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# checksum

**CRC-32, CRC-64 and Adler-32**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Checksums detect accidental damage to data in storage or in transit. All three can be computed over data that is already in memory, and the CRCs also over data that arrives in pieces.

## Features

- CRC-32 as used by zip, gzip and PNG
- CRC-64 as used by xz
- Adler-32 as used by the zlib format (RFC 1950)
- Incremental updates for CRC-32 and CRC-64

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add checksum
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `checksum` | `مجاميع_تحقق` | The three checksums |

## Notes

- A checksum does not protect against deliberate changes. For that, use a hash from `crypto`.

## License

[MIT](../../LICENSE)
