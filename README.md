# Manya Prakash — Professional Profile Card

A self-contained, responsive personal profile page for Manya Prakash, designed as a polished technical hiring assignment. It runs offline in a browser and uses no framework, build step, CDN, external font, or network request.

## Run

Open `index.html` directly in a modern desktop or mobile browser. A local server is optional for testing hosted-only sharing behavior:

```powershell
py -m http.server 8000
```

Then visit `http://localhost:8000/`. This command is not required to use the page.

## Features

- Responsive profile card with a custom MP monogram, education, professional status, bio, and skill badges.
- Purpose-built light and dark themes, with reduced-motion support and a keyboard-accessible theme control.
- Theme preference detection from `prefers-color-scheme` on first visit; manual selection is retained using `localStorage` when available.
- A working **Save contact** action that generates a standards-compatible vCard 3.0 file in-browser.
- A **Share profile** action using the Web Share API on hosted pages, with a secure-context clipboard fallback. Direct `file:` use gives clear guidance rather than trying to share an invalid local path.
- Semantic landmarks, heading hierarchy, focus states, accessible icon labels, and a polite live region for interaction feedback.

## Technology

- One `index.html` file containing semantic HTML5, modern CSS3, inline SVG icons, and vanilla JavaScript.
- Browser-native `Blob`, object URL, `URL.revokeObjectURL`, `localStorage`, `matchMedia`, Web Share, and Clipboard APIs.

## Updating profile details

The `profile` object near the bottom of `index.html` is the canonical runtime configuration. Update the name, role, status, education, bio, skills, and optional `email`, `phone`, or `website` values there; JavaScript safely populates the matching profile content on page load. Optional contact values are blank by default and are omitted from the vCard until real values are supplied.

## Theme behavior

A tiny script in the document `<head>` sets the initial theme before the page paints. It safely reads the saved preference if possible, otherwise follows the system appearance. The main script updates the toggle’s accessible state and attempts to persist a manual selection; blocked or unavailable storage never prevents the theme from working in the current session.

## vCard behavior

Selecting **Save contact** creates a fresh vCard 3.0 payload for every click. Special characters and line breaks are escaped, long lines are folded at 75 UTF-8 octets, and only configured optional fields are emitted. A `Blob` and temporary object URL trigger `Manya-Prakash.vcf`; the URL is revoked afterward. An error message is shown if creating or initiating the download fails.

## Accessibility notes

The interface uses native buttons, semantic `<main>`, `<article>`, `<header>`, sections and headings, a skip link, visible `:focus-visible` outlines, 44px-or-larger icon targets, decorative SVGs hidden from assistive technology, and visible feedback in a screen-reader live region. Motion is substantially reduced when the user requests it.

## Testing performed

The following checks were run against the final source:

- JavaScript syntax validation for both embedded scripts: passed.
- `git diff --check`: passed (no whitespace errors).
- Static source review: passed—no dependencies, remote asset references, unsafe HTML injection, or inline event handlers.
- Node-based browser-API simulation: passed for system preference and manual theme switching, blocked storage and subsequent system changes, repeated vCard generation and URL cleanup, download failure feedback, local-file share guidance, and clipboard fallback after a Web Share failure. Separately checked vCard escaping and UTF-8 line folding.
- Calculated contrast for eight representative text/background pairs in both themes; each was at least 4.5:1. These calculations do not replace a full rendered contrast audit.
- Headless Chrome 159 with Playwright Core over a temporary localhost server: tested 320 × 568, 375 × 812, 390 × 844, 768 × 1024, 1366 × 768, and 1920 × 1080 in both system themes. Checked content bounds, avatar visibility, document overflow, theme toggling and reload persistence, console errors, and unexpected requests. Captured and reviewed mobile and desktop screenshots in both themes.
- In Chrome, checked keyboard tab order and visible focus styling; downloaded the contact card twice and verified both filenames and exact contents. Tested the actual clipboard fallback after an injected Web Share failure, and checked feedback for injected clipboard and download failures.

Direct `file:` rendering was not automated because the browser tool blocked that protocol. Native operating-system share-sheet behavior, importing the downloaded contact into a contacts app, 200% browser zoom, other browsers, and a full accessibility audit remain manual checks. API failure tests intentionally injected failures and do not prove every browser-specific failure mode.

## Optional GitHub Pages deployment

Create a repository, commit `index.html` and `README.md`, push to GitHub, then enable **Settings → Pages → Deploy from a branch** and select the branch root. Once hosted via HTTPS, the share control can use the hosted page URL.

## Known limitations

Browsers may choose where downloaded files are saved or prompt the visitor; a website cannot verify that a downloaded `.vcf` was imported into a contacts application. The share control deliberately cannot share a `file:` URL, because it would expose a local-only address that recipients cannot open.
