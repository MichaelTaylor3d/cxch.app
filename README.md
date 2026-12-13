# cxch.app (GitHub Pages deploy)

Static export of the cMojo wrapped-XCH dApp, served by GitHub Pages.

- Source: `C:\Users\micha\workspace\dig_network\dig_ecosystem\modules\dapps\cxch.app\app`
  (Next.js 15 static export, `output: "export"`; artifact is `app/out/`).
- Built with the values in `app/.env.example`
  (`NEXT_PUBLIC_COINSET_API=https://api.coinset.org`, `NEXT_PUBLIC_DEFAULT_FEE_MOJOS=100000000`)
  and `NEXT_PUBLIC_SITE_URL=https://cxch.app`.
- No WalletConnect project id is in the repo, so this build has none: "Connect wallet" shows a
  "Missing NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID" error until rebuilt with one.

## Update

```
cd <source>\app
npm ci
npm run build:wasm          # wasm-pack; needs Rust + wasm32 target + clang
NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID=<id> NEXT_PUBLIC_COINSET_API=https://api.coinset.org \
  NEXT_PUBLIC_DEFAULT_FEE_MOJOS=100000000 NEXT_PUBLIC_SITE_URL=https://cxch.app npm run build
# copy out/* here (keep CNAME, .nojekyll, README.md)
git add -A && git commit -m "Update build" && git push
```
