# Presentation Agent — Microsoft Copilot App migration source

The primary product target is now a **Microsoft-hosted app built with Microsoft Copilot Studio Apps / New app**. The existing GitHub Pages, GitHub Actions, Next.js, and Teams package assets are retained as migration reference and as an optional external-runtime fallback only.

## Primary build path

1. In Microsoft Copilot Studio, enable the new experience and open **Apps → New app**.
2. Use `copilot-studio-app/APP_BUILDER_PROMPT.md` as the natural-language build input.
3. Use `copilot-studio-app/ACCEPTANCE_TESTS.md` during interactive preview.
4. Resolve build, connection, policy, and required-setting validation messages.
5. Select **Publish**, verify the published URL, then **Share** with the intended users or group.

## Migration inputs

- `copilot-studio-app/APP_BUILDER_PROMPT.md` — complete App Builder prompt and defaults.
- `copilot-studio-app/ACCEPTANCE_TESTS.md` — preview, publishing, security, and sharing checks.
- `docs/`, `app/`, `lib/`, `worker/`, and `scripts/` — reference implementation and behavior.
- `teams-app/` — legacy Teams personal-tab package; not the primary product.

## External runtime policy

Do not use GitHub hosting for the main application. Keep an external runtime only if a validated requirement cannot be satisfied by Microsoft-hosted Copilot Studio app capabilities, such as exporting a standalone HTML presentation to an unauthenticated external audience. Store external URLs and credentials as governed environment configuration; never expose secrets in the browser.
