# Self-hosted relay test builds

## Compatibility with stock 1.0.7

| Serving host | Client | Expected route |
| --- | --- | --- |
| Stock, default | Fork, fresh profile | No relay fields. Use official relay or direct UDP. |
| Stock, custom `--relay` | Fork | Set the same origin on the client. The old QR cannot advertise it. |
| Fork, official plus custom | Stock | Stock ignores both new fields. Keep the official relay registered for fallback. |
| Fork, custom only | Stock | Only direct paths work. No automatic registration with the official relay. |
| Fork, multiple | Fork | One QR. Select a relay that the host is registered on. |

The app version and WebSocket protocol version are independent. This test
targets v1.0.7 clients with hybrid IDs, not older relay protocols. The original
v1 fields come first and are unchanged. A code never swaps the host key for a
relay identity. Test with a fresh profile to exclude remembered direct paths.

These experimental v1.0.7 builds use an optional HTTPS origin in the existing
pairing URL. The host ID, fingerprint, short-lived pairing code, expiry and
direct address candidates use the upstream format. No additional discovery
server is needed. Use an isolated test account and device.

1. Run compatible v4 relays with publicly trusted certificates and allow the
   host's endpoint ID on each one. Add this field to the host's settings.json
   and restart the user service and QR process. Omitted or empty means
   `https://my.omp.sh` alone. A nonempty list replaces the default.

   ```json
   { "relay_urls": ["https://my.omp.sh", "https://relay.example.com"] }
   ```

   Up to eight unique origins may be configured. The user service registers
   the same host ID on each. Additional endpoints bind ephemeral UDP ports
   on the same interface. Direct UDP 8376 remains on the first endpoint.
2. In the extracted macOS bundle, run these in separate terminals as the same
   user. Use a test account with session sharing enabled and no other Tern
   service. An installed user service can instead use the upstream
   `--relay https://relay.example.com` flag. If the CLI cannot find a managed
   service, use the desktop Connect from mobile sheet.

   ```sh
   ./Tern.app/Contents/MacOS/tern remote serve --user
   ./Tern.app/Contents/MacOS/tern remote pair
   ```

3. Start the test Android app, scan the single code and tap Relay to cycle
   through the advertised origins. Check the selected origin and host fingerprint
   before confirming. A confirmed custom origin is saved by endpoint ID in
   the config directory (`relay-<base32 id>`). A one-process override takes
   precedence over a saved choice, then the first configured URL, then the
   original default. For example, use
   `TERN_RELAY_URL=https://relay.example.com tern remote windows user@ID`
   to select a relay for one invocation, or apply the same prefix to
   `tern remote pair` to advertise just one URL. The QR must fit 1024 bytes.
   Desktop pairing uses the first advertised relay. A running GUI does not
   inherit a new invocation's environment.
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
