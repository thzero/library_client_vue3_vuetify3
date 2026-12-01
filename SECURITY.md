# Security policy

## Supported versions

| Version | Supported |
|---|---|
| 0.19.x | Yes |
| Older | No |

Only the latest minor release receives security fixes. Upgrade before reporting.

## Reporting a vulnerability

Do not open a public issue for a security problem.

Report it privately through [GitHub security advisories](https://github.com/thzero/library_client_vue3_vuetify3/security/advisories/new). Include:

- the version of `@thzero/library_client_vue3_vuetify3` affected
- a description of the problem and its impact
- steps or code to reproduce it

You should get an acknowledgment within 7 days. Once a fix is released the advisory is published with credit to the reporter, unless you ask otherwise.

## Deployment notes

- Requires a `library_client_vue3` release that provides `safeUrl` and `sanitizeHtml`. Keep the peer dependency in step.
- Copyright and open source links render as text unless the url is `http(s)` or a path on the same origin.
- `messageRaw` on the confirmation dialog renders sanitized HTML. Keep user supplied values out of it anyway and pass only trusted content.
- Markdown is rendered through `library_client`'s `MarkupParserService.render`, which sanitizes it with DOMPurify. Pass rendered markdown to `v-html` only through `render`, never straight from `marked`.
- The markdown styles are bundled from `github-markdown-css`, not loaded from a CDN.
