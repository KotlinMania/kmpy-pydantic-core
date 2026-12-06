# kmpy-pydantic-core

Kotlin Multiplatform transliteration scaffold for [pydantic-core `v2.50.5`][upstream].

- **Upstream archive**: `pydantic_core-2.50.5.tar.gz`
- **SHA-256**: `1e740886083ff95530d694e6a3f09ed914bcf92a496d16acd307c6c3484fc36d`
- **License**: `MIT`
- **Kotlin namespace**: `io.github.kotlinmania.pydanticcore`
- **Package source root**: `tmp/pydantic_core-2.50.5/python/pydantic_core/` (2 package `.py` modules)
- **Upstream source inventory (excl. tests/docs)**: 3 `.py`, 2 `.pyi`, 142 `.rs`
- **Sibling `kmpy-*` dependencies**: `kmpy-typing-extensions`

## Transliteration & Verification

```sh
./scripts/regenerate-python.sh
./scripts/regenerate-python.sh --check
./gradlew test
./gradlew build
```

[upstream]: https://github.com/pydantic/pydantic/tree/main/pydantic-core
