# Consulting Services for phpMyAdmin

## Report - November 2026

## Overview

November was three things: a long security hardening pass on the error reporting
server over two weeks, a week of Debian packaging across most of our libraries,
and a phpMyAdmin 5.2.4 snapshot built for the Ubuntu PPA.

## First week (44)

I brought the Debian copyright file and the missing-sources list up to date:
openlayers from 6.9.0 to 6.15.1, jQuery Migrate from v3.4.0 to v3.6.0, and I
dropped the entries for jquery.js and jquery-ui that were no longer shipped. The
new upstream snapshot was imported as 5.2.4~dev~git20261031.6b04ffde01+dfsg, and
watch.snapshot was keyed on the snapshot version so the download name follows it.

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
report chose the address that groups it and that the developers read, so a single
reporter could speak for many. I read the request's own address instead, through
the trusted proxies the configuration names, and kept `REMOTE_ADDR` as the
fallback so the reports already stored keep their identity.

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
signature rather than on a shared secret the caller also holds, a report is
forwarded to Sentry only once it is stored and capped, and the tables of the data
pages got a bound.

## Third week (46)

I continued on the same server: refusing a big body early, escaping the issue cell
fully, surviving a payload whose values are not the shape it claims, and bounding
the line number and the version an incident stores. I also documented what a
deployment has to do now that forwarding is a command, and what a refused incident
does and what the mail prints.

The forwarding itself moved off the request: the occurrence is sent from a command
using the Sentry envelope protocol, each event of a report got its own identity,
the shared token is no longer spent on a rate-limited answer, and the tracker is
reached on one connection. The report lookups gained their indexes.

## Fourth week (47)

A week of packaging across the libraries. I sent sql-parser 5.11.3-1,
motranslator 5.4.2-1 and shapefile 3.1.2-1 to unstable, bumped the
Standards-Version to 4.7.4 on mariadb-mysql-kbs and tcpdf, required phpunit 13 and
replaced the deprecated `--do-not-cache-result` on several of them.

On the main package I enabled the piuparts job again, explained how the two watch
files are chosen, made watch.snapshot work with `--download-current-version` and
reverted the dversionmangle adjustment for `-really`. The package now purges
cleanly when no mysql client is installed, and jquery-validation is de-embedded.

## Fifth week (48)

I built a phpMyAdmin 5.2.4 snapshot for the Ubuntu PPA, one source for noble,
jammy and resolute, published from the same checkout that carries the Debian
packaging. Getting it to install was the easy part. A PPA upload is not reviewed
the way a Debian upload is, so the only way to know it works is to test it, and I
wrote the autopkgtest suite that does that.

The first failure was a symlink to nothing: on jammy the Bootstrap symlinks the
package ships pointed at files no installed package provided, so the page rendered
and nothing on it worked (upstream issue 20656). The suite walks every symlink the
package ships and fails on one whose target no installed package owns. It then
checks the pages themselves, the login page, the application page and the GIS page
reached after logging in against a geometry table, and for each of them it checks
that every script, stylesheet, image and font they reference is served as the real
file rather than a placeholder.

The Bootstrap bundle needed its own check: some releases of libjs-bootstrap5 keep
Popper external and expect a global that nothing loads, so the first dropdown click
throws `createPopper is not a function` (upstream issues 19166 and 19223). The
suite asks the served bundle to carry its own Popper and loads Popper before
Bootstrap, as the page has to.

The rest was the autopkgtest environment telling me what it assumes: lighttpd
follows symlinks unless asked not to, the tree has to be copied at the depth its
relative links expect, and debconf has no templates before the package is unpacked,
so preseeding it first fails for a reason unrelated to the package. The suite also
asks phpunit which result-cache option it takes, so it runs on trixie (11.5) as
well as on sid (13.3, which dropped `--do-not-cache-result`).

The epoch is the part I want written down. Ubuntu jammy briefly carried a `5:`
where Debian has `4:`, and the tempting fix is to raise ours to match. I tried it,
deleted the upload, and left the epoch alone, bumping the Debian revision instead.
debian/README.Debian now records where the epoch came from and quotes the
discussion that settled the matter in favour of `+really`, and a test fails on an
unnecessary epoch or on a version naming two series, so the next person does not
have to rediscover it.

The builds are on the
[PPA builds page](https://launchpad.net/~phpmyadmin/+archive/ubuntu/ppa/+builds?build_state=all).

# Commit list

## phpmyadmin/docker (GitHub)

### Week 47

- [549fbaa564 - Skip the image mirror when the Docker Hub credentials are not set](https://github.com/phpmyadmin/docker/commit/549fbaa564e6b8db45c2b6657927ead8ae6f2193)

## phpmyadmin/error-reporting-server (GitHub)

### Week 45

- [cd5dd9e985 - security: Read the access of a developer again while the session lives](https://github.com/phpmyadmin/error-reporting-server/commit/cd5dd9e98573ff2a78c000b8f5ad811ecd81196a)
- [138abb5398 - security: Read the client address instead of the forwarded header](https://github.com/phpmyadmin/error-reporting-server/commit/138abb5398d084e6b1da98d63943c7949ba67021)
- [9540c60c8a - security: Keep the values of a report inside the Markdown of the issue](https://github.com/phpmyadmin/error-reporting-server/commit/9540c60c8a10ac274b0ffcf71f30a58613c9caee)
- [d3fbfa25d5 - security: Sign the developer out on POST only](https://github.com/phpmyadmin/error-reporting-server/commit/d3fbfa25d558e2aea61ce2da7c56aed8751b7159)
- [86f8fff2c9 - security: Forward a report to Sentry only once it is stored and capped](https://github.com/phpmyadmin/error-reporting-server/commit/86f8fff2c9f73d79f206bfe66f80b4fcd1216332)
- [80bf4582f1 - security: Bound the page size of the data tables](https://github.com/phpmyadmin/error-reporting-server/commit/80bf4582f15e00197d0a121336b8793d1245c9ab)
- [5595bc3ee0 - fix: Clear the notification when a report is opened](https://github.com/phpmyadmin/error-reporting-server/commit/5595bc3ee002f035cdd0ee4c1893e49fd7cf9b22)
- [75418c13a3 - tests: Pin the timestamp of the report routing tests](https://github.com/phpmyadmin/error-reporting-server/commit/75418c13a378bda6acdc8361228f79cd4669f683)
- [a3c0304548 - security: Retry the permission with the server token](https://github.com/phpmyadmin/error-reporting-server/commit/a3c0304548a81def66533c4192f325e8a655fe60)
- [52bd08d721 - docs: Describe the access model and the limits of a report submission](https://github.com/phpmyadmin/error-reporting-server/commit/52bd08d72194f7331403469bd4a2d972f4d5b96b)
- [595f600b39 - security: Answer 403 for an unknown controller instead of signing out](https://github.com/phpmyadmin/error-reporting-server/commit/595f600b396409db1ed3ab485fc9f5721a2a2a5d)
- [3b1bf739c7 - stats: Fall back to all_time for a filter that is not a known one](https://github.com/phpmyadmin/error-reporting-server/commit/3b1bf739c7158455f0c4359b1b3bf72791a0e962)
- [1146734ba7 - security: Bound the size and the types of an ingested report](https://github.com/phpmyadmin/error-reporting-server/commit/1146734ba722ab9629ae0aea5d7a117bd092a43c)
- [7eacb2c7f9 - security: Stop storing the GitHub token in the database](https://github.com/phpmyadmin/error-reporting-server/commit/7eacb2c7f9a1738a7f56b8766a5ea120abc5bab7)
- [271b4f469a - security: Tie the OAuth callback to the session that started it](https://github.com/phpmyadmin/error-reporting-server/commit/271b4f469a1267f2f8a6c56519f2a348e35d8be6)
- [4238543095 - security: Ask for the write permission of a collaborator](https://github.com/phpmyadmin/error-reporting-server/commit/42385430950bfea58cf5d356c7ea3a9795269dfd)
- [10d1a24d4c - phpstan: Remove the baseline entry that the ping answer obsolete](https://github.com/phpmyadmin/error-reporting-server/commit/10d1a24d4cbddd00537ae4ee316e577ac5b3471f)
- [8c9972261e - stats: Escape the filter list of the statistics page](https://github.com/phpmyadmin/error-reporting-server/commit/8c9972261e8c9ae7d821ac26e160bbc67ce68eea)
- [f1131a6fe0 - config: Replace the deprecated scopes => false of the log engines](https://github.com/phpmyadmin/error-reporting-server/commit/f1131a6fe0b71ff8cae43f365953963454859fea)
- [768f2f177e - security: Only delete the notifications of the current developer](https://github.com/phpmyadmin/error-reporting-server/commit/768f2f177e1160d75d18961f82c6508bba50c0f9)
- [793d8715ab - security: Verify the webhook with the sha256 signature only](https://github.com/phpmyadmin/error-reporting-server/commit/793d8715ab48c135761752788b7c4063e664e7dd)
- [abde175d59 - security: Require a token to link or unlink a report from an issue](https://github.com/phpmyadmin/error-reporting-server/commit/abde175d59fcd7a1b2a9f6a4009021720b7afae8)
- [a0ed8a9658 - security: Escape every report field printed by the pages and the mail](https://github.com/phpmyadmin/error-reporting-server/commit/a0ed8a965839928c97674781ce12a84e873373ff)
- [114403a6c6 - Answer a missing page with a 404 instead of a 500](https://github.com/phpmyadmin/error-reporting-server/commit/114403a6c69c72c91d2f137e2795a07802b6ba58)
- [425a18d86c - Test the pages, the test transport and the rest of the incidents table](https://github.com/phpmyadmin/error-reporting-server/commit/425a18d86c0ad5a5fcb630f6ae617dfe7931d10d)
- [51bb9db1c2 - Test the statistics page and the console command](https://github.com/phpmyadmin/error-reporting-server/commit/51bb9db1c212cbfbdae4f505ba5c596ab09533af)
- [57420b8328 - Test the forwarding of the reports to Sentry](https://github.com/phpmyadmin/error-reporting-server/commit/57420b83284cf103a31a348e86cb5af19593b853)
- [3800a9dd8f - Test what the reports send to Sentry](https://github.com/phpmyadmin/error-reporting-server/commit/3800a9dd8f97d5a9f2ccc2f9ed04efa1b0de0ce5)
- [178319503a - Send the catchable fatal errors with a valid Sentry level](https://github.com/phpmyadmin/error-reporting-server/commit/178319503aaf4d250c553b85bede92e15bb1a29f)
- [e79175af09 - Assert the developer that the loop of testSaveFromGithub reads](https://github.com/phpmyadmin/error-reporting-server/commit/e79175af092228aba231838b3a9f3f083a043396)
- [795657036d - Use the namespace of the directory of ReportTest](https://github.com/phpmyadmin/error-reporting-server/commit/795657036d5beb02c8bb459d235ac0dea55ca0cf)
- [0ff8f6e73f - Remove the Scrutinizer annotation that an import does not accept](https://github.com/phpmyadmin/error-reporting-server/commit/0ff8f6e73f3f2468702a37261d38b8900bbefcb3)
- [0b00c646d4 - Drop --dev from the composer install of Scrutinizer](https://github.com/phpmyadmin/error-reporting-server/commit/0b00c646d4d9fbcfaa0965454689fa4ea1a86072)

### Week 46

- [b3e323fd57 - docs: Say what a deployment has to do now that forwarding is a command](https://github.com/phpmyadmin/error-reporting-server/commit/b3e323fd573ad44d882b46f9ccad0c7e0b25f22d)
- [c45840e0fe - security: Refuse a big body early and escape the issue cell fully](https://github.com/phpmyadmin/error-reporting-server/commit/c45840e0fefc66952511ade8ee221c2393c43e93)
- [9116ae3e6d - security: Survive a payload whose values are not the shape it claims](https://github.com/phpmyadmin/error-reporting-server/commit/9116ae3e6d4f45b4f4cf4a07b4d963366fce2c6d)
- [c3ce540cfc - security: Bound the line number and the version an incident stores](https://github.com/phpmyadmin/error-reporting-server/commit/c3ce540cfc4fd5bb919ce861b0f85d8f89570319)
- [52c34293e9 - docs: Say what a refused incident does, and what the mail prints](https://github.com/phpmyadmin/error-reporting-server/commit/52c34293e96e0bb61cfc31f48a5755720816e749)
- [debe9a7d17 - perf: Do not spend the shared token on a rate-limited answer](https://github.com/phpmyadmin/error-reporting-server/commit/debe9a7d17cee8750f2b6d784e526b87c973741d)
- [a942123c53 - perf: Reach the tracker on one connection, and give up when it is gone](https://github.com/phpmyadmin/error-reporting-server/commit/a942123c538c414f1b5cab24114a7f35dab20778)
- [cea52613fe - fix: Send the error an incident was built from, or nothing](https://github.com/phpmyadmin/error-reporting-server/commit/cea52613fe450f0c27776d61053933a544b49285)
- [5737477b5a - perf: Index the report lookups and read the developers once](https://github.com/phpmyadmin/error-reporting-server/commit/5737477b5af349a28de25be77f437123a2a7f723)
- [32e23fe6c3 - security: Keep the access current, and the identity of the client](https://github.com/phpmyadmin/error-reporting-server/commit/32e23fe6c3b4033e57b5fb044e600d029edc8cd3)
- [4f7d867b63 - security: Read the trusted proxies from the configuration](https://github.com/phpmyadmin/error-reporting-server/commit/4f7d867b63689ba2e9eb032d1c7d93329e0939a0)
- [96e8439a03 - security: Escape the report values in the issue body](https://github.com/phpmyadmin/error-reporting-server/commit/96e8439a03af364a2354bb16cf7663955d4e0478)
- [4238fc1b30 - security: Treat a refused GitHub answer as a refusal](https://github.com/phpmyadmin/error-reporting-server/commit/4238fc1b30216ca5de7c63b1a031a9e2fab9baa4)
- [ae530231da - fix: Build the forwarded report from the JSON it was stored as](https://github.com/phpmyadmin/error-reporting-server/commit/ae530231da27cd1b84e04a5946f4942b490a849f)
- [291e852482 - feat: Forward the occurrence from a command, not from the request](https://github.com/phpmyadmin/error-reporting-server/commit/291e852482d41cbe9ac195a80309966c04fab13f)
- [9bfa9c96d3 - feat: Send the reports to Sentry with the envelope protocol](https://github.com/phpmyadmin/error-reporting-server/commit/9bfa9c96d322430fa3f87ecbfaa7ade9e1b9e7dd)
- [921b41b609 - fix: Give every event of a report its own identity](https://github.com/phpmyadmin/error-reporting-server/commit/921b41b609a14e2fa5bec96c45186cc2e857010d)
- [058d146945 - docs: Read the docblocks without array shapes](https://github.com/phpmyadmin/error-reporting-server/commit/058d146945902ba17d30828ee7313fce7828e590)
- [3177efd2a8 - docs: Move the deployment procedure out of the README](https://github.com/phpmyadmin/error-reporting-server/commit/3177efd2a87065be475459966aea896500221dee)
- [e29c9868f3 - github: Share one API class between the controllers and the middleware](https://github.com/phpmyadmin/error-reporting-server/commit/e29c9868f3511de9f37e8212fc11600e173e3ca6)

## phpmyadmin-team/phpmyadmin (GitLab)

### Week 44

- [dad13a5ec2 - Update d/copyright](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/dad13a5ec234a98f7cc01c06b7cf2d44dd6412a3)
- [23a2a689fe - Update d/missing-sources openlayers from 6.9.0 to 6.15.1](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/23a2a689fe169c3b09a22047aaf61571fbeeb676)
- [27458376ba - Update d/missing-sources jQuery Migrate from v3.4.0 to v3.6.0](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/27458376ba2c77cfd1dc6000442691ca8cd53618)
- [afedf3e141 - Drop d/missing-sources jquery.js](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/afedf3e14183d4eca0b88357a6265c55f57236e2)
- [7442b908b3 - Drop old d/missing-sources for jquery-ui](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/7442b908b3f816bb6b192dfa73c41c0e207241a7)
- [2e354b9bb9 - Update upstream source from tag 'upstream/5.2.4_dev_git20261031.6b04ffde01+dfsg'](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/2e354b9bb98f2ef5c21345927d2e02b0a8b46788)
- [5bdf3f593b - New upstream version 5.2.4~dev~git20261031.6b04ffde01+dfsg](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/5bdf3f593b2a1b71026787dfba3f2827ac50a977)
- [0c53f08cd4 - watch.snapshot: key the download name on the snapshot version](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/0c53f08cd4bcdf4056e6b03af2271ef7cd2b5f65)

### Week 47

- [5ee2977b2f - Revert "Adjust dversionmangle for -really"](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/5ee2977b2f61421309fa0012a400ef4db401b3c6)
- [8e40600bbd - d/ch: entry for the watch, README and CI changes](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/8e40600bbd362f1d82d5dad8ecb806b130c12e88)
- [5956da3f2d - Enable the piuparts job again](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/5956da3f2da606b8e8c0a42a866c09e84f447af3)
- [918a2268a2 - Explain how the two watch files are chosen](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/918a2268a2cba3ac8d9b1308d9123b5e15eed07e)
- [cf57308e44 - Make watch.snapshot work with --download-current-version](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/cf57308e447be7e55a3595d7b045c4f705287c81)
- [373ecc7b79 - d/ch: new entry for the purge fix](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/373ecc7b79dc363f15c3a3644ef2b8aca1c02d09)
- [8eab04262e - Purge cleanly when no mysql client is installed](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/8eab04262e47bebe0a4f2aac7dcda7b2a9af9346)
- [d78080d13a - Finish de-embedding jquery-validation](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/d78080d13a50df24efb83ef838b1ef3423afecde)
- [f2f8e3522d - Send 4:5.2.4~dev~git20261119.f3f112049a+dfsg-1 to unstable](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/f2f8e3522d155ba015f4addfe01bbfbfd75efd39)
- [437b310967 - Refresh patches](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/437b310967929ccfd0127613fc2209cb927ff770)
- [2f27382a59 - d/ch](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/2f27382a5989cf7a9f18a1dede9035b702654fc2)
- [aec8572729 - Update upstream source from tag 'upstream/5.2.4_dev_git20261119.f3f112049a+dfsg'](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/aec85727291c26608c518bb9cabef3a292835ab4)
- [2e5f0869b6 - New upstream version 5.2.4~dev~git20261119.f3f112049a+dfsg](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/2e5f0869b621d5d869ff2b360231195ec405b846)
- [153b96c7cd - d/ch: group the entries by topic](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/153b96c7cdcf7ffba63b12b1dff1cd58e803b5f3)
- [c0ac3085fc - Say what the tmp pruning actually does](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/c0ac3085fcef263973c5864018978fdc17138da6)
- [43e0ba0756 - d/ch: update for the autopkgtest and dependency work](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/43e0ba0756dfe900a3cccbb603262292b4c56326)
- [80a57a83f7 - Resolve required binaries through one helper](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/80a57a83f7be271985b56b77420a2aa30bdf06c4)
- [5848c8ed67 - Document why version floors are relaxed](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/5848c8ed679d01264f8771956a84d5c65985ab1f)
- [812b76b8e2 - Keep default-mysql-server as a later alternative](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/812b76b8e2a1b9f7f542aef0650f4b7be5bdabbd)
- [a61707b58a - Make the web interface test pass](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/a61707b58a5cfca832d633bee1d96c840267b847)
- [5f62f0cb1c - Look for required commands in sbin as well](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/5f62f0cb1c9470e9cf2542738734c36099b885ee)
- [a94256345d - Drop the default-mysql-server fallback](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/a94256345d16d5dd2221072677a5b9f1175177f6)
- [78e5400cb7 - Run the private MariaDB unprivileged](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/78e5400cb7f8ee21edbf8654e525fd86003973ec)
- [033674f0f0 - Run the phpunit test from a directory holding examples/](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/033674f0f098685f2d7430eeb5203cb6a86c1016)
- [4bc9533f7d - Disable the uscan CI job](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/4bc9533f7d3a78ccfdb15747a9cb50c8279d5f37)
- [d1ba4bc8d3 - d/ch: update for phpunit 13](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/d1ba4bc8d395fe2d403c51fd0dae26722db2e347)
- [f86dd07d2c - Add a web interface test](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/f86dd07d2cf676d0d5a501f08fbf1581c3dc7083)
- [7e7faab9bd - Use the shared helpers in the existing tests](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/7e7faab9bd3f09e327c564749f6023515092496d)
- [5e5e705e77 - Add shared helpers for the autopkgtests](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/5e5e705e774ad18f51f42b327c7727c24f14c023)
- [6d5fb82f78 - Require phpunit 13](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/6d5fb82f78a07c19b421847653ea31bf6d79d6bf)
- [1225bfa052 - Fix scenario 2 of the dbconfig DEP-8 test](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/1225bfa0528fd57bba6c8fa4bc37d83ce56a861d)
- [3b4df0d082 - Replace deprecated phpunit --do-not-cache-result](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/3b4df0d082f881963a27f1c6f8a5a0f05ecb9551)
- [7979b16adf - d/ch: mention google/recaptcha 2](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/7979b16adff6e1a018cb465c96fef8be690483fa)
- [1e7b3a68d5 - Allow google/recaptcha 2](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/1e7b3a68d5e21a723503f0ab7557eb44a8547280)
- [05da543ac5 - d/ch: mention the purge fix](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/05da543ac5320af25da5351985d90c63688a841d)
- [da4483c86a - Generate the autoload files before the tests run](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/da4483c86a174c4d0d1cab7964a8b829c04970f8)
- [8ef3325240 - Purge /var/backups/phpmyadmin](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/8ef3325240f77db9047b9e162d25ad63b25a844b)
- [72b6962f9f - Fix the tmp-cleanup test](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/72b6962f9f255af0a29c9eba679546d1eda28948)
- [05afa3e3ec - Keep the package installed when dbconfig-common fails](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/05afa3e3ec53a9982b89d2cfa57a4dc1eefa79bd)
- [762341ec89 - Refuse to compile the themes from Bootstrap 4 sources](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/762341ec891ae699236063c198c2265adee059bd)
- [56d44c4f17 - Accept webmozart/assert 1 and 2 again](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/56d44c4f17d88c696c2bdb141ec8c58e3ef38a3d)
- [7a15a80669 - Prune stale files from /var/lib/phpmyadmin/tmp on configure](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/7a15a80669e4e48d40af7cb0d75026b5a0f4f7d1)
- [c9377446d6 - Run wrap-and-sort on d/t/control](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/c9377446d6699d681dcc4de444aa083d1b05ef78)
- [d74e580a32 - d/ch](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/d74e580a32c1d135a86f0c0a046b4fa53f0bd127)
- [2e68770bca - Refresh patches](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/2e68770bcab5dae0b0eeb99e57d10addee6f481f)
- [0d3995f97c - Use node-quickselect instead of a vendored copy](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/0d3995f97cf3cad8fd388def6301bd41ffa43dc6)
- [37b2cb9618 - Compile the themes against node-bootstrap instead of a vendored copy](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/37b2cb961858e3f4e2eb808065f3c7d61521d8b8)
- [4b18ee6f90 - Update Bootstrap copyright year to 2026](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/4b18ee6f908270d58ade7d4576fb34f564e902ab)
- [3352ab0126 - New upstream snapshot 5.2.4~dev~git20261117.cea88b0501+dfsg](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/3352ab0126a4459b686a49d0e3e26ee1c136f7fd)
- [c8763a9824 - Update upstream source from tag 'upstream/5.2.4_dev_git20261117.cea88b0501+dfsg'](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/c8763a9824652af313811a7aebb0bf40611ab35e)
- [ac75274d79 - New upstream version 5.2.4~dev~git20261117.cea88b0501+dfsg](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/ac75274d798d65358ea6084a89c37114d1f16456)
- [ca9d057a3a - Patch for support of php-webmozart-assert v2](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/ca9d057a3a7019d4f65bf48d3cc093cad624c278)
- [ad4b5ee6f3 - Refresh patches](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/ad4b5ee6f3040327b71bea691c76b7dd9f7f10c5)
- [6aa7dcbd17 - Build the generated files in debian/tmp](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/6aa7dcbd17ab3dd9a0f940e0bbef7993d3e4a335)
- [4e6903de68 - Check d/missing-sources versions at build time](https://salsa.debian.org/phpmyadmin-team/phpmyadmin/-/commit/4e6903de685dfb61a11680a769e6ca4a362705ce)

## phpmyadmin-team/twig-i18n-extension (GitLab)

### Week 47

- [8d5ecef831 - Require phpunit 13](https://salsa.debian.org/phpmyadmin-team/twig-i18n-extension/-/commit/8d5ecef8313c38a2308e69fe8c0f10de04ab8bd2)
- [cd9cdefdd1 - Replace deprecated phpunit --do-not-cache-result](https://salsa.debian.org/phpmyadmin-team/twig-i18n-extension/-/commit/cd9cdefdd166413a890cd7900615c66c8a67f800)

## phpmyadmin-team/mariadb-mysql-kbs (GitLab)

### Week 47

- [21d05c106a - Bump Standards-Version to 4.7.4](https://salsa.debian.org/phpmyadmin-team/mariadb-mysql-kbs/-/commit/21d05c106a9ac979384e5564d17d82b4cd498925)
- [264579b8f4 - Require phpunit 13](https://salsa.debian.org/phpmyadmin-team/mariadb-mysql-kbs/-/commit/264579b8f4e9e371b503d45dc6691eec08898612)
- [803f1f9d7e - Replace deprecated phpunit --do-not-cache-result](https://salsa.debian.org/phpmyadmin-team/mariadb-mysql-kbs/-/commit/803f1f9d7e931845b6ecec11e34cbabc0ae32a3b)

## phpmyadmin-team/motranslator (GitLab)

### Week 47

- [ee990617b9 - Send 5.4.2-1 to unstable](https://salsa.debian.org/phpmyadmin-team/motranslator/-/commit/ee990617b9fa121b9ce16dcb2458d0cc68c38584)
- [189c302115 - d/ch](https://salsa.debian.org/phpmyadmin-team/motranslator/-/commit/189c302115f77fc8ce8699af677868fafd6cf560)
- [0f3e717544 - d/ch](https://salsa.debian.org/phpmyadmin-team/motranslator/-/commit/0f3e717544cce2f5db4a75556e1982e6a0d8bc4c)
- [e464f76a49 - Refresh patches](https://salsa.debian.org/phpmyadmin-team/motranslator/-/commit/e464f76a4934e0ede2eb8aa7d0b40f54ec591a92)
- [101f90287c - Update upstream source from tag 'upstream/5.4.2'](https://salsa.debian.org/phpmyadmin-team/motranslator/-/commit/101f90287c2824675faed63d6cb10fc789f4b0d2)
- [949d802daf - New upstream version 5.4.2](https://salsa.debian.org/phpmyadmin-team/motranslator/-/commit/949d802dafc6f93ee0f3d4090780b179cd37398d)
- [7dfed9063c - Bump d/copyright](https://salsa.debian.org/phpmyadmin-team/motranslator/-/commit/7dfed9063c1d2dc8735c07026771e074084ee4bf)

## phpmyadmin-team/sql-parser (GitLab)

### Week 47

- [7fdbc9fb24 - d/ch](https://salsa.debian.org/phpmyadmin-team/sql-parser/-/commit/7fdbc9fb24bc47d79496a930999c5a79aa8953d1)
- [aa99335ec1 - Depend on dh-sequence-phpcomposer](https://salsa.debian.org/phpmyadmin-team/sql-parser/-/commit/aa99335ec1643294539df6a3927d789120f8b133)
- [9496455705 - Send 5.11.3-1 to unstable](https://salsa.debian.org/phpmyadmin-team/sql-parser/-/commit/9496455705c737321139202ca628e8d89fad8f08)
- [81327b81c8 - d/ch](https://salsa.debian.org/phpmyadmin-team/sql-parser/-/commit/81327b81c8a0533def8888d725a8af638a178578)
- [5924c58616 - Remove debian/gitlab-ci.yml replaced by SalsaCI pipeline config](https://salsa.debian.org/phpmyadmin-team/sql-parser/-/commit/5924c586167f81faa2fe3dcf9ce6045d339ff9d4)
- [55afe1bb7c - Update d/copyright](https://salsa.debian.org/phpmyadmin-team/sql-parser/-/commit/55afe1bb7c45c99da3980c7bb85f47c1fcaa21c5)
- [0f1618563c - Drop patches](https://salsa.debian.org/phpmyadmin-team/sql-parser/-/commit/0f1618563c52ddf7448dc82cca584594b4f6f1f0)
- [5c7f866121 - d/ch](https://salsa.debian.org/phpmyadmin-team/sql-parser/-/commit/5c7f866121203ed9475417cfe8320a38dfad429b)
- [f624764e8e - Update upstream source from tag 'upstream/5.11.3'](https://salsa.debian.org/phpmyadmin-team/sql-parser/-/commit/f624764e8eb9adadac960d29380dcce6a3e761ba)
- [e415c47202 - New upstream version 5.11.3](https://salsa.debian.org/phpmyadmin-team/sql-parser/-/commit/e415c4720291f1fa48a2371d5e118e119fcb01e6)

## phpmyadmin-team/shapefile (GitLab)

### Week 47

- [766acb985f - Send 3.1.2-1 to unstable](https://salsa.debian.org/phpmyadmin-team/shapefile/-/commit/766acb985fb135aeb87d02c2bbc04df9145c662c)
- [5b10ab23ee - d/ch](https://salsa.debian.org/phpmyadmin-team/shapefile/-/commit/5b10ab23ee61b2a136ca83fdb02fda136d695cea)
- [b45c374038 - Remove debian/gitlab-ci.yml replaced by SalsaCI pipeline config](https://salsa.debian.org/phpmyadmin-team/shapefile/-/commit/b45c3740389be8f7bee16e40e4391b5ae525ecc6)
- [07ee75ba26 - Bump d/copyright years](https://salsa.debian.org/phpmyadmin-team/shapefile/-/commit/07ee75ba267f4432de4aefdd8f799d99998d2f34)
- [1b65ce51b9 - d/ch](https://salsa.debian.org/phpmyadmin-team/shapefile/-/commit/1b65ce51b9e091a0d7d7076596b211e56469a784)
- [484f6b5d11 - Drop PHPUnit patch](https://salsa.debian.org/phpmyadmin-team/shapefile/-/commit/484f6b5d119430c1a48014b443231b93e720ae53)
- [bd3c8cde91 - Update upstream source from tag 'upstream/3.1.2'](https://salsa.debian.org/phpmyadmin-team/shapefile/-/commit/bd3c8cde915957b881742904ac78ec48967510ed)
- [9e7af1b374 - New upstream version 3.1.2](https://salsa.debian.org/phpmyadmin-team/shapefile/-/commit/9e7af1b374d294ee3cd4c7169f4bf4a082750898)
- [76a99896b9 - Fixup Standards-Version](https://salsa.debian.org/phpmyadmin-team/shapefile/-/commit/76a99896b95351aca00cf598393c0a77bafd70bd)
- [a2f853fcc3 - d/ch](https://salsa.debian.org/phpmyadmin-team/shapefile/-/commit/a2f853fcc3053c71f568050285bec034099d6e73)
- [614c310b51 - Bump Standards-Version to 4.6.4](https://salsa.debian.org/phpmyadmin-team/shapefile/-/commit/614c310b517f7a946f622c929d5c1a9009acbf17)

## phpmyadmin-team/tcpdf (GitLab)

### Week 47

- [2cc71df8fc - Bump Standards-Version to 4.7.4](https://salsa.debian.org/phpmyadmin-team/tcpdf/-/commit/2cc71df8fc492a45c50d453978cad3f0cba6885d)

# Handled issues

## phpmyadmin/phpmyadmin (GitHub)

### Week 45

- [20591 - Bump bundled twig/twig (v3.11.3) to 3.27.0](https://github.com/phpmyadmin/phpmyadmin/issues/20591)

### Week 48

- [20605 - Add support for Ubuntu 26.04 Resolute](https://github.com/phpmyadmin/phpmyadmin/issues/20605)
- [20656 - [Bug]: PMA 5.2.4 for jammy does not work with libjs-bootstrap4](https://github.com/phpmyadmin/phpmyadmin/issues/20656)
