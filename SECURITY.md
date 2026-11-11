# Security Policy

## Reporting a vulnerability

Please report suspected vulnerabilities privately, using the **Report a vulnerability** button on the Security tab of this repository. If that button is not there, or you would rather not go through GitHub, email david.anderson@excelano.com instead. I aim to respond within seven days.

Please do not open public issues for security problems.

## Supported versions

This repository has no releases; it is supported at its default branch.

## What bogenzeit-js can access

bogenzeit-js is a library, not a service, and has no dependencies. `at`, `events`, `format`, and `glyphSvg` are pure computation over the latitude, longitude, and date you pass them; they touch no network, no storage, and no filesystem, and run no subprocesses. `mount` additionally writes the formatted reading into the one DOM element you give it and sets a timer to refresh it; it reads nothing else from the page.

The library never requests the visitor's location and never opens a network connection. If a page wants the viewer's own coordinates it calls the Geolocation API itself and passes the result in — that prompt and that permission belong to the page, not to this library.

## What bogenzeit-js stores

Nothing. No cookies, no local storage, no telemetry, no analytics, no remote logging. Its only output is the value returned from `at`, `events`, or `format`, and, for `mount`, the text written into the element you supply.
