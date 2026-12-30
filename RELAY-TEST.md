# Self-hosted relay test builds

These experimental v1.0.7 builds use an optional HTTPS origin in the existing
pairing URL. The host ID, fingerprint, short-lived pairing code, expiry and
direct address candidates use the upstream format. No additional discovery
server is needed. Use an isolated test account and device.

1. Run a compatible v4 relay with a publicly trusted certificate and allow the
   serving host's endpoint ID. Set the same origin in **both** the serving
   process and the process displaying the QR. A shell variable does not
   change a running service or a GUI opened through Finder.
2. In the extracted macOS bundle, run these in separate terminals as the same
   user. Use a test account with session sharing enabled and no other Tern
   service. An installed user service can instead use the upstream
   `--relay https://relay.example.com` flag. If the CLI cannot find a managed
   service, use the desktop Connect from mobile sheet.

   ```sh
   TERN_RELAY_URL=https://relay.example.com ./Tern.app/Contents/MacOS/tern remote serve --user
   TERN_RELAY_URL=https://relay.example.com ./Tern.app/Contents/MacOS/tern remote pair
   ```

3. Start the test Android app, scan and check the origin and host fingerprint
   before confirming. A confirmed custom origin is saved by endpoint ID in
   the config directory (`relay-<base32 id>`). Reopening uses the saved URL,
   then the environment if no mapping exists, then the original default.
   An invalid configured origin fails the relay leg. Direct links remain usable.
   A new custom code updates that host's mapping. Disconnect first. To clear
   it remove the corresponding mapping with the app stopped.
4. Check the session with UDP unavailable on a test network, then restore UDP
   and inspect the actual path. Verify reconnection after reopening the app.
   Never post a QR or its URL in a bug report.

Artifacts are public test builds, not notarized releases. The APK uses an
ephemeral debug key and the upstream package name, so use a separate test
device or emulator. No signing credentials, push service or release upload
are configured. A stock client ignores the relay field. The host service's
command-line override is not automatically propagated to a separate QR process.
