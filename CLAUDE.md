# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A static HTML reference guide for natural history, currently focused on trees and shrubs at Point Reyes National Seashore. No build system, framework, or dependencies — pure HTML/CSS.

## Structure

- `docs/` — all published pages, served as a static site
  - `index.html` — top-level nav
  - `trees.html` — overview table linking to species group pages, plus Miscellaneous Trees and Shrubs sections
  - `oaks.html`, `pines.html`, `cypress.html`, `willows.html` — species group detail pages
  - `styles.css` — shared stylesheet for all pages
- `README.md` — source links and references
- `chapter9.pdf` — USGS reference document (local copy)

## Content Conventions

Each species entry uses a consistent HTML pattern:
- `<td>` columns: Name (Scientific in `<i>`), Presence, Description, Notes, Gallery
- Description uses a `<dl>`/`<dd>` list with bold labels: Form/Size, Leaves, Flowers (if applicable), Fruit
- Images sourced from NPS (`https://www.nps.gov/pore/learn/nature/images/`) when available; empty `src=""` as placeholder when not

All pages link `styles.css` from the same directory (`href="styles.css"`).

## Viewing

Open any `docs/*.html` file directly in a browser — no server needed.
