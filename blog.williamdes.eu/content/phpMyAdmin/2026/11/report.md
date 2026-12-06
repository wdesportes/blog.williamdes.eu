+++
title = "Report for November 2026"
date = 2026-11-01T12:00:00Z
updated = 2026-12-07T12:00:00Z
category = "phpMyAdmin - reports"

[extra]
author = "William Desportes"
author_url = "https://williamdes.eu"
co_authors = ["DeepSeek"]

[taxonomies]
tags = ["phpMyAdmin", "OSS-report"]
+++

Here is my phpMyAdmin report for November 2026.

<!-- more -->

November was three things: a long security hardening pass on the error reporting
server over two weeks, a week of Debian packaging across most of our libraries,
and a phpMyAdmin 5.2.4 snapshot built for the Ubuntu PPA.

## First week (44)

I brought the Debian copyright file and the missing-sources list up to date:
openlayers from 6.9.0 to 6.15.1, jQuery Migrate from v3.4.0 to v3.6.0, and I
dropped the entries for jquery.js and jquery-ui that were no longer shipped.

## Second week (45)

My focus of the week was the security of the error reporting server. Several of
its defences had been written once and never asked to hold.

A developer's permission was decided at sign-in and never asked again: the answer
GitHub gave that day stayed in the session until the cookie died. A developer who
lost write access to the repository kept it here for as long as their cookie
lived. The session kept a boolean derived from the answer instead of the answer
itself, so there was nothing left to re-check. The permission is asked again once
the last answer is older than fifteen minutes, at most once per request, and the
session's answer is kept for when GitHub cannot be reached.

A report's identity was salted with the address the caller claims: `HTTP_CLIENT_IP`
first, then the forwarded header, both written by whoever sends the report. A
report chose the address that groups it and that the developers read. I read the
request's own address instead, through the trusted proxies the configuration
names, and kept `REMOTE_ADDR` as the fallback so the reports already stored keep
their identity.

The issue opened for a report is assembled from values a client writes without an
account: a pipe added a column to the table, a line break ended the row or started
a list, a fence closed the block, a tag was rendered by GitHub, and an `@`
notified whoever the value named. I escaped each of them, and the description is
written in a block it cannot close.

Signing out destroyed the session on any method, and the layout reached it with a
plain link, so a page on another site could sign the developer out. It answers
POST only now, carrying the CSRF token.

The rest of the week: the GitHub token left the database, the OAuth callback is
tied to the session that started it, the webhook is verified on its sha256
signature rather than on a shared secret the caller also holds, and a report is
forwarded to Sentry only once it is stored and capped.

## Third week (46)

I continued on the same server: refusing a big body early, escaping the issue cell
fully, surviving a payload whose values are not the shape it claims, and bounding
the line number and the version an incident stores. I also documented what a
deployment has to do now that forwarding is a command, and what a refused incident
does and what the mail prints.

## Fourth week (47)

A week of packaging across the libraries. I sent sql-parser 5.11.3-1,
motranslator 5.4.2-1 and shapefile 3.1.2-1 to unstable, bumped the
Standards-Version to 4.7.4 on mariadb-mysql-kbs and tcpdf, required phpunit 13 and
replaced the deprecated `--do-not-cache-result` on several of them.

On the main package I enabled the piuparts job again, explained how the two watch
files are chosen, made watch.snapshot work with `--download-current-version` and
reverted the dversionmangle adjustment for `-really`.

## Fifth week (48)

I built a phpMyAdmin 5.2.4 snapshot for the Ubuntu PPA, one source for noble,
jammy and resolute. Getting it to install was the easy part. A PPA upload is not
reviewed the way a Debian upload is, so the only way to know it works is to test
it, and I wrote the autopkgtest suite that does that.

The first failure was a symlink to nothing. The package ships symlinks into the
libraries it depends on, and on jammy the Bootstrap ones pointed at files no
installed package provided: the page rendered and nothing on it worked. The test
walks every symlink the package ships and fails on one whose target no package on
the system owns. It then began checking the pages themselves: the login page, the
application page, and the GIS page you only reach after logging in against a
geometry table. For each of them, every script, stylesheet, image and font they
reference has to be served as the real file.

Bootstrap cost me the most time. Some releases of libjs-bootstrap5 keep Popper
external and expect a global that nothing loads, so the first dropdown click
throws `createPopper is not a function`. The test asks the served bundle to bring
its own Popper, and loads Popper before Bootstrap the way the page has to.

The rest of the week was the autopkgtest machinery telling me what it assumes:
lighttpd follows symlinks unless asked not to, the tree has to be copied at the
depth its relative links expect, and debconf has no templates before the package
is unpacked, so preseeding it first fails for a reason that has nothing to do with
the package.

The epoch is the part I want written down. Ubuntu jammy briefly carried a `5:`
where Debian has `4:`, and the tempting fix is to raise ours to match. I tried it,
deleted the upload, and left the epoch alone, bumping the Debian revision instead.
debian/README.Debian now quotes the discussion that settled this in favour of
`+really`, and a test fails on an unnecessary epoch or on a version naming two
series, so the next person does not have to rediscover it.

You can see the result on the [PPA builds page](https://launchpad.net/~phpmyadmin/+archive/ubuntu/ppa/+builds?build_state=all).
