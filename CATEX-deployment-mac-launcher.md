# macOS launcher

The Bash launcher uses the existing Vite commands; Windows retains its PowerShell launcher.

## Run

```sh
./start-server.sh
./start-server.sh --no-build --port 3000
```

Default builds and serves on `http://127.0.0.1:8080`. Use `--no-open` to keep the browser closed. It accepts an absolute script path from any current directory.

## Behavior

The launcher checks Node/npm dependencies, port availability, build success, and built entry page. It binds only to loopback and fails on occupied ports instead of selecting another port. Vite cleans build output. `--clean` remains accepted for compatibility.

## Evidence

The source note reports Bash syntax, build, lint, browser, and HTTP checks passed. See [Current implementation audit](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-status) and [Capability baseline](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-capabilities).
