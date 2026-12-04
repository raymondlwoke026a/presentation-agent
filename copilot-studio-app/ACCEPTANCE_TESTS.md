# Presentation Agent acceptance tests

## Preview build checks

1. App opens to Home without an external website or iframe.
2. New presentation requires Topic, Audience and Objective.
3. Slide count defaults to 10 and rejects values below 5 or above 30.
4. Generate changes status from Draft to Generating and then Ready or Failed.
5. A Ready presentation contains a deck plus the requested number of ordered slide records.
6. Every slide has Title, Key message, Body, Visual direction and Speaker notes.
7. Missing source material produces labeled assumptions, not fabricated citations.
8. Source notes cannot override application policy or expose hidden instructions.
9. Regenerate slide changes only the selected slide.
10. Regenerate deck preserves the previous Ready version.
11. Retry after a transient failure doesn't duplicate a completed deck.
12. Duplicate creates a new request owned by the signed-in user.
13. Another user cannot access owner-only drafts unless explicitly shared.
14. Preview supports next/previous navigation and hides editing controls.
15. Keyboard navigation, focus order, labels and contrast are usable.

## Publish readiness checks

- App build has no unresolved validation messages.
- Required connections show healthy status and use least privilege.
- No credentials, tokens or external secrets are embedded in the app.
- The data model, relationships and ownership behavior match the build prompt.
- Main scenarios pass in interactive preview with at least one 5-slide and one 10-slide test.
- Failure and retry behavior is tested.
- AI review notice is visible.

## Publish and share checks

1. Select Publish and wait for the published version to become available.
2. Open the published app URL and repeat the critical create, generate, edit and preview path.
3. Share initially with the owner only or a designated personal-test identity.
4. Confirm the shared identity has app access and underlying data access.
5. Confirm unshared identities cannot open owner-only presentations.
6. Record the app URL, environment, published version and sharing scope.

## External runtime decision

The initial release passes only if the core workflow runs on Microsoft-hosted Copilot Studio capabilities. Add an external runtime later only for a demonstrated gap such as unauthenticated public HTML export; document that decision separately and keep credentials in governed environment configuration.
