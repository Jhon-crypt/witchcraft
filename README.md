# Witchcraft

Witchcraft is a high-performance code editor based on [Zed](https://github.com/zed-industries/zed), with Witchcraft account auth, agent workflows, and product branding.

- Website: [witchcraft.insanelabs.org](https://witchcraft.insanelabs.org)
- Repository: [github.com/Jhon-crypt/witchcraft](https://github.com/Jhon-crypt/witchcraft)

---

### Developing

- [Building for macOS](./docs/src/development/macos.md)
- [Building for Linux](./docs/src/development/linux.md)
- [Building for Windows](./docs/src/development/windows.md)

### Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md).

### Licensing

This project includes code licensed under GPL/AGPL and other open-source licenses from the upstream Zed project. License information for third-party dependencies must be correctly provided for CI to pass.

We use [`cargo-about`](https://github.com/EmbarkStudios/cargo-about) to automatically comply with open source licenses. If CI is failing, check the following:

- Is it showing a `no license specified` error for a crate you've created? If so, add `publish = false` under `[package]` in your crate's `Cargo.toml`.
- Is the error `failed to satisfy license requirements` for a dependency? If so, first determine what license the project has and whether this system is sufficient to comply with this license's requirements. If you're unsure, ask a lawyer. Once you've verified that this system is acceptable add the license's SPDX identifier to the `accepted` array in `script/licenses/zed-licenses.toml`.
- Is `cargo-about` unable to find the license for a dependency? If so, add a clarification field at the end of `script/licenses/zed-licenses.toml`, as specified in the [cargo-about book](https://embarkstudios.github.io/cargo-about/cli/generate/config.html#crate-configuration).
