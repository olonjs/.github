<p align="center">
  <a href="https://olon.js.org">
    <img src="https://github.com/olonjs/npm-jpcore/blob/main/brand/mark/olon-mark-dark-256.png"
         width="96" height="96" alt="OlonJS">
  </a>
</p>

<h2 align="center">OlonJS</h2>

<p align="center">
  <strong>AI-native web infrastructure.</strong><br>
  Every page is a typed JSON endpoint. Every site is an MCP server.
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@olonjs/core">
    <img src="https://img.shields.io/npm/v/@olonjs/core?color=0070f3&style=flat-square&label=%40olonjs%2Fcore" alt="npm">
  </a>
  <a href="https://www.npmjs.com/package/@olonjs/cli">
    <img src="https://img.shields.io/npm/v/@olonjs/cli?color=0070f3&style=flat-square&label=%40olonjs%2Fcli" alt="npm cli">
  </a>
  <img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="MIT">
  <img src="https://img.shields.io/badge/React-19-blue?style=flat-square" alt="React 19">
  <img src="https://img.shields.io/badge/TypeScript-5-blue?style=flat-square" alt="TypeScript 5">
</p>

---

## What is OlonJS?

OlonJS is an open-source JavaScript framework that introduces a **deterministic machine contract** between websites and AI agents.

The guiding principle is simple: **the JSON data structure is the contract.**  
From a single Zod-typed source, OlonJS derives rendering, validation, machine access, and SEO — simultaneously.

Every OlonJS site natively exposes:
- **`/{slug}.json`** — a typed JSON sidecar for every page route
- **`window.navigator.modelContextProtocol`** — a live MCP server inside the browser tab
- **`data-jp-*` DOM attributes** — semantic anchors readable by agents and dev tools

No scraping. No fragile selectors. Just pure, validated data.

---

## Core Packages

| Package | Description |
|---|---|
| [`@olonjs/core`](https://www.npmjs.com/package/@olonjs/core) | The sovereign runtime engine — routing, state, deterministic rendering, and the ICE visual studio |
| [`@olonjs/cli`](https://www.npmjs.com/package/@olonjs/cli) | Scaffolds new tenants from typed DNA templates |
| [`@olonjs/stack`](https://www.npmjs.com/package/@olonjs/stack) | Enterprise dependen
