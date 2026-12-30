# Security

moon-webkit is a Go package and the CSS and JavaScript it embeds. Its code runs
in two places: inside the consumer's binary, and in the browser on the
consumer's pages. These count as security issues: a helper or element that lets
page data run as script (`Webkit.el`, `Webkit.escapeHtml`, `.wk-prose`, the site
picker), a request that sends page content or settings somewhere the docs don't
name, the handler serving anything outside `dist/`, and a committed `dist/` that
holds code its sources don't.

## Reporting a vulnerability

Use GitHub's private vulnerability reporting: open the Security tab of this
repository and choose "Report a vulnerability". That keeps the details out of
the public issue list until a fix has shipped.

Include the module version from the consumer's `go.mod`, the browser, and steps
to reproduce.

## What to expect

This is a one-person project. Reports get an acknowledgement within a week.
Fixes ship as a normal release, with a line in the release notes.

A fix reaches a tool when that tool upgrades the module and is rebuilt.

## Supported versions

Only the latest release gets fixes. Releases are tagged `vX.Y.Z`.
