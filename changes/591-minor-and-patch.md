### Changes

- **The Reality Bridge runs on Biscuit 7 (next, refs #591)**: `@biscuit-auth/biscuit-wasm@0.7.0`, built on the
  `biscuit-auth@7.0.0` core, its versioned locks updated with it. Tokens, keys and stored root keys read as before
  (`ed25519-private/…`); the Bridge's code moved off the removed `KeyPair` class to `PrivateKey`, and reads the
  library's new error encoding (`{ type: 'failed_logic', … }`) to give the same verdicts. A token with an ECDSA block
  now lists the other form of that block's signature among its revocation ids, as the specification asks, so revoking
  one form revokes both. The cross-check (`npm run reality:xcheck`) runs the specification's current samples
  (`eclipse-biscuit/biscuit` at `1cef268`, three more: secp384r1 and a forward symbol reference) against the Rust crate
  at `=7.0.0`. For contributors, `@biomejs/biome@2.6.12` (a union type that fits on one line is now written on one
  line), `playwright@1.66.1` with the Linux browser jobs' image (`mcr.microsoft.com/playwright:v1.66.1-noble`, pinned
  by its index digest) moved with it, `typescript@7.1.2`, `vite@8.4.5`, `knip@6.58.0` and the Studio Server's
  `jose@6.3.1`. `npm run e2e:pwa` reads WebKit's teardown in its newer wording too
  (`Cache API operation failed: Context is stopped`, only after every check passed), as `npm run e2e` already did.
