# hardmTLS

**hardmTLS** is an open-source Rust shared library (`libhardmtls.so` / `libhardmtls.dylib` / `hardmtls.dll`) that implements hardware-backed mutual TLS (mTLS) client certificate signing as an **OpenSSL 3.x Provider** and drop-in replacement for Google's [Enterprise Certificate Proxy (ECP)](https://cloud.google.com/endpoint-verification/docs/ecp-overview).

Originally developed as part of [WIF Bunker](https://github.com/jay0lee/wif-bunker), hardmTLS is preserved here as a standalone library for projects that need hardware-backed mTLS signing with `google-auth` / OpenSSL 3.x.

## Supported Hardware Backends

| Backend | Platforms | Hardware |
| :--- | :--- | :--- |
| **PKCS#11** (`src/backends/pkcs11.rs`) | Linux, macOS, Windows | Linux TPM 2.0 (`libtpm2_pkcs11.so`), YubiKey PIV (`libykcs11` / OpenSC), HSMs |
| **Windows NCrypt / CNG** (`src/backends/win_ncrypt.rs`) | Windows | Windows TPM 2.0 (Platform Crypto Provider), Smart Card KSP / YubiKey Minidriver |
| **macOS Security.framework** (`src/backends/mac_se.rs`) | macOS | Apple Secure Enclave / CryptoTokenKit & Keychain |

## Exported C ABI (ECP-Compatible)

Both `libs.ecp_client` and `libs.tls_offload` in `certificate_config.json` point to the single compiled `hardmtls` shared library:

- `GetCertPemForPython(config_path, cert_holder, cert_holder_len)` — retrieves the PEM-encoded client certificate from the configured hardware keystore.
- `SignForPython(config_path, input, input_len, output, output_len)` — signs a digest with the hardware-resident private key.
- `ConfigureSslContext(sign_func, cert, ctx)` — registers the built-in `hardmtls` OpenSSL 3.x Provider (`KEYMGMT` + `SIGNATURE`) and attaches the client cert and hardware-backed `EVP_PKEY` to the caller's OpenSSL `SSL_CTX*`.

> **Important (Shared OpenSSL):** When loaded into the same process as Python's `_ssl` module, `hardmtls` must dynamically link against the **same shared OpenSSL 3.x library** (`libssl` / `libcrypto`) as Python so both share a single `OSSL_LIB_CTX`.

## Building & Testing

```bash
# Format check
cargo fmt --all -- --check

# Clippy (pedantic)
cargo clippy --all-targets --all-features -- -D warnings

# Run tests (unit + OpenSSL 3 Provider E2E + mTLS handshake tests)
cargo test --all-features

# Build release shared library
cargo build --release
```

## Documentation

- [Design & Architecture Plan](docs/hardmtls-plan.md)
- [Security Analysis (OpenSSL Provider Audit)](docs/security-analysis.md)

## License

Apache License 2.0 — see [LICENSE](LICENSE).
