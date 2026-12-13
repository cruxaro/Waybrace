# Install Waybrace v0.1.0

Download a package and `SHA256SUMS` from the
[private v0.1.0 release](https://github.com/cruxaro/Waybrace/releases/tag/v0.1.0).
The archives are unsigned. Verify the matching SHA-256 entry before extraction.
On Linux use `sha256sum` and select the x86-64 archive. Linux requires glibc 2.36
or later. Use the system CA roots for public HTTPS provider connections.

```sh
archive=waybrace-v0.1.0-aarch64-apple-darwin.tar.gz
grep -F "  $archive" SHA256SUMS | shasum -a 256 -c -
work=$(mktemp -d)
tar -xzf "$archive" -C "$work"
cd "$work"
./waybrace --version
./waybrace check-config --config waybrace.example.toml
```

From source use the pinned Rust toolchain with a native C compiler, CMake,
and Python 3 for packaging. Run `cargo install --locked --path .` or
`sh scripts/build-candidate.sh dist` on a supported native target.

Keep a private, owner-only configuration and database directory.

```sh
umask 077
mkdir -p "$HOME/.local/share/waybrace"
cp waybrace.example.toml "$HOME/.local/share/waybrace/gateway.toml"
```

The example uses synthetic protocol mocks and synthetic prices. Read the
repository quickstart before serving it. To enable a commercial target,
follow the separate deployment policy and configure accurate prices and
budgets before provisioning any production key.

The Docker runtime uses uid and gid 10001 and the persistent directory
`/var/lib/waybrace`. Use a trusted Linux host-network deployment with
loopback listeners. Ordinary container port publishing cannot reach a
listener bound only to container loopback. On Docker Desktop do not assume
the Linux host loopback topology.

Resolve secrets through the configured environment references. Put the
absolute ledger path `/var/lib/waybrace/waybrace.sqlite3` in a read-only
configuration mount. Provision keys while the serving process is stopped.

```sh
docker build -t waybrace:v0.1.0 .
docker volume create waybrace-data
docker run --rm --network host --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,size=16m --cap-drop ALL \
  --security-opt no-new-privileges \
  --env WAYBRACE_MOCK_TOKEN --env WAYBRACE_ANTHROPIC_MOCK_TOKEN \
  --env WAYBRACE_OPERATIONS_TOKEN \
  --mount type=bind,src="$PWD/gateway.toml",dst=/etc/waybrace.toml,readonly \
  --mount type=volume,src=waybrace-data,dst=/var/lib/waybrace \
  waybrace:v0.1.0 serve --config /etc/waybrace.toml
```

For a bind-mounted database directory, arrange ownership for uid 10001 and
mode 0700 before starting the container. Never move or remove the lock file
while the gateway is active. Stop the process before replacing configuration
or restoring a stopped-database backup.
