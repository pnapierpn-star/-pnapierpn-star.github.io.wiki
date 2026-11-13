Welcome to the -pnapierpn-star.github.io wiki!

<!DOCTYPE html>
<html lang="en" data-theme="light">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Paul Napierskie · Interdisciplinary Researcher &amp; Musician</title>

  <!-- Primary SEO Meta Tags -->
  <meta name="title" content="Paul Napierskie · Interdisciplinary Researcher &amp; Musician">
  <meta name="description" content="Paul Napierskie is an American interdisciplinary anthropologist, writer, independent scholar, and Soultone Cymbals endorsed musician based in Raymore, Missouri.">
  <meta name="keywords" content="Paul Napierskie, Anthropology, Modernist Literature, Liminality, Semiotics, Environmental Science, Soultone Cymbals, Southern New Hampshire University">
  <meta name="author" content="Paul Napierskie">
  <link rel="canonical" href="https://github.io">

  <!-- Open Graph / LinkedIn / Facebook Rich Preview Meta Tags -->
  <meta property="og:type" content="profile">
  <meta property="og:site_name" content="Paul Napierskie · Academic &amp; Research Wiki">
  <meta property="og:title" content="Paul Napierskie · Interdisciplinary Researcher &amp; Musician">
  <meta property="og:description" content="Interdisciplinary anthropologist, writer, independent scholar, and Soultone Cymbals endorsed musician exploring liminality, modernist literature, materiality, and semiotics.">
  <meta property="og:url" content="https://github.io">
  <meta property="og:locale" content="en_US">
  <meta property="profile:first_name" content="Paul">
  <meta property="profile:last_name" content="Napierskie">

  <!-- Twitter / X Rich Card Meta Tags -->
  <meta name="twitter:card" content="summary">
  <meta name="twitter:title" content="Paul Napierskie · Interdisciplinary Researcher &amp; Musician">
  <meta name="twitter:description" content="Interdisciplinary anthropologist, writer, independent scholar, and Soultone Cymbals endorsed musician based in Raymore, Missouri.">

  <!-- Structured Data (Schema.org Person) for Search Engines & Academic Indexing -->
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "Person",
    "name": "Paul Napierskie",
    "jobTitle": "Interdisciplinary Researcher",
    "description": "American interdisciplinary anthropologist, writer, independent scholar, and musician.",
    "address": {
      "@type": "PostalAddress",
      "addressLocality": "Raymore",
      "addressRegion": "MO",
      "addressCountry": "US"
    },
    "alumniOf": {
      "@type": "CollegeOrUniversity",
      "name": "Southern New Hampshire University"
    },
    "url": "https://github.io",
    "sameAs": [
      "https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7578619",
      "https://google.com",
      "https://researchgate.net",
      "https://academia.edu",
      "https://linkedin.com",
      "https://soultonecymbals.com"
    ]
  }
  </script>

  <style>
    :root {
      --bg-canvas: #ffffff;
      --bg-subtle: #f6f8fa;
      --bg-overlay: rgba(31, 35, 40, 0.5);
      --border-default: #d0d7de;
      --border-muted: #d8dee4;
      --fg-default: #1f2328;
      --fg-muted: #656d76;
      --accent-fg: #0969da;
      --success-fg: #1a7f37;
      --code-bg: rgba(175, 184, 193, 0.2);
      --btn-bg: #f6f8fa;
      --btn-hover: #f3f4f6;
      --primary-btn-bg: #1f883d;
      --primary-btn-hover: #1a7f37;
      --primary-btn-fg: #ffffff;
    }

    [data-theme="dark"] {
      --bg-canvas: #0d1117;
      --bg-subtle: #161b22;
      --bg-overlay: rgba(1, 4, 9, 0.75);
      --border-default: #30363d;
      --border-muted: #21262d;
      --fg-default: #e6edf3;
      --fg-muted: #848d97;
      --accent-fg: #2f81f7;
      --success-fg: #3fb950;
      --code-bg: rgba(110, 118, 129, 0.4);
      --btn-bg: #21262d;
      --btn-hover: #30363d;
      --primary-btn-bg: #238636;
      --primary-btn-hover: #2ea043;
      --primary-btn-fg: #ffffff;
    }

    * {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "Noto Sans", Helvetica, Arial, sans-serif;
      font-size: 16px;
      line-height: 1.6;
      color: var(--fg-default);
      background-color: var(--bg-canvas);
      transition: background-color 0.2s ease, color 0.2s ease;
    }

    /* Top Header Bar */
    .top-bar {
      background-color: var(--bg-subtle);
      border-bottom: 1px solid var(--border-default);
      padding: 14px 24px;
      position: sticky;
      top: 0;
      z-index: 100;
    }

    .top-bar-inner {
      max-width: 1200px;
      margin: 0 auto;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      flex-wrap: wrap;
    }

    .site-title {
      font-size: 18px;
      font-weight: 600;
      color: var(--fg-default);
      text-decoration: none;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .site-badge {
      font-size: 12px;
      font-weight: 500;
      color: var(--fg-muted);
      border: 1px solid var(--border-default);
      border-radius: 2em;
      padding: 1px 8px;
    }

    .header-actions {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .btn {
      background-color: var(--btn-bg);
      color: var(--fg-default);
      border: 1px solid var(--border-default);
      border-radius: 6px;
      padding: 5px 12px;
      font-size: 13px;
      font-weight: 500;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-family: inherit;
      transition: background-color 0.15s ease, border-color 0.15s ease;
    }

    .btn:hover {
      background-color: var(--btn-hover);
    }

    .btn-primary {
      background-color: var(--primary-btn-bg);
      color: var(--primary-btn-fg);
      border-color: transparent;
    }

    .btn-primary:hover {
      background-color: var(--primary-btn-hover);
    }

    .btn-sm {
      padding: 2px 8px;
      font-size: 12px;
      border-radius: 5px;
    }

    /* Main Grid Layout */
    .container {
      max-width: 1200px;
      margin: 32px auto;
      padding: 0 24px;
      display: grid;
      grid-template-columns: minmax(0, 1fr) 296px;
      gap: 32px;
      align-items: start;
    }

    .wiki-body {
      min-width: 0;
    }

    .wiki-page-header {
      border-bottom: 1px solid var(--border-default);
      padding-bottom: 12px;
      margin-bottom: 24px;
    }

    .wiki-page-header h1 {
      font-size: 2em;
      font-weight: 600;
      margin: 0 0 4px 0;
      line-height: 1.25;
    }

    .wiki-meta {
      font-size: 13px;
      color: var(--fg-muted);
    }

    h2 {
      font-size: 1.5em;
      font-weight: 600;
      border-bottom: 1px solid var(--border-muted);
      padding-bottom: 0.3em;
      margin-top: 32px;
      margin-bottom: 16px;
      scroll-margin-top: 76px;
    }

    h3 {
      font-size: 1.2em;
      font-weight: 600;
      margin-top: 24px;
      margin-bottom: 12px;
      scroll-margin-top: 76px;
    }

    p {
      margin-top: 0;
      margin-bottom: 16px;
    }

    ul {
      padding-left: 1.75em;
      margin-top: 0;
      margin-bottom: 16px;
    }

    li {
      margin-bottom: 8px;
    }

    li > ul {
      margin-top: 6px;
      margin-bottom: 6px;
    }

    a {
      color: var(--accent-fg);
      text-decoration: none;
    }

    a:hover {
      text-decoration: underline;
    }

    code {
      font-family: ui-monospace, SFMono-Regular, "SF Mono", Menlo, Consolas, monospace;
      font-size: 85%;
      background-color: var(--code-bg);
      padding: 0.2em 0.4em;
      border-radius: 6px;
    }

    hr {
      height: 1px;
      padding: 0;
      margin: 28px 0;
      background-color: var(--border-muted);
      border: 0;
    }

    .pub-header-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 12px;
      border-bottom: 1px solid var(--border-muted);
      padding-bottom: 0.3em;
      margin-top: 32px;
      margin-bottom: 16px;
      scroll-margin-top: 76px;
    }

    .pub-header-row h2 {
      border-bottom: none;
      padding-bottom: 0;
      margin: 0;
    }

    .pub-item {
      margin-bottom: 16px;
    }

    .pub-meta {
      display: block;
      font-size: 14px;
      color: var(--fg-muted);
      margin-top: 3px;
    }

    .pub-actions {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      margin-top: 6px;
    }

    .copied-badge {
      color: var(--success-fg);
      font-weight: 600;
    }

    /* Sidebar */
    .wiki-sidebar {
      position: sticky;
      top: 84px;
      border: 1px solid var(--border-default);
      border-radius: 6px;
      background-color: var(--bg-subtle);
      padding: 16px;
      font-size: 14px;
    }

    .sidebar-section + .sidebar-section {
      margin-top: 16px;
      padding-top: 16px;
      border-top: 1px solid var(--border-muted);
    }

    .wiki-sidebar h4 {
      font-size: 13px;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.03em;
      color: var(--fg-muted);
      margin: 0 0 10px 0;
    }

    .sidebar-nav {
      list-style: none;
      padding: 0;
      margin: 0;
    }

    .sidebar-nav li {
      margin-bottom: 6px;
    }

    .sidebar-nav ul {
      list-style: none;
      padding-left: 14px;
      margin-top: 4px;
      margin-bottom: 6px;
      border-left: 1px solid var(--border-default);
    }

    .sidebar-nav a {
      color: var(--fg-default);
      display: block;
      padding: 2px 0;
    }

    .sidebar-nav a:hover {
      color: var(--accent-fg);
      text-decoration: none;
    }

    .sidebar-external a {
      color: var(--accent-fg);
    }

![alt](url)