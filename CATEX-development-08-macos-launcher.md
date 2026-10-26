# macOS launcher audit

> The Bash launcher builds and serves the Vite app on loopback.

`start-server.sh` supports default build+serve, `--no-build`, compatibility `--clean`, `--port PORT`, and `--no-open`. It changes to the script directory; checks port syntax, npm, dependencies, and build output; then invokes `vite preview --host 127.0.0.1 --strictPort`. Occupied ports fail rather than selecting another.

```sh
./start-server.sh
./start-server.sh --no-build --port 3000
```

The source development note reports syntax, build, lint, HTTP asset, and browser checks. This audit verified script contents, but did not rerun launcher-specific scenarios. See [macOS launcher](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-deployment-mac-launcher).

## Related

- [Code locations](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-code)
- [Current implementation audit](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-status)
- [Interface foundation](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-01-interface-overhaul)
