## PrivKey

Security-first, open-source tools for Bitcoin, Lightning, and Nostr. FROST threshold signing, self-custodial key management, and high-performance relays in Rust, Zig, and C. MIT licensed and self-hostable.

**Keep**, self-custodial key management for Nostr and Bitcoin, so no single device holds the whole key: [keep](https://github.com/privkeyio/keep) (Rust), [keep-android](https://github.com/privkeyio/keep-android) (Kotlin), [keep-esp32](https://github.com/privkeyio/keep-esp32) (C), [keep-startos](https://github.com/start9-community/keep-startos) (TypeScript), [keep-node](https://github.com/privkeyio/keep-node) (Nix).

**Multisig without a single point of failure.** 2-of-3 multisig is the common standard for self-custody: keys on separate devices, places, or people, and any two can sign. Keep does this with FROST threshold signatures ([RFC 9591](https://www.rfc-editor.org/rfc/rfc9591)). Two of three shares produce one ordinary Taproot signature, so a spend is smaller than script multisig and looks like single-sig on chain. With distributed key generation the full key is never assembled. Relays carry only encrypted, signed messages, and there is no PrivKey server to trust. [Details](https://github.com/privkeyio/keep/blob/main/docs/SECURITY.md#frost-threat-model).

**Libraries**: [libnostr-c](https://github.com/privkeyio/libnostr-c), [libnostr-z](https://github.com/privkeyio/libnostr-z).

**Tools**: [wisp](https://github.com/privkeyio/wisp) (Nostr relay), [noz](https://github.com/privkeyio/noz) (Nostr CLI), [taproot-assets-rest-gateway](https://github.com/privkeyio/taproot-assets-rest-gateway), [bosun](https://github.com/privkeyio/bosun) (Bitcoin PR triage).

We do security research and upstream the fixes: memory-safety, DoS, and consensus hardening across Bitcoin Core, Bitcoin Knots, Core Lightning, LDK, BDK, rust-miniscript, ZF FROST, Lightning BOLTs, and more. Full list at [privkey.io](https://privkey.io/#contributions).

Building since 2018. [privkey.io](https://privkey.io) · [information@privkey.io](mailto:information@privkey.io) · [book a consultation](https://privkey.setmore.com)
