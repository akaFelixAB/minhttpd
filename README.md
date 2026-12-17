# minhttpd

A minimal HTTP 1.0 server written in C with a tiny assembly `_start`. No libc—just Linux syscalls, raw sockets, and basic file serving.

Built mostly to mess around with raw syscalls, socket programming, and seeing how small a working HTTP server can get.

## Features

- **No libc:** Links directly against nothing, using raw Linux syscalls in `start.S`.
- **Single-file serving:** Serves one static file over HTTP to browsers, `curl`, `ncat`, etc.
- **Fork-per-connection:** Spawns a child process via `fork()` for each incoming client.
- **Raw sockets:** All socket setup and teardown is done manually in C.

## Build

```sh
# Release (~6.6 KB)
make release
# Output: build/minhttpd

# Debug
make debug
# Output: build/minhttpd-debug
```

## Usage

```bash
./build/minhttpd <file-to-serve> [port]
```

If you omit [port], it defaults to 8080.

### Example

```bash
./build/minhttpd test.html 8080
```

Then hit `http://127.0.0.1:8080/` in a browser or with curl:

```bash
curl http://127.0.0.1:8080/
```

## How it works

Binds and listens on the specified port (default 8080).
Accepts a TCP connection and forks a process to handle it.
Reads the request until the end of the headers (\r\n\r\n or \n\n).
Sends back HTTP/1.1 200 OK with the file contents, or 404 Not Found if the file doesn't exist.
Closes the connection.

## Files

- `httpd.c`: Server loop, socket setup, request parsing, and file serving.

- `start.S`: Custom _start entry point and syscall wrappers.

- `Makefile`: Build targets for debug and release.

- `test.html`: Sample file to serve.

## Notes

Serves a single file only (no directory listing or routing).
Not a full HTTP spec implementation—no keep-alive, and no response headers beyond the status line.
Compiled with -nostdlib, -ffreestanding, and static linking.

## License

MIT. See LICENCE for details.
