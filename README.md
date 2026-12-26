# perf-server

Server for the [Embassy](https://github.com/embassy-rs/embassy) network throughput hardware-in-the-loop tests.

| Port | TCP | UDP |
|------|-----|-----|
| 4321 | download (server sends) | |
| 4322 | upload (server receives) | |
| 4323 | echo | |
| 4324 | TLS download | download |
| 4325 | TLS upload | upload |
| 4326 | TLS echo | |

TLS uses a self-signed certificate generated at startup.

`deploy.sh` builds it and installs it as a systemd service on the test host.

## License

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or [MIT license](LICENSE-MIT) at your option.
