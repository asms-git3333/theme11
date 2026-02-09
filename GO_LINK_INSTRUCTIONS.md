# Go Link / Redirect Page Update Instructions

## Overview

This theme uses redirect pages (HTTrack-captured) as "/go links" — intermediate pages that redirect visitors to external affiliate or partner URLs. These are located in the `/spela-nu/` directory and other directories that mirror external domains.

## How Redirect Pages Work

Each redirect page is a simple HTML file with a `<META HTTP-EQUIV="Refresh">` tag that immediately redirects visitors to a target URL. The format is:

```html
<HTML>
<HEAD>
<META HTTP-EQUIV="Content-Type" CONTENT="text/html;charset=UTF-8">
<META HTTP-EQUIV="Refresh" CONTENT="0; URL=https://target-url.com/">
<TITLE>Page has moved</TITLE>
</HEAD>
<BODY>
<A HREF="https://target-url.com/"><h3>Click here...</h3></A>
</BODY>
</HTML>
```

## Current /Go Links (Affiliate Redirects)

These are the redirect pages that point to **external affiliate/partner sites** and need updating when affiliate URLs change:

| Redirect Page | Current Destination | Purpose |
|---|---|---|
| `spela-nu/basta-casinon/index.html` | `https://epiccasinos.net/` | Best casinos CTA |
| `spela-nu/betting-utan-svensk-licens/index.html` | `https://epiccasinos.net/?type=Betting` | Betting CTA |
| `spela-nu/casinon-snabba-uttag/index.html` | `https://epiccasinos.net/` | Fast withdrawal casinos CTA |
| `spela-nu/eu-casinon/index.html` | `https://epiccasinos.net/` | EU casinos CTA |
| `spela-nu/nya-casinon/index.html` | `https://epiccasinos.net/` | New casinos CTA |
| `spela-nu/skattefria-casinon/index.html` | `https://epiccasinos.net/` | Tax-free casinos CTA |

## Internal Redirects (Homepage Fallbacks)

These redirect pages point back to the homepage (`../index.html` or similar relative paths). They exist because the original site had links to external domains that HTTrack captured as local directories:

| Redirect Page | Notes |
|---|---|
| `betblocker.org/index.html` | Responsible gambling tool |
| `gamban.com/index.html` | Gambling blocking software |
| `gamblersanonymous.org.uk/index.html` | Gambling support |
| `spelberoende.se/index.html` | Swedish gambling addiction help |
| `spelberoende.se/vad-kan-man-gora/index.html` | What to do about gambling |
| `spelpaus.se/index.html` | Swedish gambling pause service |
| `stodlinjen.se/index.html` | Swedish support hotline |
| `betting/index.html` | Betting page |
| `curacao-casinon/index.html` | Alternate Curacao page |
| `eu-casinon/index.html` | Alternate EU page |
| `nordiska-casino/index.html` | Nordic casino page |
| `utlandska-casinon/index.html` | Alternate international page |
| `spela/all-casinos/index.html` | All casinos listing |

### Social Media / Profile Redirects

| Redirect Page | Notes |
|---|---|
| `linkedin.com/in/jonas-mellin-hagstrom/index.html` | Team member LinkedIn |
| `linkedin.com/in/madeleine-johansson/index.html` | Team member LinkedIn |
| `linkedin.com/in/richard-malmstrom/index.html` | Team member LinkedIn |
| `twitter.com/jonasmcasino/index.html` | Team member Twitter |
| `twitter.com/jonasmhagstrom/index.html` | Team member Twitter |
| `twitter.com/madeleinecasino/index.html` | Team member Twitter |
| `twitter.com/rmalmstrom_gaming/index.html` | Team member Twitter |
| `x.com/cusl_com/index.html` | Brand X/Twitter |
| `se.pinterest.com/CUSLcom/index.html` | Brand Pinterest |
| `orcid.org/0000-0000-0000-0000/index.html` | ORCID profile |
| `orcid.org/0000-0003-1234-5678/index.html` | ORCID profile |
| `orcid.org/0000-0003-5678-1234/index.html` | ORCID profile |

### Game Developer Redirects

| Redirect Page | Notes |
|---|---|
| `spelutvecklare/evolution/index.html` | Evolution Gaming |
| `spelutvecklare/netent/index.html` | NetEnt |
| `spelutvecklare/pragmatic-play/index.html` | Pragmatic Play |
| `spelutvecklare/quickspin/index.html` | Quickspin |

### Browser Variant Redirects

Every content page has `/Firefox/index.html` and `/i/index.html` variants that redirect to the homepage. These are artifacts of the HTTrack crawl and can be left as-is.

## How to Update a Go Link

To change where a redirect page points to, edit the `index.html` file and update both the `META Refresh` URL and the `<A HREF>` URL:

### Example: Update `spela-nu/basta-casinon/index.html`

**Before:**
```html
<META HTTP-EQUIV="Refresh" CONTENT="0; URL=https://epiccasinos.net/">
...
<A HREF="https://epiccasinos.net/"><h3>Click here...</h3></A>
```

**After:**
```html
<META HTTP-EQUIV="Refresh" CONTENT="0; URL=https://new-affiliate-url.com/">
...
<A HREF="https://new-affiliate-url.com/"><h3>Click here...</h3></A>
```

## Where Go Links Are Referenced in Content Pages

The go links are referenced throughout the content pages as `href` attributes on CTA buttons and links. Search for `spela-nu/` in the content HTML files to find all references:

- `spela-nu/basta-casinon/index.html` — referenced in casino list sections (SPELA buttons)
- `spela-nu/betting-utan-svensk-licens/index.html` — referenced in betting sections
- `spela-nu/casinon-snabba-uttag/index.html` — referenced in fast withdrawal sections
- `spela-nu/eu-casinon/index.html` — referenced in EU casino sections
- `spela-nu/nya-casinon/index.html` — referenced in new casino sections
- `spela-nu/skattefria-casinon/index.html` — referenced in tax-free casino sections

## Adding a New Go Link

1. Create a new directory under `spela-nu/` (e.g., `spela-nu/new-category/`)
2. Create an `index.html` file with the redirect template:

```html
<HTML>
<HEAD>
<META HTTP-EQUIV="Content-Type" CONTENT="text/html;charset=UTF-8">
<META HTTP-EQUIV="Refresh" CONTENT="0; URL=https://your-target-url.com/">
<TITLE>Page has moved</TITLE>
</HEAD>
<BODY>
<A HREF="https://your-target-url.com/"><h3>Click here...</h3></A>
</BODY>
</HTML>
```

3. Reference the new go link in your content pages with `href="spela-nu/new-category/index.html"`
