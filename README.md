# Tribufu Java

Open source Java SDK for the public Tribufu API at `https://api.tribufu.com`.

[![Maven][mvn-badge]][mvn-url]
[![MIT License][mit-badge]][mit-url]
[![Discord Chat][discord-badge]][discord-url]

[mvn-badge]: https://img.shields.io/badge/releases-mvn-orange.svg
[mvn-url]: https://mvn.tribufu.com/#/releases/com/tribufu/tribufu
[mit-badge]: https://img.shields.io/badge/license-MIT-blue.svg
[mit-url]: https://github.com/Tribufu/TribufuJava/blob/main/LICENSE.txt
[discord-badge]: https://img.shields.io/discord/276504514616623104.svg?logo=discord&style=flat-square
[discord-url]: https://www.tribufu.com/discord

[Website](https://www.tribufu.com) |
[Discord](https://www.tribufu.com/discord)

## Development

```sh
./gradlew build
```

Generate the client from the public API with `./scripts/generate.ps1`. Its default schema is
`https://api.tribufu.com/openapi.json`; `-Spec <path-or-url>` selects another OpenAPI document.

## License

This project is licensed under the [MIT License].

[MIT License]: https://github.com/Tribufu/TribufuJava/blob/main/LICENSE.txt
