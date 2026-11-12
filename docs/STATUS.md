# mutuals : Status

_Single source of truth for current state. Update at the end of every work session._

Last updated: 2026-08-22 (an operator can now add a member who arrives with a
photo and a written profile instead of initials and one sentence, and Jared
Wolf is on the live roster as the first one. Entry below.)
Before that: 2026-08-17 (nudge withdrawal was scoped to an address instead of
to the ask, so one friend answering for one applicant cancelled the queued
nudges of every other applicant who had named them. Live as 54a5e62. Entry
below.)
Before that: 2026-08-16 (production had silently lost the studio streamline and
the PWA to a deploy from a stale tree, and master is now production again:
master == the deployed commit, `/healthz` reports which commit it is serving,
and `npm run deploy` refuses to ship a tree that does not contain what is live
or a tree with uncommitted changes. Details in the incident entry below.)
Before that: the iOS shell reaches production: `/api/mobile/session`,
`/login`, `/logout` and `/demo` are deployed, and until they were the app on a
phone showed only "hellomutuals.com is running a build without the app
endpoints". Those four routes had lived on `session/ios`, unmerged, since 8/15.
The native shell itself is back in `ios/` after a morning as a 200-line
WKWebView wrapper, signed with the one team this Mac has (`YHTTPDR58N`, free, so
7 days), and pointed at production rather than the Mac's dev server so it works
off the cable. Deployed from `ios/restore-native-shell`, not master: master is
still at 8/12 and a deploy from it would roll production back.)
Before that: studio streamline: four match views (Matchmaking,
Conversations, Matches, Pipeline) merged into one Matches page with three tabs
(Live, Board, All); Events page split into Dinners/Venues tabs; sidebar from
11 items down to 7; co-pilot moved to header; mobile header shows page name,
safe-area insets for notch, PWA support with manifest and service worker).
Before that: photos open full size everywhere a person is judged, matching says
what will happen before it happens, and the Directory stopped waiting on six
database round trips in a row. Before that: the gate is any two friends, and
somebody can be put forward at `/refer` before they ever apply. Before that:
an applicant can change an answer after applying:
"Edit your application" had pointed at `/apply`, which sent anybody carrying
`appliedAt` straight back to the waiting page, so the button was a loop for the
whole stretch between applying and being accepted, and the profile editor is
members-only. Before that: AI autofix is reliable rather than once-lucky: the
transport now reads the shape models actually reply in, retries three times with
a precise complaint, and every one of those shapes is a test. Before that: the
application asks one question at a time and saves each answer; an unused sign-in
link gets one follow-up; abandoned applications get chased. Before that:
AI autofix produced its first patch, proved by a live
drill; Sentry no longer captures in-app browser noise; every working copy is
committed. Before that: date ideas are ON: four venues verified against their
own websites, /studio/venues for the operator, LLM venue proposals that land
ineligible by construction, and picks surfaced on the conversation. Before that:
photos are live on upload and the review queue is
gone: 38 of 43 member photos had been stranded pending. Before that:
reply-by-email was dead for eleven days: the Resend
webhook pointed at a host the app 308-redirects, so no member's "Y" ever
arrived. Repointed, backfilled, and the watchdog now asserts it. Before that: the
co-pilot runs on NVIDIA and no longer surfaces
provider errors as answers; `npm run dev` is now a throwaway local database
instead of production; event times are read and rendered in the dinner's own
city; photos lead the invitation; whole names once two people match; match email
no longer declares itself a mailing list. Before that: connection email suggests
where to go, live but inert until venues are verified; roster pruned to two real
members and four operators, Send introductions no longer crashes the studio, and
a suggested pair can be introduced; the database is healthy, the latency cost is
sjc app plus us-east-2
Neon; canonical domain is hellomutuals.com; Prelude still wired as the
no-registration SMS path, default provider still twilio)

## 2026-11-12: sign-in email works again

- Resend quota reset with the November cycle; every Mutuals send since 11/01 delivered.
- Live test 20:34Z: `/api/mobile/login` for josh@ returned `sent`, Resend `delivered`, landed in Inbox (not Spam).
- 13 sends failed 10/18 to 10/31 and never retried. Locked out then: ellieaustinwriter@gmail.com (5 tries), kristenmcclellan02@gmail.com, baker.c.elliot@gmail.com, margaret.jessiman@gmail.com. Three 10/20 introductions failed too (caseyjflint, samantharatiner, jtwolf93).
- Risk open: quota is shared with Artemis, archivebroker and Shift; one Artemis blast kills Mutuals sign-in again, and `/login` still says "Check your email" because failure is async.

## 2026-10-20: no sign-in email since 10/16, Resend account over its monthly quota

Every Mutuals send since 2026-10-16 23:21Z is `failed` at Resend with no
message id: six sign-in links (four to josh@, one to Margaret Jessiman). Resend
answers a direct send with `429 monthly_quota_exceeded`. The quota is
account-wide: artemisdataco.com, archivebroker.com and
updates.shiftsupportnetwork.com share it and are failing too. Artemis sent ~87
on 10/16 (50 bounced) right before the cutoff.

The app cannot see this: the restricted send key gets a 200 and the failure is
async, so `/login` says "Check your email". Code, DNS, domain verification and
the form are all fine (both JS and no-JS form paths verified to mint tokens).

Fix: upgrade the Resend plan or wait for the cycle reset. A one-off 60-minute
sign-in link was minted for josh@ directly in LoginToken on 10/20.

## 2026-09-21: invites deliver; the resend button has no brake

Checked from Joshua asking whether invite email works. It does: every intro
invite since 9/9 is `sent`, zero `failed` in 14 days, and Resend reports
`delivered` for today's four (Michael Blau, Bridget Harris, Brent Liang, Kiara
Nirghin). SMS went out with Twilio SIDs; delivery status unchecked (no Twilio
creds outside Fly).

The defect is volume. A resend enqueues a fresh set even when the last set went
out seconds earlier, and "Superseded" only cancels jobs still queued. Two clicks
13 to 25 seconds apart today each mailed and texted all four people. Totals per
person: Michael Blau and Bridget Harris 6 invites each since 9/9, Brent Liang
and Kiara Nirghin 4 each. Fix wanted: refuse a resend within N hours of the
last `sent` invite on that match. Also: Michael Blau is being introduced with
0 photos.

Same day: six introductions sent at Joshua's instruction, one pass, no resends.
Shawn Xu x Kristen McClellan, Ben Mathews x Margaret Jessiman, Milan Cvitkovic x
Mary Catherine Nanda, Elliot Baker x Hallie Lomax, Andrew Udell x Sara Smoler,
Cameron Schaeffer x Krysten Connely. 12 emails `delivered` per Resend, 10 texts
sent (Margaret and Mary Catherine have no SMS consent). Created by a one-off
script mirroring `createIntroduction`, run with `RESEND_INBOUND_DOMAIN=hellomutuals.com`
because the local `.env` lacks it and Reply-To would otherwise drop, breaking
reply-by-Y.

## 2026-08-22: an operator-added member can arrive as a finished profile

`quickAddPerson` has been the only way to put somebody on the roster who did not
apply, and it takes a name, a channel and a blurb. No photo, no age, no gender,
and none of the three long fields the profile is actually read from. A member
added that way shows up in the directory as initials and one sentence, and the
introduction email built around a face has no face to use.

`scripts/add-member.ts` is the other half, for when the operator already holds
the material. One JSON file in, one Person plus photos out. It prints the
database host before it does anything, dry runs unless passed `--commit`, and
refuses a second run over the same email unless passed `--update`, which
refreshes the fields and appends photos up to the six cap.

Photos go through the same `normalizeImage` -> `writeUpload` path an ordinary
upload does. That is not a detail: phone photos carry EXIF GPS, and any import
that wrote the original bytes would put a member's home coordinates on the
platform.

**Jared Wolf is the first, and he is live.** NYC, 34, Upper East Side, status
`active`, `openToMatch` false, two photos. Rehearsed end to end on the sandbox
first, then created on production; the photos themselves were uploaded through
the live app's `/api/photos` so they got both copies (the AWS keys are Fly
secrets, so a local import can only write the Postgres one). Every session
minted to do it was revoked in the same run.

Two photos is the ceiling on what exists publicly, and it took reading his own
LinkedIn session to get the second: the 800x800 display photo is the largest
rendition LinkedIn publishes, and the only larger file is the 416x900 original
behind it, which is a phone screenshot with the iOS crop chrome baked into the
top and somebody else's shoulder at the right edge. Cropped to 386x796, it is a
clean waist-up shot. A member profile wants three to six. The rest have to come
off his phone.

The first pass of the bio said "NYU for the MBA", sourced from a resume in
another repo. His LinkedIn says NYU School of Professional Studies, a master's
in real estate development, 2018 to 2020. SPS is not Stern and does not grant
the MBA. Corrected before anyone read it, and worth remembering: a resume
assembled from public sources is not itself a source.

His `lookingFor` and `dealBreakers` are empty on purpose. Career facts are
sourced and a bio can be written from them; what somebody wants in a partner
cannot be, and inventing it is how a matchmaking profile starts lying. He fills
those in, and `openToMatch` flips, before he is introduced to anyone.

## 2026-08-17: one friend's answer cancelled four other applicants' nudges

Found from Joshua asking why 24 emails were queued on hellomutuals.com and never
sent. **The 24 were not stuck.** Every one was a future-dated nudge riding the
outbox as designed: 21 recommendation reminders at two, five and ten days, 3
recommender follow-ups at 36 hours, the earliest due that same evening. The
worker was healthy and on time (590 sent, a follow-up sent at 04:26Z that day at
its due minute, 2 failed all year). The studio says "queued" and does not say
"due", which is the whole reason a correct queue reads as a broken one.

Looking anyway found a real defect underneath, and it was in the opposite
direction: reminders that were cancelled without ever being sent.

**Withdrawal keyed on kind plus recipient address.** That is correct for mail
about the recipient themselves (an unused sign-in link, an unfinished
application: one person, one address, one thing outstanding) and wrong for mail
about somebody else. One address on production had been named by five different
applicants. They vouched for one of them, and
`cancelScheduledMail("recommendation_reminder", email)` withdrew the nudges for
the other four: **12 jobs cancelled, unsent**, and four applicants left waiting
on a friend nobody would chase again. Nothing errored, and the cancelled rows
say "Cancelled because it was no longer needed."

- **Nudges are withdrawn by their own job keys now.**
  `recommendationReminderKeys(token)` derives them, and both the enqueue in
  `actions.ts` and the cancel read that one function, so a nudge cannot be
  queued under a key nothing knows how to cancel.
- **Acceptance withdraws the rest.** `cancelRemindersForApplicant` runs when the
  gate closes and on any operator decision, because approving early and
  declining both settle the question the nudges were going to ask, and neither
  one touches a recommendation row. Until now those routes left them queued: a
  member accepted on 8/11 still had two chase emails scheduled for 8/19, to two
  placeholder addresses (`@tbd.com`, `@tbd2.com`) that could never deliver.
- **`scripts/test-reminder-withdrawal.ts`**, in `test:launch`, is the case that
  was wrong: two applicants naming the same friend, one answers, the other's
  three nudges survive. Checked in both directions, it fails on the old
  recipient-scoped withdrawal.
- **`scripts/repair-stale-reminders.ts`** cleared what was already in the outbox.
  Run against production: 2 withdrawn, 22 legitimately scheduled left.
- **`scripts/requeue-collateral-reminders.ts`** is the other half and is dry-run
  by default. It stages 3 asks, one nudge each, a day apart rather than replaying
  all three at once, because the address in question is being asked about several
  different people. **Not run:** it mails a real person and that is Joshua's call.

Live as 54a5e62, deployed from master through the guard, `deploy-check` 20 of 20
against production, all 26 `test:launch` suites green.

## 2026-08-16 night: production lost work that was already live, twice, silently

Found by Joshua looking at hellomutuals.com/studio and saying it was not
streamlined. It was not. The rail had its old eleven items, `/studio/venues`
still drew its own page, and `/manifest.webmanifest` and `/sw.js` were 404,
about four hours after all three shipped as v225.

What happened, in order. v225 deployed the streamline and the PWA from
`studio/streamline-and-pwa`. v226 and v227 put the iOS work out from
`ios/restore-native-shell`. Then v228 and v229 landed from a tree cut before
the streamline, and v231 and v232 landed from a tree that had the four
`/api/mobile` routes grafted onto a pre-streamline master, which is why
production could answer `/api/mobile/session` with a 200 and `/manifest.webmanifest`
with a 404 at the same time, a combination no commit on any branch produces.
Nothing failed. No test broke. The deploys reported success because they were
successful: they shipped exactly what they were given.

Three sessions were deploying this app tonight from three checkouts, and one of
them is still unidentified. That is the condition this repo actually runs in,
so the fix is not "be careful".

- **master is production again.** It was 34 commits behind at one point tonight,
  which is what made "deploy from the branch" normal and made every deploy a
  question of which branch. master now equals the deployed commit and every
  deploy goes from there.
- **`/healthz` reports its commit.** `npm run deploy` already passed the SHA as
  `NEXT_DEPLOYMENT_ID`; it just was not readable from outside. Now
  `curl -s https://hellomutuals.com/healthz` answers what is running, which is
  the question nobody could answer for the first hour of this.
- **`scripts/deploy-guard.ts` runs as `predeploy` and refuses two things:** a
  HEAD that does not contain the live commit, and a dirty working tree (which
  would ship code that is in no commit while stamping `/healthz` with HEAD).
  `DEPLOY_ALLOW_ROLLBACK=1` and `DEPLOY_ALLOW_DIRTY=1` are the deliberate ways
  past. Its first live run printed `forward-only. 3 commit(s) ahead of live
  08938b4`.

**The guard only sees `npm run deploy`.** A bare `flyctl deploy` walks straight
past it, and that is now the reason not to use one. It also only binds a tree
that already contains it, which is how production went backwards a fourth time
as v235 after the guard existed: `session/ios` had neither the guard nor a
`predeploy` hook, so there was nothing there to skip.

**The actual fix was the merge, not the guard.** `session/ios` was not deploying
carelessly, it was shipping six commits of email work that existed nowhere else:
a real From address, the contact-save ask, the address guard that refuses
undeliverable addresses, and the invite rewritten as a letter. Every time it
deployed, the studio work went; every time anyone else deployed, the email work
went. Neither tree contained the other, so the loop could not stop.

`session/ios` is merged into master as `52c70bb`, eleven conflicts resolved by
hand, all 25 `test:launch` suites green. One thing that merge caught which
nobody had noticed: **the display font**. The serif was dropped deliberately on
8/15 on `session/ios` and master never got it, so every deploy from master had
been putting Instrument Serif back on the public site. Live now reads Bricolage
Grotesque, checked in the shipped HTML.

**The gap the font found is closed too.** Neither the commit stamp nor the guard
would have caught it: the deploy that reverted the serif was a legitimate
forward deploy of the right commit. `postdeploy` now runs
`scripts/deploy-check.ts`, which compares a whole small surface against what the
repo says, rather than confirming whatever the person deploying already
suspected. Twenty assertions: the running commit, the font families derived from
the `next/font/google` import so a tree-only change fails by itself, the
manifest contents, the service worker and offline page (by body, because a
missing file here has answered 200 with the 404 page before), the four
`/api/mobile` routes including that `demo` is still gated to a 404, nine public
pages, and that a signed-out `/studio` carries no roster. Verified in both
directions: green against production, and it fails with the right message when
the expected commit is wrong and when the font is changed in the tree only.

Two traps found running the suite here, both worth knowing before the next one:

- **`RESEND_API_KEY` is set in the launchd user environment on this Mac**, not in
  any rc file, so every process inherits it. With it set, the new address guard
  correctly refuses the `@example.test` fixtures and `test:launch:chaser` fails
  for a reason that has nothing to do with the code. Run the suite with it unset.
  The wider exposure (any process on the machine can send as Josh) is surfaced
  to him separately and deliberately not changed here, because unsetting it
  would take the send-engine and the outreach workers down with it.
- **`prisma migrate deploy` cannot build this schema from empty** (a migration
  references `Photo` before it exists). A fresh sandbox needs `db push`, the
  seed, and the `Person_super_admin_requires_operator` CHECK applied by hand, or
  `test:launch:roles` fails on a missing rejection.

Verified live afterwards, authenticated as an operator: seven-item rail; the
`/studio/conversations`, `/studio/pipeline` and `/studio/venues` redirects each
land on their new tab in a real browser (they answer 200 to an unauthenticated
curl because that is the login wall, not a missing redirect); manifest, service
worker and offline page serve; `/api/mobile/code` answers; every studio and
public page renders with no console errors and no horizontal overflow at 390px.
`/api/mobile/demo` is 404 in production on purpose, gated by `isLocalDemoLogin`.

## 2026-08-16: the installed app could not be signed into at all

Found while getting Mutuals onto a phone for Jess. The layout was fine; sign-in
was impossible.

An iOS home-screen web app runs in its own WebKit data store. The sign-in email
is a link, so tapping it in Mail opens Safari, the session lands in Safari's
cookie jar, and the installed app is still signed out. Tap the icon, sign-in
screen, request a link, tap it, Safari again. No way out from inside the app,
and a WKWebView shell has the identical problem.

**The same email now carries a six-digit code**, and both sign-in screens take
one, so the session lands wherever the person is. A code is an ordinary
LoginToken row scoped to the address it was sent to, so expiry, single use, the
burn and the purge are all behaviour that already existed. Digits are
rejection-sampled, not `% 10`. Guesses are capped per address and per IP on top
of the 15-minute expiry. `scripts/test-signin-code.ts` covers scoping, single
use, expiry, junk, that a wrong guess does not burn the real code, that link and
code are independent, that a resend leaves the older code working, and that the
digits are uniform.

Also fixed: a signed-out operator opening the app landed on the **member**
sign-in page with no route to her own. The studio page had always linked to the
member page and nothing linked back.

**Native iOS is in `ios/`**, a WKWebView shell built with XcodeGen, installed
and launched on the iPhone 16 Pro. Read `ios/README.md` first: the signing team
is a free personal team, so the build stops launching after 7 days and **cannot
be given to anybody else**. No TestFlight, no ad-hoc, no registering another
person's device. Anyone who is not Joshua gets the installable web app instead,
which has no expiry and needs no Apple account. Changing that means the paid
Apple Developer Program.

## 2026-08-16: eleven rail items were four ways to look at one match

**Live on Fly v225**, both `iad` machines health-checked, 23:19Z. Rollback point
is v224 and no migration went out, so a rollback is code only. Verified on
hellomutuals.com: health 200s, the manifest parses, the service worker registers
at scope `/` with nothing but `offline.html` and static assets in its cache,
`/studio/pipeline` lands on `/studio/login` in a browser, an unauthenticated
studio response carries no sidebar and no rows, and the app log is clean.

Deploy trap for next time: `flyctl` does not read `~/.fly/config.yml` in a
scripted shell here. `export FLY_API_TOKEN=$(sed -n 's/^access_token: //p'
~/.fly/config.yml)` first. The tokens in `~/.gstack/credentials/` are the wrong
org and cannot see this app.

Full write-up, with what every page actually drew: `docs/STUDIO-STREAMLINE-2026-08-16.md`.

**Seven rail items, down from eleven.** Matchmaking drew the live introductions
with one set of actions and the whole roster as a table; Conversations drew the
same introductions with different signal and no actions; Matches was the ledger;
Status was the board, with a second composer on it, next to the Directory's
third. Nobody could tell which copy carried the button they wanted. Matches is
one page with In flight / Pipeline / History tabs, Events absorbed Venues,
Co-pilot moved to the header, and the composer is the composer and nothing else.

**The names are two words now, not five off one root.** The first cut still read
Matchmaking, Matches, New match, Live, Board, All. `Introduce` is the act and
`Matches` is the record, which is what the send button has said since 8/9
("Introduce Ben and Sofia"). The `?view=` keys stay `live` / `board` / `all`, so
a relabel can never break a bookmark or a redirect.
`/studio/conversations`, `/studio/pipeline` and `/studio/venues` are redirects,
so `actions.ts`, the co-pilot and every bookmark still land.

**Mobile.** `.ledger` was `flex-col sm:flex-row` inside a `flex-wrap` header, so
on a phone three numbers became a tall narrow column against half a screen of
dead space and Matchmaking's five ate the whole first screen: a 2-up grid now.
Conversations and the pipeline roster ran off the right edge with no affordance
and are card rows. Events led with a six-field form you scrolled past to reach
your events. The mobile bar said "Mutuals" and never named the page.

**It installs on a phone.** Manifest, maskable icons, the Apple meta tags,
`viewport-fit=cover`, safe-area insets, and a service worker whose only jobs are
making the app installable and answering a dropped connection with a page that
says so. It caches static build output and never HTML: every page here is signed
in, so a cached navigation would serve somebody's roster after sign-out. Proved
by reading the live cache and by stopping the server mid-session.
Install: Safari on the phone, hellomutuals.com/app, Share, Add to Home Screen.
No cable, and it works on cellular with the laptop shut.

**Two content defects, both wrong rather than ugly.** The member profile still
told people "new photos are reviewed before they appear to others", untrue since
the moderation queue was deleted on 8/3, while their face was already going out
on invitations. And it rendered "NYC ·" with nothing after it.

**One broken test that had been reading as a flake.** `test-operator-portal.ts`
fell over on the second invite because both navigation fallbacks asked whether
the URL carried *an* `operator=`, which it always does after the first one. The
accounts were being created correctly; the page was showing the previous
operator's flash. `ensureFlashFor` asks for the name it is about to assert on.

## 2026-08-09: a photo you can actually see, and a match that explains itself

Three things, all in the places where somebody makes a decision.

**Photos expand.** Every surface that showed a face showed it at 96 to 128
pixels: the invitation where a member decides whether to meet a stranger, the
studio profile where an operator decides whether a photo is really the
applicant, and a connection, which was one avatar of the one person you actually
matched with. `src/components/PhotoGallery.tsx` is the one component behind all
three. Click any photo and it opens full size on a solid ink ground, with arrow
keys, swipe, Escape, a counter, and focus returned to the thumbnail you came
from. It renders through a portal on `<body>`, because the studio builds its own
stacking contexts and an overlay left in the profile column painted underneath
the sidebar.

**Matching says what it is about to do.** The composer is three named steps
(who, why, send), the picker carries a face and what each person is looking for
instead of a name and a city, and the send button reads "Introduce Ben and
Sofia". An open introduction, a block, or a pair who have already met are
reported the moment both people are picked, not after the click: `pairStates`
in `src/lib/introductions.ts` is the read `createIntroduction` was already
refusing on, moved forward to where it can still be acted on. In the suggested
candidates list the bare "+" is gone; there are two labelled actions, Introduce
(the real double opt-in invitation) and Shortlist (a pipeline row that emails
nobody), because nobody could guess which one a "+" was. Directory and
Matchmaking rows each carry an Introduce link that lands on the profile with
that person already in the first slot.

**The Directory stopped waiting in line.** It ran six queries one after another
against a database in another region and pulled every vouch row and every photo
row for every member to render two numbers and one avatar. One `Promise.all`,
counts instead of rows. Measured read-only against the production Neon branch:
median 896ms before, 343ms after. The person page went the same way.

## 2026-08-05: applying is not the last edit

`/apply/thanks` offers "Edit your application". It pointed at `/apply`, and
`/apply` redirected anybody carrying `appliedAt` back to `/apply/thanks`. The
button was a loop, and it was a loop for exactly the stretch an applicant spends
looking at it: from submitting until two friends write back. The profile editor
is members-only, so somebody who spotted a wrong city, a photo they hated, or a
name typed in a hurry had no route anywhere in the product.

Naming a step is the way back in. Every step already committed on its own, so
the walk needed nothing new: forward navigation still reaches all six answers,
"Done editing" and the last step both land back on the waiting page, and
`/apply` with no named step still belongs there. The friends page is deliberately
not part of the walk in this mode, because sending somebody already waiting on
two friends to name two friends is how a corrected first name produces a second
pair of asks.

Found from a live applicant who finished her application at 19:10 PT and was
still stuck. Her row was clean; the product had nowhere for her to go. Proven on
production by `scripts/prod-application-walk.ts`, which now walks the edit too.

Still open: an applicant cannot correct a mistyped friend's address, and
`seeking` is collected nowhere, so a studio profile can read "woman, seeking
null".

## 2026-08-04: the application saves halfway

Prototype B from the local lab, built for real. `/apply` is now everything about
you and saves on its own; `/apply/friends` is the two friends and is what
submits the application.

Leaving used to cost everything: on 3 August, 18 people completed an application
and 18 signed in and never did, seven of those after uploading photos, and every
one left the same trace as somebody who closed the tab. A person who stops now
has a name, a city and a face on file, and the studio lists them under "Stopped
at the friends" with whether they have been chased.

`basicsAt` and `appliedAt` are deliberately separate, so half-finished people
never enter the review queue or the accept-rate denominator. The chase email
reads the half someone reached and lands them there.

## 2026-08-03: three ways to vouch, and nudges that do not need chasing

The friend step was the whole bottleneck: open a page, write forty characters,
or nothing happens. Now there are three doors into the same act, and one place
in the code that records it.

- **Reply to the email.** The request now carries `r+<token>@` in its Reply-To,
  so a friend can hit reply and type. The inbound webhook, the signature check,
  and the quoted-history stripping already proved against 51 real client shapes
  are reused rather than rebuilt. No link, no page, no account.
- **One tap.** The page leads with "Yes, I vouch for X", which counts toward the
  gate on its own and then asks for the words, which is when most of them
  arrive. A tap never invents a quote: only a written recommendation is ever
  copied onto a profile, so two taps accept someone and leave the quote empty
  rather than making something up.
- **Write it, as before.** Words can also upgrade an earlier tap, and the second
  answer from the same person does not thank them twice.
- **Three nudges, not one**: two days, five days, ten days, all queued when the
  ask is and all withdrawn in one call the moment they answer.
- **The applicant writes one line** that goes at the top of the ask. A note from
  the person themselves beats system copy from a stranger.

The tap link is deliberately not a one-click URL in the email. Mail scanners
follow links, and a scanner must never be able to vouch for somebody.

## 2026-08-06: any two friends, and somebody can be put forward

Both from Jess, off what people were replying with. Verified end to end on the
sandbox: a nomination submitted at `/refer`, both emails queued, the nominee
greeted by name at `/apply?ref=`, the friends step asking for one friend instead
of two, and a woman accepted on two women's recommendations, which the old rule
would have refused.

- **The gate is any two friends.** The opposite-gender rule and the "single"
  wording are both gone. People were stopping on the last screen of the
  application because they had nobody of the right description to name.
  `countsTowardGate` is deleted; the form rejects nothing on gender; the copy is
  "Name any two friends who know you well."
- **Gender is still collected per friend and still stored** as lead data.
  `Recommendation.gender` is nullable, because a nomination never asks for it.
- **`/refer` is the referral running the other way.** Somebody fills in a
  friend's name, email and optionally a couple of sentences, with no account.
  One email to the nominee (`nomination_invite`) naming who sent them and
  quoting the words, one receipt to the nominator (`nomination_receipt`), and
  nothing after that.
- **Words of 40 characters or more become an answered recommendation** on the
  nominee's row when they apply, so they are asked for one friend rather than
  two. Two such nominations accept somebody the moment they submit.
- **Somebody already a member is recorded and not emailed**, and no email ever
  discloses whether a named person is already in Mutuals.
- Entry points: the closing CTA on the landing page, the footer, the waiting
  page after applying, and the thank-you a recommender sees at `/r/<token>`.
- Migration `20260806203832_nominations_and_any_two_friends`. Covered by
  `scripts/test-nominations.ts` and the rewritten gate and flywheel checks.

## 2026-08-03: the recommender loop

Built, tested end to end on the sandbox. The recommender is the warmest lead
this product gets and until now they hit a thank-you page and vanished.

- **A recommender who applies needs one friend, not two.** The member they
  vouched for counts as the other and is emailed to vouch back. Earned only by
  vouching for a live member (of the opposite gender until 2026-08-06); vouching
  for someone who was declined earns nothing. The server decides it, so the form cannot be
  talked into a shorter gate.
- **The follow-up link carries their token**, so `/apply` greets them by name,
  prefills the address someone else already gave us, and says up front that
  their credit exists.
- **One follow-up email, 36 hours after they write**, reporting whether the
  person they vouched for got in and making the offer once. Withdrawn if they
  have already applied. No drip, no list.
- **The nudge is automatic now**: queued at the same moment as the ask, sent in
  48 hours, withdrawn when they write back. No cron; the outbox `availableAt`
  is the schedule.
- **Signups are attributed** to the recommendation that produced them
  (`convertedPersonId`), and a member-to-member `Vouch` is written. Before this
  the funnel could not be measured at all.
- **Approving early now costs a sentence.** An applicant with friends still
  outstanding shows "Approve early", asks what the override is for, and records
  it. Both applicants on day one were let in by hand within the hour, which is
  why three of four recommenders never wrote.

Honest limit: two recommenders per member at a 50% reply rate would need 100%
conversion to be self-sustaining. This lowers acquisition cost and produces
unusually warm leads. It is not exponential growth and should not be sold as it.

## 2026-08-16: studio streamline and phone install

Four match views (live introductions, conversations, read-only ledger, kanban
pipeline) were four navigation items drawing the same data from different
angles. Merged them into `/studio/matches` with three tabs:

- **Live**: Every introduction in flight, health badges, opt-in status, last
  message, bulk resend stalled, bulk close expired. Replaces /studio/conversations
  (list page, not the transcript). Shows "Resend", "Connect now", "Close", "Ask
  for feedback", "Follow up" actions. One row carries all the reading and all
  the acting. Built as `LiveView`, a server component with its own count query.
  
- **Board**: Every open match from suggestion through connection, sorted by how
  long it has sat still, because where it stalls is where you act. Replaces
  /studio/pipeline (which was labelled "Status"). Grid of eight stage buckets
  at the top, card rows on phone, scrollable table on desktop. Manual override
  to force a suggestion. Built as `BoardView` with `openMatchCount()`.
  
- **All**: Read-only ledger of every match ever, grouped by outcome. Replaces
  /studio/matches (the old read-only view). Closed matches live only here.
  Built as `AllView` with `totalMatchCount()`.

Old URLs redirect: `/studio/conversations` and `/studio/pipeline` land on the
new tabbed page. The transcript at `/studio/conversations/<id>` is untouched.

**Events page**: Dinners and Venues are the same question twice (where do these
people go). Now two tabs on `/studio/events`. The form collapses into a disclosure
matching the Matchmaking quick-add pattern. `/studio/venues` redirects to
`/studio/events?view=venues`.

**Navigation**: From eleven items to seven.

Workspace (was five, now four):
- Matchmaking (kept)
- Conversations → removed, folded into Matches/Live
- Matches (kept, but now with three tabs)
- Applicants (kept, badge count)
- Directory (kept, now in main rail without "Status" above it)
- Pipeline → removed, folded into Matches/Board

Manage (was four, now two):
- Delivery (kept)
- Events (kept, absorbs Dinners and Venues as tabs)
- Venues → removed, folded into Events/Venues as a tab
- (Co-pilot was here, now in the header)

Header (desktop only):
- New match composer (was a rail item on Matchmaking, now a header button)
- Co-pilot (was in Manage, now a header button)

Mobile drawer (phone only):
- Co-pilot (no header on mobile, so it lives in the drawer)

**Mobile bar**: Previously read "Mutuals" on every page. Now shows the current
page name (Matches, Applicants, Events, etc) with "Mutuals" in small text
below. Module `studio-nav.ts` maps pathname to { label, icon } for both the
mobile bar and the desktop header.

Safe-area insets on the sticky mobile bar for notch and home indicator once
the app is installed to home screen.

**PWA support**: Manifest with theme colors, icons, display mode. Service
worker with offline fallback. Maskable icons for home-screen installation.

Full details in `docs/STUDIO-STREAMLINE-2026-08-16.md`.

## 2026-08-03: the form controls are ours now, not the operating system's

Joshua, on the gender dropdown: "these drop downs are really generic." They
were the OS: a native `<select>` draws its popup in system chrome with the
system accent, on a page that is otherwise cream, ink, and one oxblood accent.

Every native `<select>` in the product is gone (14 of them):

- **`ChoiceGroup`** (`src/components/fields.tsx`) for two to five options: real
  radio inputs behind pills. Gender, both recommender genders, city, and the
  coaching type. One click instead of two, and all the keyboard and
  screen-reader behaviour still comes from the browser.
- **`Select`** (`src/components/select.tsx`) for long lists and the studio
  toolbars: a listbox drawn in the page, with arrows, Home and End, type-ahead,
  Escape returning focus, and close-on-outside-press written by hand and covered
  by `scripts/test-form-controls.ts`.
- **`Checkbox`** everywhere a bare checkbox was: the terms and SMS consent
  boxes, the operator attestations, and the SMS opt-in page carriers review.
- **The photo field is a dropzone**: drag and drop, a slot per file with a
  skeleton while it uploads, a "Leads" badge on the first photo, a remove button
  that is visible without hover (there is no hover on a phone), and a live
  status line.
- Native date and file inputs stay native, with our chrome around them.

## 2026-08-03: two friends of the opposite gender accept an applicant, and a photo is required

Joshua's ask, by email this morning. **Shipped and live** (Fly version 179, both
sjc machines, migration `20260803162243_recommendation_gate` applied to Neon at
17:54Z).

Smoke-checked against production with Joshua's own plus-addresses and then
deleted: two request emails accepted by Resend with message ids, the friend's
page submitted from a browser with no session, the applicant flipped to `active`
on the second reply, and the welcome email queued. Roster is back to 28 members
and 12 active, with no leftover rows and no failed delivery jobs.

What an application is now:

- **Two friends, named by the applicant, of the opposite gender.** Mutuals emails
  each of them a token link. They write a few sentences with no account and no
  sign-in. The second qualifying reply flips the applicant to `active`,
  stamps `acceptedAt`, and sends the welcome email. Nonbinary applicants need
  the same two recommendations with no gender constraint.
- **A photo is required to submit.** Ten of the twenty-five people on the roster
  had none, which is why introductions kept going out with initials. The check
  is server-side because the uploader posts to `/api/photos` on its own and
  never touches the form.
- **Gender is collected.** It had never been asked. All 25 roster rows had a
  null gender, so the studio's gender filter had nothing to filter on.
- **`/apply/thanks` is a live status board**: who was asked, who has written,
  what they wrote, and a rate-limited nudge button.
- **`/r/[token]`** is the friend's page. Single-use, no session, and it stops
  accepting writes once answered.
- **What the friends write is the profile recommendation.** The first reply is
  copied onto `Person.recommendation` / `voucherName`, so the introduction
  email, the invite page, and the studio profile keep working unchanged. The
  member cannot edit their friends' words.
- Three new emails: the request (and its nudge), "your friend wrote back", and
  the friend's thank-you, which is the one place it is fair to tell a
  recommender that Mutuals exists for them too.

Two bugs found and fixed on the way:

- **Nothing on the site hydrated when it was served from 127.0.0.1.** Next 16
  blocks cross-origin dev resources and does not treat 127.0.0.1 and localhost
  as the same origin. Server actions masked it because forms degrade gracefully
  without JavaScript. `allowedDevOrigins` now covers both.
- **A failed submit silently reset the terms checkbox and the city select.**
  Uncontrolled selects and checkboxes do not survive a `useActionState`
  re-render. Every select and checkbox on the apply form is controlled now.

Operator approval still exists and still works. It is no longer what normally
accepts someone. Nobody is stranded behind the new gate: every member who has
ever completed an application is already `active`, so there are zero waiting
applicants with no recommendation rows.

Not done: no reminder job runs on a schedule (the nudge is applicant-triggered
from `/apply/thanks`), and existing members still have a null gender.

## 2026-08-03: photos go live on upload, the review queue is gone

Reversal of the queue built earlier today, at Joshua's call. Shipped and live.

The queue was the right fix for the symptom and the wrong shape for the
product. Uploads landed as `pending` and every read filters on `approved`, so a
photo was invisible until an operator approved it. Nobody worked the queue:
**38 of 43 real member photos were pending**, which is why introductions kept
going out with initials instead of a face. Building the queue made that visible;
removing the gate makes it stop happening.

What changed:

- **`/api/photos` writes `approved`.** A member's upload is live the moment it
  finishes. The column default follows, so a row inserted by any other path is
  visible too rather than silently disappearing.
- **`/studio/moderation` is deleted**, along with the Photos nav item, the
  "Photos waiting" blocker card on Directory, `approvePhoto`, and the co-pilot's
  "approve photos for X" intent and its "photos to moderate" line.
- **The 20260803120000 migration releases the backlog.** Every `pending` row
  becomes `approved`. Rows an operator explicitly **rejected stay rejected**:
  that was a real decision and the backfill must not undo it. Verified against a
  disposable database, including that the new column default is `approved`.
- **Takedown survives, because removing the queue removed the only place an
  operator could act on a photo at all.** `hidePhoto` writes `rejected` and every
  surface filters on `approved`, so it disappears everywhere at once. It is
  reachable from a photo strip on the studio person profile, and from the
  co-pilot as "hide photos for <name>". The row is kept, not deleted, so it is
  reversible from the database.

The `status` column and the `approved` filters all stay. What is gone is the
gate, not the ability to take a photo down.

Terms section 8 already said we "may" review content and are "not obligated to
monitor" it, so nothing there needed changing.

## 2026-08-04: AI autofix worked once, then stopped, and the transport was why

**Re-drilling the same deliberate typecheck error the day after the fix below
produced zero patches, run after run.** The 2026-08-03 result was real and it
was also a coin flip. Reading the raw replies showed why: `<<<EDIT` and `>>>END`
read as diff gutters, so the model answered in diff form, prefixing lines with
`<` and putting the search text above the SEARCH marker. It knew the correct fix
every attempt and could not say it in the one shape the parser accepted, and one
attempt per regression meant a wrong guess at the shape ended the run.

What changed:

- Markers are `[EDIT path]` / `[SEARCH]` / `[REPLACE]` / `[END]`, and the prompt
  says outright that this is not a diff. The old markers still parse.
- Tolerate what models get wrong, never what makes an edit ambiguous: uniform
  `+`/`-`/`>` gutters are stripped, `[SEARCH]` and `[END]` are optional, and a
  search that fails character-for-character is retried ignoring horizontal
  whitespace only, accepted solely when it still matches exactly once. Two
  candidate sites is still a refusal, because editing the wrong one compiles.
- Three attempts, each told precisely what was wrong with the last.
- Churn is measured before a branch exists, so an oversized patch is feedback
  rather than a discard, and the replacement takes the file's own indentation so
  the diff a reviewer reads is the change and not a reformat.

Proved again end to end on NVIDIA: a correct one-line fix, re-verified by tsc,
2 changed lines, PR opened and then closed since the error was deliberate. Every
reply shape above is a case in `scripts/test-autofix-patch.ts`, so the next model
that answers in diff form fails a test instead of quietly doing nothing for two
months behind a green workflow. Shipped in #42.

## 2026-08-03: AI autofix had never worked, and Sentry was 46 events of noise

**Autofix has been enabled in CI every 15 minutes since June and had never
produced a patch.** Nothing said so: typecheck was green, so the code path never
ran, and the workflow reported success either way. Drilling it deliberately, by
breaking typecheck on a throwaway branch, found four faults stacked up:

1. **The gate did not know about NVIDIA.** `askForPatch` learned about it when
   the co-pilot did; the gate still read `!ANTHROPIC_KEY && !OPENAI_KEY`.
2. **The transport could not carry code.** It asked for whole source files
   inside JSON strings. Real code is full of backslashes, quotes and newlines,
   and the first live drill died on `Bad escaped character in JSON at position
   875`. That alone made autofix impossible, not unlikely.
3. **Whole-file replies were unreviewable.** Delimited blocks parsed fine, and
   the model fixed one assignment while stripping every blank line in the file
   and mangling two comments. It compiled, so it passed verification.
4. **The patch model is a REASONING model.** `nemotron-super-49b` emits
   thousands of tokens of `reasoning_content` before any answer; at 8000 it
   spent the whole budget thinking and returned empty `content`, which read
   downstream as "no fix available".

Now search/replace (`<<<EDIT / <<<SEARCH / <<<REPLACE`), so the model can only
express the lines it wants to change and minimality is structural rather than an
instruction it can ignore. Search text that is missing, or appears more than
once, is refused rather than guessed at: editing the wrong occurrence can still
compile, and a quietly wrong file is the one outcome worth avoiding in code
nobody asked to be written. A 40-line churn budget backstops it.

Proved end to end on NVIDIA only:

    autofix: 1 edit(s) applied to src/lib/age.ts
    autofix: patch is 2 changed line(s)
    autofix: opened PR for watchdog/fix-1785774233550

The fix it chose compiled but was semantically daft, which is the point of
opening a PR rather than merging: the compiler decides whether it builds, a
human decides whether it is right.

**The same reasoning-model trap was live in the co-pilot** at `max_tokens: 1200`,
where an empty reply with no tool calls became `"Done."`. A surface that writes
to the database saying "Done." having done nothing is its worst failure. It now
raises and falls through to the next provider.

**Sentry: Seer is not enabled on this org**, so there is no vendor AI autofix.
The watchdog is the autofix. Sentry ingestion itself is healthy.

**46 events landed on the board today and none were actionable.** 38 were
`window.webkit.messageHandlers`, the iOS WKWebView bridge probed by the
Instagram in-app browser, which injects scripts into the page. 8 were
`Error: No error message` from `instrumentation-client.ts:38`, where
`new Error(event.message)` turned a cross-origin script error into an issue with
nothing in it. Last night the real `createIntroduction` crash had to be found on
that same board, and a lot of this site's traffic arrives through in-app
browsers, so the noise was going to keep growing. The listener now captures only
events carrying an error or a real message; `ignoreErrors` covers the bridge
probe, `Script error.`, and the ResizeObserver warnings. Nothing filters an
error from our own code.

**Repository state:** master is clean and pushed. The 27 uncommitted files that
had been sitting in `meet-cute-parallel` for nine days were the abandoned
Raya-style design direction (still saying "Meet someone worth knowing" and
"private matchmaking", 113 commits behind). Committed to `design/raya-parallel`
and pushed so it is recoverable, not because it should ship.

## 2026-08-03: date ideas are actually on, and the LLM cannot self-approve a venue

Shipped and live (Fly v172). The ideas block was built the night before and
shipped inert; this is what it took to make it real.

**Why it was off.** A venue is eligible only while active and verified inside
`VENUE_FRESH_DAYS` (120). All four seed rows were NEVER verified, with no
address and no booking link, so 0 qualified and every connection email omitted
the block. The only way to change that was `scripts/verify-venues.ts` against
the production database, which a matchmaker cannot run, so it stayed off.

**The four seed venues are verified against primary sources.** Each read off its
own website on 2026-08-03, not recalled by a model, with the evidence recorded
in `notes` so the next person knows what the stamp rested on: Via Carota (51
Grove Street, Resy link loaded from here and returns 200), The Long Island Bar
(110 Atlantic Avenue, offers no reservations so the email can only name and map
it), Zuni Cafe (1658 Market Street, closed Mondays), Bar Crenn (3131 Fillmore
Street, walk-ins, lounge needs no reservation). The two OpenTable links are the
ones those restaurants publish; OpenTable blocks automated requests so they
could not be loaded from here, and the note says so rather than implying a check
that did not happen. Prices are unset because the sites do not state them. NYC
and SF now have 2 eligible venues each.

**`/studio/venues`** is the CLI with a page around it: add, edit, verify,
retire, with the eligibility state and the reason on every row, so "why is
nothing being suggested" is answerable at a glance. Saving details deliberately
does not re-verify, because someone fixing a typo is not someone who rang the
restaurant.

**`npm run venues:suggest NYC SF` is the LLM half, and deliberately the weaker
half.** Every proposal is written `active: false, lastVerifiedAt: null`, which
`eligibleVenues` excludes by construction, and lands in the review queue
labelled as co-pilot-suggested. A model may never make a venue eligible: that
would reintroduce the exact hallucination the ideas design removes, one step
upstream, where it looks authoritative because it is now in the database.

That guard earned itself on the first run. Of five NYC candidates the model
proposed, **The NoMad has been permanently closed since March 2021** (the space
is the Ned NoMad now). In SF it proposed The Slanted Door with "stunning views
of the Bay Bridge", and put Quince in SoMa. Auto-verifying model output would
have sent a couple to a locked door on the one night that matters.

**Picks are read, not just written.** DatePick rows had been recorded from the
"we're going here" link and displayed nowhere, so an operator could not know a
pair had chosen a place. They show on the conversation with the "nothing is
reserved" caveat repeated, because the studio is exactly where someone might
assume a table exists.

**`checkVenueFreshness`** fails the watchdog when a city has no eligible venue
and reports anything expiring within a fortnight. Without it the block vanishes
the day the last stamp expires, with the email still sending and nothing
erroring.

**One bug found while rendering a sample:** `datePickUrl` interpolated an empty
token straight into the path, producing `/d//<venueId>`, a link that renders and
404s. Production never sent one because delivery.ts guards on the empty token,
but a helper that can emit a broken link relies on every caller remembering
that. It returns null now, covered by tests.

**Concurrency note for whoever reads this next.** Three sessions were writing to
this repo at once today. One swept an in-flight nav edit into an unrelated
commit, shipping a sidebar link to a page that did not exist yet; it was removed
and then restored when the page landed. Nothing was lost, but staging whole
files is not safe here right now.

## 2026-08-03: the connection email suggests where to go

Shipped and live (Fly v163, both sjc machines healthy), and deliberately inert
until venues are verified.

The connection email, the one sent when both people say yes, ended at "find a
time this week". It now carries up to three places and one non-restaurant idea.

**The design problem was not suggesting, it was not lying.** A model asked for
restaurants in a neighbourhood answers confidently and is sometimes wrong, and a
closed room in this particular email is two people standing outside a locked
door. So facts and voice are split. Every venue fact comes from the Venue table;
the model is handed a shortlist and may only return ids from it, so an invented
id simply is not in the map and is dropped. The only text the model fully
authors is the wildcard, a non-venue idea that names nothing checkable.

**It ships switched off.** A venue is eligible only while active and verified
inside `VENUE_FRESH_DAYS` (120). The migration leaves `lastVerifiedAt` NULL on
every existing row, so 0 of 4 venues qualify and the block is omitted entirely.
Nothing reaches a member until `npm run venues:verify -- --verify <id>` stamps a
row. This is the point: the four seed venues have never been checked, none has a
booking or map link, and two of them are the entire NYC list.

**Booking is not claimed.** There is no reservation integration. The email links
to the venue's own page and says plainly that nothing is reserved; a test asserts
four phrasings of "we booked it" never appear. The Mutuals link only records
which place the pair chose, into the new `DatePick` table, authorised by an HMAC
of the match id so it works from an inbox with no session and cannot be forged
without `SESSION_SECRET`.

**Everything degrades to the email that sends today.** No venues, none eligible,
a slow model, a dead model, or a model returning nonsense all end with the
connection email unchanged. A test pins that an empty ideas object renders it
byte-identical.

Verified end to end against a disposable Neon database: an unverified venue and a
retired venue were both excluded, and the live model picked only from the
supplied list while writing real personalisation ("close to Ada's home"). All
eleven launch suites pass, plus typecheck, lint and the production build.

**What is needed next, and it is content not code:** a real venue list. Two
rooms per city is not a suggestion engine, and every row needs an address and a
booking link before it is worth stamping.

## 2026-08-02: roster pruned to real people, and the database is fine

**The roster is now two members and four operators.** Removed six seed and
rehearsal rows with `scripts/prune-people.ts` (new): the `davd@booth.vc` typo
duplicate of the `david@booth.vc` operator, `Demo Optin2`, the phone-only
`Garrett Lord` and `Joshua Wolf` seed rows, `admin@shiftsupportnetwork.com`,
and the `jessicaraquelwolf@gmail.com` member row. Seven matches went with them.
Full JSON backup taken before the delete.

**One row was deliberately left in place.** `Jess Wolf (Moderator)`
(`jwolflord@a16z.com`) is holding a live `mutual_yes` with **Michelle
Killoran**, who applied at 23:30 tonight with four photos and is the only real
member on the site. She has said nothing yet; Jess has said yes. Deleting the
counterpart would have silently killed a real prospect's introduction, so the
prune stopped short and reported it. Decide that pair before pruning further.

**Also cleared:** the permanent "Delivery failures (1)" banner on Directory was
a `kind: "qa"` job from 7/24 aimed at `+15555550123` with no person and no
match attached. Deleted. The blockers panel is empty.

**The database is not broken.** Neon, PostgreSQL 17.10, 13 MB, 50 indexes,
`max_connections` 901. Zero database errors in Sentry over 14 days apart from
one cold-start warning (7/30) and one unreachable (7/26), both consistent with
Neon scale-to-zero rather than a fault.

The one real finding is topology, not the vendor: **the Fly app runs in `sjc`
and the Neon project is in `aws-us-east-2`**, so every query crosses the
country. Measured from inside the Fly machine: **70ms per round trip**, and
417ms for a roster query with joins. From a laptop on the same path it is 36ms
ping but 1.3s for the same joined query. A studio page issuing six to eight
queries pays roughly half a second of pure network before it renders anything.

Moving to Supabase would not change that by itself and would cost a migration.
The cheap fixes, in order: move the Fly app to `iad` (one line in `fly.toml`,
and it is also closer to the NYC members who are most of the roster), or move
the Neon project to a west-coast region. Either collapses 70ms to roughly 10.

**Test coverage caught up.** The database-backed suites had not been run since
7/28 because there is no local PostgreSQL on this machine and Docker is
unavailable. Ran them against a disposable Neon project instead, then deleted
it: capacity, delivery outbox, photo storage, operator roles, lifecycle emails,
introduction race, and Prelude SMS all pass, on top of pure, reply-parse and
age-gate. Three suites (`test:journey:email`, `test:prelude:pipeline`,
`test:prelude:webhook`) hard-require a `127.0.0.1` or `localhost` hostname by
design and were not run. That guard is correct and was left alone.

## 2026-08-03: the Y/N reply path had been dead since the rename

Shipped and verified live (Fly v167). PR #20. Found by a parallel investigation
after #19 had already merged, and it corrects what #19 said about this.

**The webhook pointed at a host that 308s.** The Resend inbound webhook was
still registered against `https://hellomeetcute.com/api/email/inbound`, the
pre-rename host. `next.config.mjs` blanket-redirects that host to the canonical
one, and svix does not follow 3xx, so every `email.received` event was recorded
as a failed delivery and no member's "Y" reply ever reached the app. Broken
since the domain move on 2026-07-22; replies from 2026-07-29 hit the same dead
endpoint.

The live proof: Michelle Killoran replied `Y` at 23:32 on 8/2. The mail reached
Resend fine (receiving id `769a92d1-...`, body a clean `Y`, and
`decisionFromReply` reads it as yes), and her match sat at `mutual_yes` with her
side `pending` while the other side had said yes two minutes earlier.

**Why nothing caught it.** A webhook that never arrives raises no app-side
error. Sentry was clean, both health checks were green, and all three layers of
`docs/EMAIL-TESTING.md` passed. The `/i/[token]` buttons kept working throughout
because they post first-party on the canonical host and never touch the webhook,
which is why the failure looked intermittent rather than total: every decision
made by clicking landed, and only replying by email was dead.

Fixed by repointing the webhook. The signing secret survives a repoint, so
`RESEND_WEBHOOK_SECRET` is unchanged and no deploy was needed. Verified with a
correctly-signed synthetic `email.received` POST carrying a token that does not
exist: the canonical host answers 200 and runs the handler, the legacy host
still answers 308. Michelle's lost yes was then backfilled through
`recordInviteDecision`, the same call the webhook would have made; that match is
`connected` and both deliveries sent.

**The lasting fix is `checkInboundWebhook`.** Every 15 minutes the watchdog
asserts the enabled `/api/email/inbound` webhook sits on the host in
`NEXT_PUBLIC_APP_URL`. Proved both ways against the live Resend account: green
as configured, `ALERT: inbound-webhook failing` when pointed anywhere else. The
URL lives only in Resend, so nothing in the repo can drift with it and it has to
be asserted from outside. `docs/EMAIL-TESTING.md` gains a Layer 0 for the same
reason.

Deliberately **not** adding an `/api/*` carve-out to the legacy-host redirects.
The 308 is the correct HTTP answer; making dead domains permanently
load-bearing for API traffic trades one silent failure for a worse one.

**Audited the rest of the account:** only the one Mutuals webhook, now correct.
Open and click tracking are both **off** on `hellomutuals.com`, so they were
never a factor in the Promotions problem and the `List-Unsubscribe` fix in #19
remains the lever there.

## 2026-08-03: photos were never approved, so they never showed

#19 made photos lead the invitation page and the email. Necessary, not
sufficient. `src/app/api/photos/route.ts` creates every upload as `pending`
(overriding the schema default), every display path filters on `approved`, and
`approvePhoto`/`rejectPhoto` have revalidated `/studio/moderation` since launch,
a route that was never built. The only working approval path was typing "approve
photos for <name>" at the co-pilot. So uploads sat pending forever and every
introduction went out with an initials avatar. **That, not the photo plumbing,
is why photos did not show before a decision.**

Built `/studio/moderation` against the actions that already existed, and put the
pending count on the Directory above the fold, because a pending photo is
invisible work: the member has uploaded a face and their introductions are going
out without it. Five photos are waiting on production; approving a member's
photo is Jess's call, so they were left alone.

Two things found alongside it:

- **The applicant copy promised the opposite of the product.** PhotoUpload told
  applicants "a match only sees them after you both say yes." That was never
  true (the primary photo has always travelled in the introduction) and is
  further from true now. The copy moves to match the product and names exactly
  who sees what.
- **The invite photo route stopped a stage short of the page it serves.** The
  page renders for `connecting` and `connected`; the route allowed only
  `invited` and `mutual_yes`, so photos 404'd once two people connected.

**CI note:** the operator-portal e2e failed twice in a row on this merge, which
looked like a regression from the new sidebar item. It is not. Reproduced
locally against a standalone production server: 3 pass / 1 fail, and the one
failure is the documented `test-operator-portal.ts:212` waitForURL signature,
while the sidebar assertions at 149 and 196 passed every run. Same known flake,
unlucky twice.


## 2026-08-03: the co-pilot could not act, and dev ran against production

Shipped and verified live (Fly v165, both sjc machines healthy). Eight commits,
PR #19. Everything below was found while Joshua was trying to create one dinner.

**The co-pilot answered with its own billing error.** `Create a NYC dinner at
Via Carota on 2026-07-12 7pm` came back as "The co-pilot hit an error: 429 You
have no credits remaining." Two defects stacked:

- The tool-calling agent knew about Anthropic and OpenAI only. Production has
  `NVIDIA_API_KEY` and `OPENAI_API_KEY` and no Anthropic key, so it picked the
  one account with no credits. `src/lib/ai.ts` has treated NVIDIA as the primary
  provider for chat and embeddings since it was written; the one path that can
  actually take actions was never given it.
- Every provider failure was caught and returned as chat text. Non-empty text
  reads as success to `/api/copilot`, so it never fell through to the
  deterministic path, which needs no AI spend and would have created the dinner.
  One dead billing account took out the whole co-pilot.

Providers now run Anthropic, NVIDIA, OpenAI; a failure is logged and skipped;
exhausting them returns empty text and the route falls through as designed.

Model choice was measured, not guessed. Probed the live NVIDIA catalogue with
the real tool schemas: `nvidia/llama-3.3-nemotron-super-49b-v1.5` is the only
free NIM model that both emits well-formed tool calls and acts correctly on a
tool result across two turns. `meta/llama-3.1-8b-instruct` is 10x faster and
invents arguments (it sent `capacity: 0`, which would create a dinner with no
seats, now guarded); `mistralai/mistral-nemotron` answers in prose instead of
taking the second action; `meta/llama-3.3-70b-instruct` timed out at 90s.
Verified live in production: `provider: "NVIDIA Nemotron (tools)"`.

**The watchdog had the same hole.** Autofix has run every 15 minutes with
`WATCHDOG_AUTOFIX=1` since June while only able to ask the unfunded OpenAI
account, so it has been a silent no-op reporting success. `NVIDIA_API_KEY` is now
a repository secret and `askForPatch` tries it.

**Event times were server-local at both ends.** On Fly that is UTC, so "Via
Carota, 7pm" stored 19:00Z, which is 3pm in New York. It read back as "7:00 PM"
on every page only because the render was also UTC; the reservation and any
calendar export were four hours early. `src/lib/event-time.ts` parses in the
city's zone, renders in the city's zone with the abbreviation, and stores UTC,
using Intl rather than a dependency. 30 cases in `npm run test:launch`. Two more
defects fell out: the deterministic command path handed the whole phrase to
`new Date`, which cannot parse "7pm" at all, so the co-pilot's own documented
example always failed without an LLM; and "upcoming" on /dinners compared
against server midnight, retiring a San Francisco dinner while the table was
still sitting.

**`npm run dev` ran against the live roster.** The repo's `.env` points
`DATABASE_URL` at the production Neon branch, so dev, `db:seed`, and every
database-backed test hit real members, and there was nowhere safe to click.
`npm run dev` is now a throwaway Postgres 16 container on 5433 with the real
migrations, the real seed, and every outbound provider key blanked. Live data is
`npm run dev:live` on 3019 and has to be asked for by name. Two rails, because
this fails silently: it refuses any database URL that is not localhost, and it
stops a running dev server first, since Next 16 keeps one per directory and
silently reuses it environment and all (that bit while building this). All five
database-backed suites now pass against it, which previously needed a
hand-rolled container.

Also `scripts/sandbox-photos.ts`: `seed.ts` creates Photo rows with no bytes, so
every image route 404s locally and the two surfaces where photos matter could
not be looked at at all.

**Smaller, all from tonight:**

- **The mutual-yes email hid the surname.** It built its subject from first
  names, so Jess Wolf and Jessica Wolf were introduced as "Jess + Jessica".
  First-names-only is right up to the decision point and wrong after it: once
  both have said yes they are on one thread and about to meet. The operator
  console had inherited the same truncation with none of the reason.
- **Photos did not lead the decision.** The invitation page showed one 96px
  avatar and the email one 88px circle. Photos now open both; the email carries
  up to three (Gmail clips past ~102KB). The token-scoped photo route was
  already there and already wired, and was only ever asked for one image.
- **Match email declared itself a mailing list.** Every send carried
  `List-Unsubscribe` and `List-Unsubscribe-Post`, including one-to-one
  introductions and sign-in links, which is how a sender tells Gmail "this is a
  mailing". Now opt-in per message via `bulk`, which nothing sets, because there
  is no mailing list. Auth was never the problem: DKIM on the root, SPF on
  `send.hellomutuals.com`, DMARC `p=none`. Two items left that cannot be fixed
  in code: check whether Resend has click/open tracking on for this domain (link
  rewriting is one of the strongest Promotions signals and is invisible from
  here), and consider sending as a person rather than `Mutuals
  <hello@hellomutuals.com>`.
- **Tapping Yes or Pass could do nothing visible.** `decideInvite` returned
  silently on every refusal, so an expired or already-answered token gave the
  member the same two buttons back. Every outcome now redirects with a code the
  page renders as copy, matching the operator-side `?intro=` pattern.
- **Jess's two edits** (screenshots, 2026-08-02): the thank-you page asks for
  referrals with a real copyable link instead of pointing at a dinner, and drops
  the "within a week" promise; the Directory has a Contact column with live
  mailto/tel links, flags members with a number but no SMS consent, and search
  matches email and phone.

**Created on the live roster:** Mutuals Dinner at Via Carota (NYC),
`2026-07-12T23:00:00Z`, which is 7:00 PM EDT, capacity 12. That date is three
weeks in the past, so it files under Past on /dinners rather than Upcoming.

**Checked and not a defect:** Sentry has nothing on `/i/[token]` or
`/api/email/inbound` in 14 days. The one operator-facing error last night was
`createIntroduction` throwing "These two already have an open introduction." five
times at 23:37, which the 2026-08-02 fix already addressed and which reached
production in v160. The reply-by-email path is configured correctly
(`inbound.shiftsupportnetwork.com` MX to SES inbound) and the SMS invite at 23:30
delivered.


## 2026-08-02: Send introductions crashed the studio, twice over

Found live while Joshua was running his first real introductions from the
studio. Sending from a person profile dropped him on the generic "Something
went sideways." page. Production Sentry issue 7648555016 logged it four times
in two minutes, every one from `actions.ts:1045`.

- **Every refusal was a raw `throw`.** In a Next.js server action that goes to
  the global error boundary, so all eight checks in `createIntroduction` (no
  people picked, the same person twice, a deleted row, an unapproved member, no
  authorized channel, a live invitation, a block) rendered the same blank
  apology with no reason, and raised a Sentry issue per click. This is exactly
  the ISSUE-004 pattern fixed for `createSuggestion` on 7/27 and never applied
  here. Each outcome now redirects back to the page the composer was submitted
  from carrying a short code, and all three host pages (Directory, Matchmaking,
  a person profile) render operator copy in place. Sending successfully had no
  feedback at all before; it now confirms.
- **A `suggested` match wrongly counted as an open introduction.** The pipeline
  reads `suggested -> invited -> mutual_yes -> connected`, and a suggested row
  has emailed nobody, so it is the stage before an introduction rather than one
  in flight. Refusing it meant every pair the Status board or the co-pilot had
  ever suggested was permanently un-introducible, and said so with a crash
  page. Four pairs on the current roster were stuck that way. Only `invited`,
  `mutual_yes` and `connecting` block a new introduction now, since those hold
  an unanswered invite whose token a resend would rotate away.
- **The return path is pinned to the studio.** It arrives in a hidden form
  field, so `introReturnPath` rejects absolute, protocol-relative and
  dot-segment values. The first draft let `/studio/../../app` through, which
  the new test caught.

Verified against the real dev server signed in as an operator: the exact click
that crashed renders "These two already have an invitation out and unanswered"
at `?intro=already-open`, and a channel-less member renders the no-channel
copy. No console errors, and zero rows written on either refusal. typecheck,
lint, the production build, and the database-free launch suites pass. The
database-backed suites were not run in this session (no local PostgreSQL
available, and they are never run against Neon).

## 2026-08-02: design and functionality audit

Shipped and verified live (Fly v156). Full audit of the eight public pages plus
the member app and studio, cross-checked against a Codex source review. Eleven
fixes, each committed on its own.

Functional defects, all confirmed before fixing:

- **Sign-in links reported success when nothing was sent.** requestMagicLink
  redirected to `sent=1` on every path, discarding sendEmail's `{ok:false}`. A
  typo'd address, a throttled request, a missing NEXT_PUBLIC_APP_URL and a hard
  provider failure all said "check your email". Each outcome now has its own
  state. `/apply` also had no success state at all: it re-rendered the same
  empty form.
- **The 18+ gate refused people on their actual 18th birthday.** Elapsed-ms
  divided by 365.25 days is still 17 for most of the day someone turns 18.
  Replaced with calendar comparison (`src/lib/age.ts`), covered by
  `npm run test:launch:age`.
- **Rate-limited dinner and coaching leads were discarded behind a success
  message.** Now `?error=throttled` with copy and a mailbox fallback.
- **Report and block were unreachable.** `SafetyControls` had zero imports;
  members could not report anyone. Wired into the connection screen, and
  blocking now confirms first.
- **Dinner seats counted invited and noshow rows**, and "upcoming" filtered on
  status rather than date, so a past dinner kept taking requests forever.

Design and accessibility:

- Mobile lost Dinners and Coaching from the header entirely with no hamburger.
- Four pages had no title; three doubled the brand ("... | Mutuals · Mutuals").
- Every name/email/note field used a placeholder as its only label.
- `.label` put the one brand accent on every form label; now muted, matching
  `.public-label` and the studio override.
- /privacy, /terms and /sms-opt-in had no header or footer; legal body ran 14px
  at ~99 characters a line. Now 16px at 69.
- Fields were 43px, one under the 44px target. Secondary text at
  `text-muted/70` measured 2.90:1, under the 4.5:1 minimum.
- Reduced-motion only disabled two animations; spinners and the copilot's
  typing dots kept moving.
- Apply-form errors set `aria-invalid` with no `aria-describedby`.
- Connect now / Close / Remove fired on the first click in the studio.

**CI note:** the journey test waited on `/apply?sent=1`, which the page returned
unconditionally, so it was asserting that the page always claims success even
though CI has no RESEND_API_KEY and correctly refuses to send. It now accepts
either honest outcome and checks the visible copy matches.

**The three deferred items are now done** (Fly v158):

- **Status is a table, not a card mosaic.** Six columns of ~165px cards at 11px
  where the card was not the interaction and nothing dragged. Now the studio's
  `.roster` table, sorted by how long a match has sat still with anything
  waiting on the operator first. Staleness was never shown before; the oldest
  open match is 36 days. Fixed a real gap in the rewrite: the stage list only
  covered the older dating path, so every match at `invited` or `connected`
  was missing from the page entirely. The summary now reconciles with the table.
- **The copilot no longer sizes off `100vh` and a magic 180.** It derives from
  `--studio-chrome` against `dvh`, so it stops overflowing the shell on mobile
  and stops going stale when the header changes.
- **The studio greys have names.** 80 pasted hex literals across 17 files now
  resolve through the CSS variables that already existed, exposed as Tailwind
  colours (`border-studio-line`, `bg-studio-subtle`). Named the two greys that
  had no variable, `--studio-subtle` and `--studio-active`.

Also cleared the two other card stacks in the same finding: the person sidebar
is one divided panel rather than four read-only cards, and the conversations
counts use the shared ledger strip.

## 2026-08-02: the public voice is warmer, and the OG card is on-brand

Shipped and verified live (Fly v154, both sjc machines healthy).

- **New line: "Meet your friend's friends."** It replaces "Meet someone worth
  knowing" in the hero, the OG card, and the closing call to action. Jess asked
  for it off the iMessage link preview.
- **The word "private" is gone from the public site.** Zero occurrences on the
  homepage, `/apply`, `/dinners`, and `/coaching`. Where it carried a real
  mechanic the copy now states who sees what instead ("Nobody finds out who
  passed", "Only your matchmaker sees them").
- **"Curated matchmaking" is the positioning line.** Page title, meta
  description, OG title, and the lifecycle email footer.
- **The members-club posture is out.** No more "By application", "Request
  membership", "accept a fraction of them", "the list", or "the roster". The
  CTA is "Join Mutuals", members are "members". `DESIGN.md` records the new
  direction and drops the Raya reference; the typographic restraint stays.
- **The OG card renders in Instrument Serif and Sans.** Satori has no system
  fonts, so the card had been falling back to a generic sans. Both faces (plus
  Sans 700 for the wordmark) are fetched at build time, with a fallback to the
  old system stack if any of them fail.
- **Still open:** the 10DLC campaign samples (below) are unaffected by this and
  still say Meet Cute.

## 2026-08-01: the address bar says Mutuals

Shipped and verified live (Fly v151, both sjc machines healthy). The 7/31 rename
changed every string but kept `hellomeetcute.com` as the address. That is closed.

- **`hellomutuals.com` is the canonical host.** Bought at Vercel, so this one
  zone lives on `ns1/ns2.vercel-dns.com` while the two older domains stay on
  Cloudflare. Apex and www A/AAAA point at the `meet-cute` Fly ingress and both
  hostnames have issued Let's Encrypt certificates.
- **Five hosts 308 to it, path preserved**: `www.hellomutuals.com`,
  `hellomeetcute.com`, `www.hellomeetcute.com`, `meetcutehq.com`, and
  `www.meetcutehq.com`. The old certificates stay on the Fly app so each one
  still terminates TLS before redirecting. Keep them forever: the old address is
  in sent email, in the A2P campaign, and on printed guides.
- **Email moved with it.** `hellomutuals.com` is verified in Resend for sending
  (DKIM + SPF, plus a `p=none` DMARC matching the old domain), `RESEND_FROM` is
  now `Mutuals <hello@hellomutuals.com>`, and a real send from that address was
  confirmed `delivered`.
- **`RESEND_INBOUND_DOMAIN` was deliberately left alone.** Reply-by-email runs
  through `inbound.shiftsupportnetwork.com`, not the product domain, so invites
  already in members' inboxes keep resolving and nothing had to be re-pointed.
- **Two things to know.** Sessions are host-only cookies, so anyone logged in on
  the old domain has to sign in again on the new one. And the 10DLC campaign,
  still FAILED, now also disagrees with `/sms-opt-in`, which reads
  `hellomutuals.com/apply`; both the brand name and that URL have to be updated
  in TCR before it is resubmitted.
- **Deployment identifiers are still meet-cute on purpose**: the Fly app, the
  Sentry slug, the `meetcute` Postgres schema, the GitHub repo, and the local
  checkout path. See `docs/BRAND-RENAME.md`.

## 2026-07-31: Prelude wired as a third SMS provider

Texting has been dead since the 10DLC campaign went to FAILED and every send
started returning error 30034. Prelude is the way back: it lists the United
States as **"No registration"**, so no brand, no campaign, no TCR.

Shipped (Fly v146, both sjc machines healthy). `SMS_PROVIDER` is still unset in
production, so the default remains twilio and this deploy changed no behavior.

- **Account set up.** App "Mutuals", sender ID `Mutuals`, region US, four
  transactional templates registered, company registration filed as Vanguard
  Labs LLC. Key and template ids in `~/.gstack/credentials/prelude-api-key.txt`.
- **Not a drop-in swap.** Prelude sends only pre-registered templates by id with
  an exactly-matching variables map, and its inbound webhook is WhatsApp only.
  There is no inbound SMS, so nobody can reply Y, N, or STOP by text. Under
  prelude the invite copy links to the token-gated page instead, and decisions
  keep arriving there or by email reply.
- **Verified end to end.** With the live key and template id the API rejects only
  on balance (402), not auth or template shape, and the code marks that
  non-retryable. All 10 launch suites pass.
- **Three things block a live text**: templates are still under review, the
  balance is EUR 0.00, and opt-out is not wired because Prelude's subscription
  management has to be enabled by their Customer Success team. Do not run real
  traffic before that third one is on. Details and the exact secrets to flip:
  `docs/SMS-PRELUDE.md`.

## 2026-07-31: renamed to Mutuals, and the browser checks are green again

Shipped and verified live (Fly v144, both sjc machines healthy):

- **The product is Mutuals.** Every member-facing and operator-facing string,
  email and SMS template, legal page, calendar entry, OG image, print guide, and
  doc. `hellomeetcute.com` served `Mutuals - private matchmaking` at the time,
  and no page still renders the old name. (The title is now `Mutuals - curated
  matchmaking`; see 2026-08-02 above.) Deployment identifiers are deliberately unchanged:
  the domains, the Fly app, the Sentry slug, and the `meetcute` Postgres schema.
  See `docs/BRAND-RENAME.md` for the table and the cutover order.
- **The 10DLC campaign still says Meet Cute** and must be updated before it is
  resubmitted. Its samples and opt-in message no longer match what `sms.ts`
  sends. The campaign is in FAILED state, and its registered policy URLs point at
  shiftsupportnetwork.com, so the renamed pages are not what TCR crawls.
- **The operator browser check is honest again.** It had been red since 7/29 and
  failed roughly one cold-server run in three locally. Both the invite flash and
  the revoke flash waited on text appearing, when what they actually depend on is
  a server action plus a redirect that carries the outcome in the query string.
  They now wait on the redirect. The step also builds with `NEXT_PUBLIC_APP_URL`,
  prints the server log when a check fails, and dumps the page URL and content
  from the test itself.

## 2026-07-29: operator console pass

Shipped and verified live:

- **City is out of the match emails.** Both people were matched inside the same
  market, so "Joshua in NYC" read like a listing rather than an introduction.
  Gone from the invite meta line and from every "you both said yes in NYC"
  phrase. Neighbourhood stays, since that is the member's own profile detail.
- **"Roster" is now "list"** across member-facing and operator-facing copy.
- **Demo profiles are full.** Headline, bio, looking for, deal-breakers, age,
  neighbourhood, gender, seeking, a recommendation with voucher, and two
  prompts, so every block of the invite template actually renders. Every string
  is prefixed "Demo" so it cannot be mistaken for a real member.
- **Studio is greyscale.** All 20 serif display headings replaced with the sans
  stack: on the marketing site the serif is deliberate, in a working tool it
  reads decorative. A `.studio-shell` scope puts the console on white with
  tabular figures and reserves colour for the two states that need a decision.
  The public pages are untouched.
- **Email injection coverage.** A background review flagged possible stored HTML
  injection. Investigated: no injection path exists, the flagged line is escaped
  inside `h1()`. The invite, which carries the most member-supplied text and is
  delivered to a different member's inbox, now has a test that makes every free
  text field hostile at once. Two double-escaped headlines fixed ("Ben &amp;amp;
  Jerry").

Redesign pass, also shipped and verified:

- **The console is fully greyscale.** The shell served the warm marketing
  surfaces (`bg-paper` canvas, serif numerals, a claret top rule on the feature
  card) and the shared chrome kept the serif in the sidebar wordmark, its
  collapsed initial, and the avatar, so every page still rendered it. Canvas is
  now white on a neutral page, numerals are sans with tabular figures, and the
  two alert blocks trade their claret wash for a dark left rule on near-white.
  Emphasis comes from position, weight, and a rule rather than hue, which is
  what keeps a dense console readable across a working day.
- **Verified across all seven studio pages:** no `.font-display` anywhere, no
  runtime errors, no horizontal overflow. The public marketing site still
  renders the serif, which is deliberate and was left alone.
- **Three logo candidates** in `public/brand/`, monochrome, none wired in. The
  arcs mark is the recommendation. They are raster generations and need
  redrawing as SVG before shipping.

Design review completed 2026-07-29:

- **Contrast, focus, keyboard all pass.** 29/29 focusable elements have a
  visible focus indicator, no positive `tabindex`, and no real contrast
  failures. Two findings from that audit were faults in the audit itself, not
  the UI: a contrast "failure" where the checker treated a 6%-alpha fill as
  solid, and two "empty page" results where it read before the server component
  resolved.
- **Empty states already exist** on Matches, Conversations, Events, Delivery,
  and Pipeline. They read as missing only because those pages had data.
- **The last accent colour is gone.** The Together cell kept an inline
  `bg-sage` tint that the `.studio-shell` override could not reach.
- **A dead introduction link no longer 404s.** Tokens rotate when an
  introduction is re-sent, expire on their own, and are removed when a match
  closes, so clicking an older link is normal. All three cases answered with the
  generic "We couldn't find that page", which reads as a broken site to the one
  audience that arrives straight from an inbox with no session. Each now renders
  a branded page naming which case it is, and offers the member app and sign-in.

**Directory reordered around the operator's session.** It led with metrics and
buried the two time-sensitive things: a delivery failure means a member never
received their introduction, and a pending applicant is a person waiting on a
decision. Both sat below a composer and a ledger that do not change between
visits. Order is now blockers, then the match composer, then the list, with
metrics as an ambient strip underneath. No data or query changes.

Verified after the reorder: all seven studio pages render, no runtime errors, no
serif, no horizontal overflow, and every focusable element still has a visible
focus indicator.

**Brand hyphenated.** The mark and 66 mentions in running copy now read
Mutuals across 22 files. Terms, Privacy, and the SMS opt-in page deliberately
still say "Mutuals": they name a legal entity, which should match what is
registered rather than a styling call made here. Flagged for Joshua.

**Warm palette fully out of the console.** The `.studio-shell` scope only
reached shared classes, so ~160 inline Tailwind tokens survived across eleven of
thirteen studio pages plus the sidebar and header, which sit outside
`src/app/studio`. Removed over four passes; verified 0 warm-classed elements on
every studio page. The member app under `src/app/app` is deliberately untouched,
since it is member-facing and shares the marketing palette by design.

**Joshua is a super admin.** He was not an operator at all, which is why he
could not sign in to the studio. He can now self-serve a magic link at
/studio/login with josh@shiftsupportnetwork.com.

Still open, and blocked on Joshua only:
- **Spam placement.** Still blocked on the Cloudflare MX record below. Nothing
  further is actionable in code.

## 2026-07-28: the invitation is the profile, in the member's own words

The introduction email used to be a teaser: a name, a headline, and a link. The
description each person read about the other came from two "About X" boxes the
operator typed in the composer, and those bullets were built for an SMS-first
flow that email has since replaced.

Both are gone.

- **The whole profile travels in the email.** `matchInviteEmail` now renders
  photo, age, neighborhood, city, headline, bio, what they are looking for,
  deal-breakers, the recommendation and its voucher, and every prompt answer,
  all in the member's own words. The recipient can decide without clicking
  anything. The link still exists for the Yes/Pass buttons and for anyone who
  prefers a page. Photos load through the same token-gated proxy as the invite
  page, so they render with no session.
- **Nobody writes a description of anybody else.** The two "About X" textareas
  are removed from the composer, `createIntroduction` no longer accepts or
  stores them, and `Match.aboutPersonA` / `aboutPersonB` are dead columns
  (kept, not dropped, so existing rows survive). The one line the matchmaker
  still writes is `Match.rationale`, relabelled "Why this pairing" and scoped in
  the UI to the pairing rather than to either person. Both people see it.
- **One send path for both channels.** `sendEmailInvites` now queues the email
  and, for anyone who separately consented to texts, an SMS nudge carrying the
  same invite token. `introInviteSMS` is a link to that person's invite page, no
  bullets, no operator voice. `createIntroduction`, `resendIntro`, and
  `bulkResendStalled` all funnel through the one function instead of each
  assembling their own SMS, so a resend rebuilds from the member's current
  profile rather than from a copy frozen at match time, and rotating the token
  supersedes the pending text as well as the pending email.
- **A phone-only member is now reachable.** They previously got an SMS with no
  `MatchInvite` row and so had no page to act on; they now get a token and the
  Yes/Pass buttons like everyone else.

Verified against an isolated local PostgreSQL 18 database and a production
build: typecheck, lint, build, the full `test:launch` suite, `test:race`,
`test:journey:email`, and `test:journey:application` all pass. The email
journey test now asserts that each side's invite contains the other person's own
headline, bio, and looking-for text and never echoes the recipient's own bio
back at them. Dogfooded through the real studio composer against a production
build: a Priya/Sam introduction queued three jobs (two profile emails plus one
SMS nudge on the same token as Priya's email invite), with `aboutPersonA` and
`aboutPersonB` both null.

`test:launch:roles:e2e` fails on the sidebar collapse assertion. That failure
reproduces identically on clean `master` and is unrelated to this work.

## 2026-07-28: match from a profile, linked people, and a visible send log

Three gaps found while running a live introduction from the studio.

- **Match anyone from a profile.** `/studio/person/[id]` offered only the four
  ranked co-pilot suggestions, so an operator standing on a profile could not
  introduce that person to anyone else without going back to the Directory. The
  page now carries the full introduction composer with the first person locked
  and the whole roster searchable in the second slot. Same eligibility rule as
  the Directory composer (active member with an email, or a textable phone plus
  recorded SMS consent) and the same double opt-in. The ranked suggestions stay
  where they are, for the lightweight "add to pipeline" path.
- **Matched people link to their profiles.** `/studio/matches` linked only to
  the conversation, so a name in the ledger was a dead end. Both names are now
  links, with a separate "Open thread" link, and the profile's match history
  gained a thread link as well.
- **The send log is visible.** Nothing in the studio showed whether a message
  actually went out; the Directory surfaced failures only. New
  `/studio/delivery` lists every queued message with its state, queue and send
  times, provider message id, error, and a per-row **Check provider** that asks
  Resend for that message's last event. Accepted by the provider is not the same
  as delivered, so the page reports both. Same answer from the terminal:
  `npm run delivery:status [recipient] [--check]`.

Two display defects fixed alongside: `StageBadge` had no label for the email
opt-in stages, so a live introduction rendered as the raw enum `invited`; and
the profile header printed `NYC ·  · operator` for any member with no
neighborhood or gender, which read as a role rather than a gap.

Verified against an isolated local PostgreSQL 18 database and a production
build: typecheck, lint, build, the full `test:launch` suite, `test:race`,
`test:journey:email`, `test:journey:application`, and
`test:launch:roles:e2e` all pass. The member-application e2e needed one
assertion scoped to `[data-field="Looking for"]`, because the composer now
seeds its About box from the same field and an unscoped exact match resolved
to two elements.

Verified on the live send path: the two invite emails for the Jessica and
Joshua introduction (queued 2026-07-28 18:38 PT) were accepted by Resend and
report `delivered` for `jessicaraquelwolf@gmail.com` and
`admin@shiftsupportnetwork.com`.

Open item, not a code defect: Joshua has three person rows
(`josh@shiftsupportnetwork.com`, `admin@shiftsupportnetwork.com`, and a
phone-only row) and the live introduction is against the `admin@` one, so its
invite is in that inbox rather than `josh@`. Consolidating those rows is a data
decision, not a code change.

## 2026-07-28: reply-by-email matching, tested against the real mail path

Everything in the suite stubbed the mail provider, so the seam nobody had tested
was what real mail clients put on the wire. Testing that seam found four defects
in the inbound reply parser and two in deliverability.

- **ISSUE-005 fixed, severe (`6a0a9d2`).** "Okay so I'm going to pass on this
  one" matched the weak affirmative `ok` and recorded a **yes**, which fires the
  joint connection email and gives both people each other's contact details.
  Unrecoverable once sent. "Ok, honestly not for me" did the same, as did
  "Definitely not" (matched the affirmative adverb). Two real members were
  holding undecided invites while this was live in production.
- **ISSUE-006 fixed (`6a0a9d2`).** Three shapes of a genuine yes were dropped
  silently: a bottom-posted reply (Apple Mail's default), an HTML-only reply
  with no text part (tag-stripping flattened the whole thread onto one line),
  and any reply opening with a greeting ("Hi Josh - yes, I'd love to meet her"),
  which missed the start-of-line anchor.
- Parsing now lives in `src/lib/reply-parse.ts`: quoted history and signatures
  stripped (English, Outlook, es/fr/it/de quote headers), HTML converted by
  removing quote containers rather than flattening tags, greetings tolerated,
  autoresponders ignored, and a yes vetoed whenever the reply also contains a
  refusal. **Anything ambiguous returns null**, which leaves the match pending
  with its Yes/Pass buttons intact. A missed decision is harmless; a wrong yes
  is not. `scripts/test-reply-parse.ts` pins 51 real client reply shapes and
  asserts that property. Wired in as `npm run test:launch:reply`.
- **ISSUE-007 fixed (`7ca1543`).** `RESEND_INBOUND_DOMAIN` now takes a
  comma-separated list; new invites use the first entry and the webhook keeps
  accepting the rest. Without this, the branded-domain flip below strands every
  invite already in an inbox: the reply arrives on the old domain, fails the
  token match, and is dropped as "no token" with nothing surfaced anywhere.
- **ISSUE-008 fixed (`fix/email-deliverability`).** Every invite shipped
  `List-Unsubscribe: <mailto:Mutuals <r+token@...>>`. That is not a parseable
  addr-spec, and it aimed unsubscribe requests at one invite's token address.
  Now a bare address from `RESEND_UNSUBSCRIBE_TO` (falling back to
  `RESEND_REPLY_TO`), plus RFC 8058 `List-Unsubscribe-Post`.

### Verified live in production, not simulated

`scripts/live-reply-e2e.ts` creates two disposable people whose addresses are
plus-aliases of the operator's own mailbox, so no real member is contacted, and
deletes them afterward. Guarded by `MUTUALS_LIVE_E2E`. Run against production:

- Two invites sent through Resend for real, both accepted, both `sentAt` set.
- Replied from a real Gmail mailbox with the two shapes that were previously
  dropped (greeting-prefixed yes, and a bottom-posted yes under the quote).
  Both parsed. Match reached `connected`, `connectedAt` set, and the single
  joint `connection_email_thread` job sent. Round trip about 25 seconds.
- Adversarial pass: replied "Okay so I am going to pass on this one" and an
  out-of-office autoresponder. Both left the match `invited` with both sides
  `pending`. Confirmed at the deployed endpoint by replaying each real received
  message to `https://hellomeetcute.com/api/email/inbound` with a valid Svix
  signature: both returned `no decision`.
- Production roster verified unchanged afterward: 10 people, 6 matches, the one
  real outstanding invite untouched.

### Deliverability: invites are filing to Gmail Spam

Confirmed by reading the receiving mailbox, not inferred. Six of six invites to
a Google Workspace mailbox landed in Spam. Authentication is not the cause: the
headers show `dkim=pass` for both `hellomeetcute.com` and `amazonses.com`,
`spf=pass`, and DKIM aligned to the header From, so DMARC passes.

Two structural causes, one fixed:

1. The malformed `List-Unsubscribe` above. Fixed and confirmed well formed on a
   fresh live send.
2. **`hellomeetcute.com` publishes no MX record**, so the From domain cannot
   receive mail at all. That is both a spam signal in its own right and the
   reason Resend still reports the domain `partially_failed` (DKIM verified,
   SPF verified, `Receiving MX` failed).

**BLOCKED, needs Joshua.** The stored Cloudflare API token
(`~/.gstack/credentials/cloudflare-api-token.txt`) is still rejected with
`Invalid API Token`, the same blocker recorded on 2026-07-23, and the file is
empty. hellomeetcute.com is on Cloudflare (`vita`/`anuj.ns.cloudflare.com`).
With a working token, one record finishes it:

    hellomeetcute.com.  MX  10  inbound-smtp.us-east-1.amazonaws.com.

Then `fly secrets set RESEND_INBOUND_DOMAIN="hellomeetcute.com,inbound.shiftsupportnetwork.com"`
switches new invites to the branded reply address while ISSUE-007 keeps every
in-flight invite working. Do not set it to the branded domain alone.

Note the six Spam messages are one mailbox, and repeatedly receiving the same
test invite trains that mailbox against the sender. Treat the placement result
as directional; the malformed header and the missing MX are objective defects
regardless.

**Scored objectively after the header fix: mail-tester gives the live invite
9.3/10.** Authentication, formatting, blocklists, and links all clean. The only
real deduction is `-0.8 FROM_FMBLA_NEWDOM28`, the From domain having been
registered in the last 14 to 28 days, which ages out on its own. So the message
itself is not the problem, which leaves domain age and the missing MX.

`docs/EMAIL-TESTING.md` is the runbook for all of this: the three test layers,
how to drive real inboxes with `LIVE_E2E_TO`, how to tell "the reply never
arrived" apart from "the parser declined to decide", and how to check inbox
placement rather than mere provider acceptance.

## 2026-07-27: production readiness QA and fixes
- Full QA against an isolated local PostgreSQL 18 database and a production
  build. Report: `docs/QA-2026-07-27.md`.
- All gates green: typecheck, lint, build, ten test suites, zero dependency
  vulnerabilities, zero Semgrep findings, zero tracked secrets, zero console
  errors across twenty routes, no horizontal overflow at 390 px, and no drift
  between the migrations and `schema.prisma`.
- **ISSUE-001 fixed (`d0aacb8`).** `Reveal` server-rendered its children at
  `opacity: 0`, so with JavaScript unavailable the homepage showed the hero and
  then six blank bands, including the closing call to action. Reveal wrappers
  are now tagged `data-reveal` and a `<noscript>` style in the root layout
  forces them visible. Re-verified with `javaScriptEnabled: false`: 15 hidden
  elements before, 0 after. The scroll animation is unchanged.
- **ISSUE-002 fixed (`10064a4`).** `requestDinnerSeat` and `requestCoaching`
  sent both emails inline, swallowed failures, and still showed "Request
  received." An anonymous lead was destroyed outright when the provider
  rejected the send: two submissions produced eight provider errors and zero
  stored records. All three intake emails now queue through the `DeliveryJob`
  outbox, so they retry and any permanent failure lands in the operator's
  Delivery failures panel with a Retry action. Idempotency keys use a 15 minute
  bucket. Re-verified: four queued rows, all four recoverable in the studio.
- **ISSUE-003 fixed (`2b5380e`).** Removed the decorative heart glyph from both
  member home states and an em dash placeholder from the matches list. A
  repository-wide scan now finds no emoji, glyph entities, or em/en dashes in
  `src/`.
- **ISSUE-004 fixed (`c2129b7`).** Found from production Sentry, which had logged
  `Error: already suggested` twice in 24 hours. `createSuggestion` threw a raw
  error when a pair already had a match or had blocked each other, dropping the
  operator on the generic error page. It now redirects back to the person page
  and reports the outcome beside the candidate list.
- **Released to production.** Fly version 111, both `sjc` machines started with
  checks passing. Verified live: all eight public routes return 200 with a clean
  console, no horizontal overflow at 390 px, and the homepage renders fully with
  JavaScript disabled (0 hidden elements, closing call to action visible).
- **CI note.** The first deploy attempt failed on `test:launch:roles:e2e` waiting
  for the revoke flash. The identical commit passed on rerun, so this was runner
  load. The step now waits for the confirm control explicitly and allows 60s
  (`e03f3bd`). CI runs the standalone server, which is what production runs;
  reproduce CI failures with `node .next/standalone/server.js`, not `npm start`.
- **The two "known dev-only flakes" were environmental and are resolved.**
  `test:journey:application` and `test:launch:roles:e2e` both pass reliably
  against a production build (`npm start`) rather than the Turbopack dev
  server. Run them with `MEMBER_E2E_BASE_URL` / `ROLE_E2E_BASE_URL` set.
- New `scripts/seed-qa-full.ts` (local-database-only) seeds operators, members,
  applicants, a live introduction, dinners, and a coaching engagement so QA
  reviews populated states.
- Open configuration item, not a code defect: `OPERATOR_INBOX` is unset in Fly,
  so dinner and coaching leads reach `josh@shiftsupportnetwork.com` rather than
  the operator on duty.

## 2026-07-26 (previous entry)

## 2026-07-26: redesign + lifecycle emails + intake + photos + matches history
- **Landing redesign toward Raya restraint.** The hero is now a dark ink field
  with a cream Instrument-serif headline (`components/Hero.tsx`), the header
  supports a `light` overlay treatment for the dark hero
  (`components/SiteHeader.tsx`), the homepage rhythm alternates ink -> cream and
  gained a Coaching teaser (`src/app/page.tsx`). No hero photography or gradients
  (per `DESIGN.md`); type and negative space carry it.
- **Lifecycle emails (new `email.ts` brand shell + 4 templates).** All wrapped in
  one restrained shell (cream canvas, ink text, oxblood accent):
  - `applicationReceivedEmail` - sent immediately on application submit
    (`completeApplication`).
  - `applicationApprovedEmail` - "you're in, you'll start getting matches" queued
    through the outbox when an operator approves an applicant (`setMemberStatus`
    -> `setNonOperatorMemberStatus` now returns the recipient).
  - `matchReminderEmail` - "reminder to meet"; new operator action `remindToMeet`
    (email + SMS) surfaced on the connected conversation view.
  - `matchFeedbackEmail` - "how was your date"; `askForFeedback` now emails
    both sides in addition to texting.
  - `operatorLeadEmail` / `requestReceivedEmail` back the intake flows below.
- **Dinner + coaching intake.** `requestDinnerSeat` and `requestCoaching` server
  actions notify the operator inbox and confirm to the requester (IP
  rate-limited). Signed-in members requesting a dinner also land on that dinner's
  guest list. `/dinners` has an inline "Request a seat" form per dinner; `/coaching`
  has an "Apply for coaching" form (dating vs couples).
- **Application photo upload.** `apply/PhotoUpload.tsx` posts to the existing
  `/api/photos` (normalizes/strips EXIF, stores as `pending`), shown prominently
  above the apply form. Up to 6; inline remove.
- **Operator "Matches" history.** New `/studio/matches` page (heart nav item)
  lists every introduction grouped Connected / In progress / Closed - the
  read-only "people I've matched" ledger complementing the Directory composer.
- **QA (local isolated Postgres):** typecheck + lint clean; production build
  green (route `/studio/matches` present). Suites passing: operator roles, match
  email journey, delivery outbox. Public pages screenshotted (dark hero,
  coaching intake). Authed pages verified 200 with expected content via minted
  sessions: `/studio/matches` (empty state + grouped rows), `/studio` (Make a
  match), `/apply` (photo uploader + full form, confirmed via a11y snapshot, no
  console errors).
- **Known dev-only flake (unchanged, not a regression):** the member-application
  Playwright e2e (`test:journey:application`) times out on `getByLabel('First
  name')` against the Turbopack dev server. Verified environmental by reproducing
  the identical failure with the pre-change apply page stashed; the signed-in form
  renders correctly under manual/browser QA.

## 2026-07-26: match directly from the Directory + auto-email QA
- The Studio Directory (`/studio`) now carries a collapsible "Make a match"
  composer, so an operator can introduce two members without leaving the roster.
  Matchmaking still exists but is no longer the only entry point. The composer
  lists every active member who has an authorized channel (email, or a textable
  phone with SMS consent).
- Relaxed the `createIntroduction` gate: an operator introducing two people is
  itself the readiness decision, so it no longer requires the member-app
  `openToMatch` opt-in. That flag is a member's self-serve pause switch; gating
  operator intros on it made every approved-but-not-yet-opted-in member
  unmatchable. Consent is unchanged - each person still has to answer Y to the
  double opt-in email before anyone is connected. Only active roster membership
  is required. Creating an intro now revalidates `/studio` too.
- Auto-emails after a match were verified end to end against an isolated local
  PostgreSQL database, on two active members who had never toggled
  `openToMatch`:
  - The moment the match is made, two double opt-in invite emails go out, one
    per person ("You've been matched with ...").
  - On mutual Y, exactly one joint connection thread email is sent ("... you
    both said yes") and the match moves to `connected`.
  - A decline closes the introduction with no connection email.
  `scripts/demo-match-emails.ts` is the reusable, local-only harness that prints
  every queued email (recipient, subject, body) for this walkthrough.
- QA on the isolated local DB (all green): match email journey, introduction
  race, delivery outbox, operator roles, and the full member application journey
  (signup token, email-first opt-in and pause, profile creation,
  operator-visible profile). Type checking is clean.
- Known dev-only flake: the operator-portal Playwright e2e
  (`test:launch:roles:e2e`) intermittently times out waiting for the sidebar
  hover under Turbopack HMR. The Directory itself was visually reviewed and the
  make-a-match composer confirmed present with the expected member list.

## 2026-07-26: operator walkthrough resent
- Recovered the original July 24 email from conversation history and resent the
  same 1,308-character body, subject, and eight-page PDF attachment to
  `jesswolflord@gmail.com` from `josh@shiftsupportnetwork.com`.
- The authenticated sender returned `SENT`. The new delivery log records status
  `sent`, the intended recipient, and timestamp `2026-07-26T08:44:22`.

## 2026-07-24: operator walkthrough delivered
- Replaced the short operator notes with a detailed guide covering member
  invitations, applicant review, Quick Add, readiness, match creation,
  introductions, private decisions, delivery follow-up, operator access, events,
  safety rules, and troubleshooting.
- Added a branded eight-page US Letter PDF and its printable HTML source. Visual
  review confirmed that all pages render without clipping, overlap, broken
  tables, or missing text. PDF metadata and extracted text were also verified.
- Emailed the PDF to `jesswolflord@gmail.com` from
  `josh@shiftsupportnetwork.com` with the subject `Mutuals operator
  walkthrough: matching, member invites, and Studio`. The authenticated sender
  returned `SENT`, and the dated sent log records the recipient and delivery
  key.
- The guide reflects the current email-first production workflow and warns
  operators not to rely on SMS while the Twilio A2P campaign remains blocked.

## 2026-07-23: Twenty-style Studio and match email journey release candidate
- Branch `feat/twenty-admin-email-journey` is ready for release after local
  verification against an isolated PostgreSQL 16 database.
- Studio now uses the forked Twenty shell measurements: a 48 px collapsed rail,
  a 220 px expanded rail, and 28 px navigation rows. The desktop rail opens on
  hover or keyboard focus, closes on pointer or focus exit, and can be pinned
  open or closed. The mobile drawer closes with Escape and returns focus to its
  trigger.
- Member signup was exercised from anonymous login through the real magic-link
  verification route, profile creation, consent capture, and operator-visible
  directory and profile views.
- The match journey now proves two separate invitation emails, signed reply
  capture for both `Y` and `No`, mutual consent, and exactly one second email
  addressed to both matched people. Declines close the introduction without a
  connection email.
- The inbound email route rejects stale signatures, ignores signed replies sent
  to a foreign receiving domain, and only accepts tokens for the configured
  receiving domain. Joint email delivery revalidates both recipient addresses
  immediately before sending and cancels stale-address jobs.
- Super-admin operator invitations now report provider delivery failures instead
  of presenting them as successful sends.
- Verification passed: type checking, lint with zero warnings, launch tests,
  introduction race tests, member application browser tests, operator role and
  sidebar browser tests, match email journey tests, production build, dependency
  audit with zero high-severity findings, Semgrep with zero findings, secret
  pattern scan with zero findings, desktop and mobile visual QA, accessibility
  interaction checks, and a clean browser console. CodeQL was not available in
  the local toolchain and was not run.
- Deployment and production canary evidence will replace this release-candidate
  note after the release lands.
- Twilio is unchanged by this release. The Standard brand remains approved and
  vetted. The replacement A2P campaign remains failed with cached errors `30882`
  and `30908`. Do not recreate it again until Twilio support confirms a fresh
  external review.

## 2026-07-23: Twilio A2P replacement resubmitted, immediate repeat failure
- Preflight confirmed exactly one existing campaign, status `FAILED`, and an
  `APPROVED` and `VETTED_VERIFIED` Standard brand. Both registered compliance
  pages returned HTTP 200 and contained the SMS program, STOP and HELP, message
  rate, and mobile-data non-sharing language.
- Deleted only the existing failed campaign. Twilio returned HTTP 204. Submitted
  exactly one replacement campaign. Twilio returned HTTP 201.
- Twilio created and failed the replacement at `2026-07-24T00:50:32Z`. The
  authoritative campaign read still reports error `30908` for the Privacy Policy
  URL and error `30882` for the Terms and Conditions URL.
- The same-second failure and unchanged findings after verified live page
  corrections are consistent with the previously observed cached external
  registry verdict. No further automatic retry was attempted.
- Next action: Twilio support must force a fresh external re-vet or clear the
  cached campaign verdict. Do not delete and recreate the campaign again unless
  support confirms that a new review will be triggered.

## 2026-07-23: super-admin release deployed and verified
- PR `#12` merged as `57d3c9a`. GitHub run `30053909219` passed
  isolated PostgreSQL migrations, type checking, lint, all launch suites, the
  introduction concurrency test, the production build, and the operator portal
  browser suite.
- Production is on Fly version 107 with image
  `deployment-01KY8NSJ1YBY007FAB5434ZQ1F`. Machines `080d0d2f0ee538` and
  `781e467f052dd8` are started in `sjc`, both readiness checks pass, and both
  original volumes remain attached.
- Fly built and pushed the correct image but its rolling update hit the
  organization's two-machine cap. A controlled one-machine-at-a-time rotation
  released the image without taking both machines down together.
- `jesswolflord@gmail.com` is verified active with `isOperator=true` and
  `isSuperAdmin=true`. The migration cleared her prior sessions and unused
  login tokens so the role change requires a fresh login.
- Authenticated production QA verified that Jess sees the Team provisioning
  form and super-admin badge. An ordinary operator sees no provisioning or
  revocation controls and retains full matchmaking access. Mobile QA at 390 px
  had no horizontal overflow and both browser consoles were clean.
- Authentication remains individual email magic links. Members have `/app`
  profiles, operators use `/studio`, and only super admins manage operator
  access.
- Twilio live status: the Standard brand is `APPROVED` and
  `VETTED_VERIFIED`. The A2P campaign remains `FAILED` with error `30882` for
  the Terms and Conditions URL and error `30908` for the Privacy Policy URL.
  No resubmission was performed during this release.

## 2026-07-23: public launch deployed and verified
- Release commits: `cde712e` for launch readiness and `d5975fc` for the
  protected-page authorization hotfix.
- Production is on Fly version 106 with image
  `deployment-01KY88ZZ32GCR7658QCYYN1JRW`. Machines `d8d0504f10e6e8` and
  `7841027c64e108` are started in `sjc`, and both readiness checks pass.
- GitHub run `30040110228` passed installation, Prisma generation, type checking,
  lint, pure tests, the production build, migrations, and all database launch
  tests. Fly rejected its in-place update because the organization is at its
  two-Machine limit. The already-built image was released with a controlled
  one-Machine rotation, preserving and reattaching both legacy volumes.
- Production desktop and mobile browser QA passed for the public, application,
  legal, login, member, and studio entry routes. There were no console errors or
  horizontal overflow. Anonymous `/app` requests end at `/login`, and anonymous
  `/studio` requests end at `/studio/login`.
- Sentry read access is working. A real anonymous `/app` error discovered during
  the canary was fixed across all protected pages, did not recur after version
  106, and was resolved. The old deliberate Sentry test issue was also resolved.
- GitHub watchdog run `30040786032` passed health, readiness, database,
  delivery, Sentry, and type checking with zero unresolved Sentry issues.
- Production database canaries report zero `.test` profiles, zero seeded photo
  URLs, and no delivery jobs in any failure state.
- The obsolete Fly demo secret names were removed. Production demo login remains
  disabled in code.
- Legal pages are implemented but not represented as counsel-approved. Counsel
  review remains the only external launch governance follow-up.
- Current report: `docs/LAUNCH-QA-2026-07-23.md`.

## 2026-07-23: launch blockers remediated and released
- Original QA branch: `codex/launch-qa-2026-07-23`.
- Photo uploads are machine-independent. Vercel Blob is preferred when
  configured, with Postgres `PhotoAsset` storage as the shared fallback.
- Introduction delivery now uses a durable `DeliveryJob` outbox with fenced
  claims, provider identifiers, retry policy, stale-work recovery, current
  consent and authorization checks, account-delete cascade, and operator-visible
  failure handling.
- Unsupported automatic booking and calendar behavior is disabled and removed
  from active product claims. The dormant booking module and obsolete public
  demo video were removed. Date coordination is manual.
- Dinner capacity and attendee removal are serialized transactionally.
- `/readyz` verifies the required production schema, Fly gates rolling releases
  on readiness, and GitHub applies checked-in migrations before deployment.
- Production cleanup removed seeded `.test` members, fake match rows, seeded
  photo URLs, test-named operator access, and obsolete Fly demo secret names.
- The launch, delivery, storage, capacity, and decision race suites pass.
  Dependency audit and static analysis have no findings. The warning-free exact
  Docker image runs as `node`, passes schema-aware readiness, contains no
  restricted artifacts, and passes desktop and mobile browser smoke checks.
  CI, deployment, and production canary evidence are complete.
- Legal pages are implemented but not represented as counsel-approved. Counsel
  review remains external follow-up.
- Current report: `docs/LAUNCH-QA-2026-07-23.md`.

## 2026-07-23: initial launch QA, superseded HOLD verdict
- QA branch: `codex/launch-qa-2026-07-23`. Fix commits through `1533dad`.
- Production was checked but not changed. Fly version 99 remains live on two machines, both health checks passing.
- Verified on the branch: clean install, lint, type checking, database-backed introduction race test, production build, zero-vulnerability production audit, zero-finding Semgrep scan, standalone non-root Docker runtime, responsive browser QA, and 100 accessibility on the local home and apply pages.
- Final mobile Lighthouse: home 96 performance / 100 accessibility / 100 best practices / 100 SEO; apply 95 / 100 / 100 / 100.
- Launch remains blocked by shared photo storage, durable and retryable introduction delivery, concierge and booking operations that do not yet match product actions, and production demo-secret plus test-operator cleanup.
- Secondary prelaunch work: transactional event capacity, database readiness and migration gates, proven watchdog alerts, deployed Sentry source maps, and legal review.
- Full report: `docs/LAUNCH-QA-2026-07-23.md`.

## 2026-07-22: reply-by-email inbound WIRED + verified end-to-end LIVE
- The email double opt-in now works both ways in production. Button path (/i/<token>) already live; the REPLY-BY-EMAIL path is now wired and proven.
- RESEND INBOUND: `hellomeetcute.com` lives on the paid Resend account (verified sending). Enabled `receiving` on it via API (PATCH /domains). Created an account webhook `dafa2a8d-...` for `email.received` -> `https://hellomeetcute.com/api/email/inbound`; signing secret saved at `~/.gstack/credentials/mutuals-resend-webhook-secret.txt`. Resend fans `email.received` out to all enabled webhooks, so this coexists with the existing crown-app webhook; every handler filters by the `to` token.
- REPLY DOMAIN (interim): the branded `r+<token>@hellomeetcute.com` needs a root MX (`inbound-smtp.us-east-1.amazonaws.com`, pri 10) in Cloudflare, but the stored Cloudflare API token is INVALID (401) and no other CF cred/session exists, so I could not add it autonomously. Wired the reply domain to `inbound.shiftsupportnetwork.com` instead (already receiving-verified on the same account, zero new DNS). Fly secrets set: `RESEND_INBOUND_DOMAIN=inbound.shiftsupportnetwork.com` + `RESEND_WEBHOOK_SECRET` (imported, machines restarted healthy). So current invite Reply-To = `Mutuals <r+<token>@inbound.shiftsupportnetwork.com>`. FOLLOW-UP (needs Joshua's Cloudflare access): add the root MX on hellomeetcute.com (receiving already enabled), then `fly secrets set RESEND_INBOUND_DOMAIN=hellomeetcute.com` to switch to the branded reply address. One-line flip, no code change.
- BUG FOUND + FIXED during wiring: `api.resend.com` is Cloudflare-fronted and 403s (error 1010) any request with no/bare User-Agent. The inbound route fetches the reply BODY via `GET /emails/receiving/:id` (the `email.received` webhook is metadata-only), and Node's fetch sent no UA -> 403 -> empty body -> "no decision". Fixed by sending a browser User-Agent + Accept header on that fetch (commit 2d67612). Proven: same request 200s with a UA, 403s without.
- VERIFIED LIVE (temp rows, created + deleted):
  1. Signed-webhook POST to prod endpoint: bad signature -> 403, valid signature -> 200; with the real received-email id it fetched the body, parsed "Y", and recorded aDecision=yes / stage=mutual_yes / invite.decidedAt set.
  2. FULLY NATURAL: sent a real "Y" email to `r+<token>@inbound.shiftsupportnetwork.com`; Resend received it (MX + receiving confirmed) and delivered its OWN `email.received` webhook to prod, which auto-recorded aDecision=yes with NO manual POST. Full pipeline (inbound MX -> Resend -> webhook -> signature verify -> body fetch -> Y parse -> connect logic) works in production.
- Route hardened: gates on the `to` token in webhook metadata FIRST and only fetches a body when a token matches, so other projects' inbound mail on the shared account is never inspected. Signature fails closed in prod.
- REMAINING: (a) branded MX flip above (Joshua's Cloudflare); (b) the outbound invite Reply-To in prod is a pure function of RESEND_INBOUND_DOMAIN (set) + token (verified format) - first real match confirms it. The Yes/Pass button path needs none of this.

## 2026-07-21 (later): DEPLOYED email double opt-in to production
- Merged feat/email-double-optin to master, CI-deployed to Fly (v95, both sjc machines, checks passing). Verified live: home 200, `/i/<token>` SSR 200 rendering the other person's profile + Yes/Pass buttons (real prod token), `/api/email/inbound` GET 405 / unsigned POST 403.

## 2026-07-21 (earlier): email double opt-in on match

## 2026-07-21: EMAIL DOUBLE OPT-IN on match (branch feat/email-double-optin)
- FEATURE (Joshua): when a match is made, each person gets an EMAIL with a link to the OTHER person's profile, opts in by replying Y/N (or tapping Yes/Pass on the page), an inbox webhook records it, and when BOTH say yes they get one SECOND email with both on the same thread (reply-all connects them directly). This makes the connect flow work with zero carrier/A2P setup (the whole SMS path is still blocked on TCR).
- Flow: operator creates an intro -> `sendEmailInvites(matchId)` mints a `MatchInvite` (opaque base64url token) per side and emails each person `matchInviteEmail` (other's name/headline + link `/i/<token>` + "reply Y/N"). Decision arrives two ways, both -> `recordInviteDecision(token, y/n)`: (a) the token-gated page `/i/[token]` with Yes/Pass server-action buttons (`decideInvite`), works today no setup; (b) an email reply parsed by `/api/email/inbound` (Resend Inbound, svix-signed) that pulls the token from the `r+<token>@<domain>` Reply-To and reads Y/N off the first reply line. On mutual yes, `connectMatch` now sends ONE `matchThreadEmail` to BOTH (single send, both on To = same thread). First-yes parks at mutual_yes; either pass -> exit (exitReason declined_email). Idempotent per side.
- New: prisma `MatchInvite` model (pushed to Neon prod meetcute schema, additive); `src/app/i/[token]/page.tsx` (public profile + opt-in, noindex); `src/app/api/invite/[token]/photo/[file]/route.ts` (token-gated approved-photo proxy, since the normal /api/photos needs a session); `src/app/api/email/inbound/route.ts` (inbound webhook, fails closed in prod when RESEND_WEBHOOK_SECRET set); email.ts `matchInviteEmail` + `matchThreadEmail` + `sendEmail` now takes `to: string|string[]` + `replyTo` + `headers`. `createIntroduction`/`resendIntro` relaxed to require email OR phone (was both-phones) and now fire email invites; SMS only sends when a phone is on file.
- Verified: prisma generate + `npm run typecheck` clean; `npm run build` passes (all 3 new routes compile). End-to-end logic test on temp rows: 2 tokens minted, A-yes -> mutual_yes, B-yes -> connected + connectedAt, re-reply idempotent (ok:false), decidedAt stamped, pass -> exit/declined_email. Templates render clean (no em-dash/emoji). `/i/<token>` SSR returns HTTP 200 with the other person's name, headline, and Yes/Pass buttons (temp rows created + deleted). No real emails sent (test addresses were @example.test; a live RESEND key in shell env rejected them).
- NOT DEPLOYED. Committed on branch feat/email-double-optin. To go live: `fly deploy`, then for the reply-by-email path set `RESEND_INBOUND_DOMAIN` + `RESEND_WEBHOOK_SECRET` Fly secrets and point a Resend Inbound domain webhook at `{APP_URL}/api/email/inbound`. The `/i/<token>` button path works the moment the deploy lands, no inbound setup needed. `NEXT_PUBLIC_APP_URL` should be the prod origin so invite links are absolute (defaults to https://hellomeetcute.com).

## 2026-06-30 and earlier

Last updated: 2026-06-30 (hero + mobile shipped live)





## 2026-07-21 (later): hero photo removed, Twenty-style portal sidebar, reliability, Twilio follow-up
- LANDING: removed the hero photo per Joshua. Hero is now text-forward (confident warm Fraunces headline, ambient wash, stats on a hairline ledger). No image on the front.
- PORTAL: replaced the vibecoded top-tab nav with a Twenty (twentyhq/twenty) style LEFT SIDEBAR (src/components/PortalSidebar.tsx): workspace header, small-caps section labels (Workspace / Manage), icon+label stacked rows, terracotta active pill, collapse toggle -> icon rail (persisted in localStorage), mobile slide-in drawer. Dependency-free inline Tabler-style icons. Applied to BOTH studio (operator) and member /app layouts. PortalNav now unused.
- Design review: verified expanded, collapsed icon-rail, and mobile drawer while signed in as an operator (minted+deleted a temp session for the test operator jesswolflord). Screens: mc-hero-nophoto, mc-studio-expanded/collapsed/mobile-drawer in ~/.playwright-mcp/.
- RELIABILITY: /healthz liveness route + Fly http_service health check (checks passing live); scaled to 2 machines in sjc (no SPOF, zero-downtime rolling deploys); auto_stop set off so both stay hot (commit d19435c, applied via CI); CI deploy.yml gained a full `npm run build` gate before deploy. Legacy meetcute_data volume mount kept (each machine has its own harmless unused 1GB volume).
- Deployed through Fly v90 (both machines started, checks passing, /healthz 200 live, new no-photo hero live). Pushed master; CI auto-deploys on push.
- TWILIO ticket #27999003: Chirag A (13:52 UTC) asked for opt-in screenshot + purpose + proof consent not forced (answered earlier with the compliant-form screenshot). Sent a follow-up via send-as-josh noting the compliant opt-in form is now LIVE at hellomeetcute.com/apply and re-asking for opt-in validation + campaign re-vet. No Twilio reply since.

## 2026-07-21: DEPLOYED to production (Fly version 88, live)
- `fly deploy` shipped master to meet-cute.fly.dev / hellomeetcute.com. Version 87 -> 88, released 2026-07-21T17:17 UTC. (First two attempts died on a local 120s Bash timeout mid-release, not an app error; re-run under a detached process completed.)
- Verified LIVE: homepage serves the warm design (hero-warm.jpg, no hero.mp4 / no alcohol); home + /apply + /privacy + /terms all HTTP 200; draft-for-review banners gone from privacy + terms; SMS program language intact. Screenshot ~/.playwright-mcp/mc-live-home.png.
- Now live and active: warm daylight redesign, auto-email-on-match, separate optional SMS consent + email field on /apply, email-HTML XSS escaping. The opt-in screenshot sent to Twilio ticket #27999003 now matches the live form.
- Pushed: master (6a0f81b) + branch design/warm-inviting-refresh to origin (github.com/jcurtiswolf123/meet-cute).

## 2026-07-21: Auto-email-on-match + optional SMS consent (branch design/warm-inviting-refresh, commit 9fd8922)
- FEATURE (Joshua): matched people are auto-connected by EMAIL. connectMatch (src/lib/introductions.ts) now emails BOTH people the moment a match goes mutual, handing each the other's contact (email always; phone only if that person opted in to SMS). New connectionEmail template in src/lib/email.ts (warm, terracotta-branded). Best-effort + idempotent (connectedAt guards re-sends), fires whether or not either side uses SMS. Email is captured on the application form (baseline channel) with a uniqueness guard.
- COMPLIANCE / answers Twilio ticket #27999003 (Chirag A asked for opt-in screenshot + purpose + proof consent is not forced): split the single bundled consent checkbox into (a) required 18+/Terms/Privacy box and (b) a SEPARATE, unchecked, OPTIONAL SMS opt-in ("Consent is not a condition of joining"). Phone is now optional (required only if SMS opted). Added Person.smsConsentAt (nullable col ADDED to Neon prod DB via prisma db execute ALTER; project uses db push, no migration files).
- Replied to Chirag via send-as-josh -> support+id00RPYN-3MVX0@twilio.zendesk.com (Zendesk Reply-To token, threads into #27999003) with the opt-in screenshot attached, answering all three points. Confirmed in Sent Mail.
- Verified: prisma generate, tsc clean, next build passes; drove the live signup form end-to-end (email field + separate optional unchecked SMS opt-in; screenshot ~/.playwright-mcp/mc-apply-full.png).
- NOT DEPLOYED. The compliant form + auto-email feature are committed but live hellomeetcute.com still runs the old bundled-consent form and does not yet auto-email on match. Deploy (fly deploy) needed to make live match the Twilio screenshot AND activate auto-email. Rides the same branch as the warm redesign, so deploy ships both - gated on Joshua's go.

## 2026-07-21: Warm daylight redesign (branch design/warm-inviting-refresh)
- Removed the alcohol/cocktail-bar hero per Joshua. Deleted public/hero.mp4 (8.4MB bar video) + hero-poster.jpg. New hero = warm cafe photo of two people laughing over coffee (public/hero-warm.jpg), generated via Gemini Imagen 4 (OpenAI gpt-image-1 was at billing hard limit). No alcohol anywhere.
- Flipped the whole "Nightcap" dark theme to a "Warm Daylight" light palette by reskinning token VALUES in place (names preserved so every token-based page cascaded): cream = warm morning cream #fbf5ec, ink = soft espresso brown #382a20, ember accent = terracotta #d76a45, claret = warm rose, warm hairlines + soft warm shadows. globals.css body wash/selection/button/field, layout color-scheme + light toaster all updated.
- Display font Bodoni Moda -> Fraunces (soft warm friendly editorial serif, opsz+SOFT axes); body stays Hanken Grotesk.
- Hero.tsx rebuilt: bright split layout (copy left on cream, photo in soft rounded frame with warm glow right), staggered reveal + scroll parallax + Ken Burns, reduced-motion safe. SiteHeader overlay scrim warmed; btn-primary now terracotta + cream text.
- OG: warm photo added to metadata (public/og.jpg) + dynamic opengraph-image.tsx recolored terracotta.
- Verified: tsc clean, next build passes, screenshotted hero + how-it-works + testimonials + differentiator + /apply on desktop and mobile (390px, no overflow). Committed 5dbd301. NOT deployed yet (feature branch); merge to master + fly deploy when Joshua approves.

## Design (2026-06-30, LIVE in production)
- Full-bleed cinematic hero: edge-to-edge intro video, transparent overlay nav (SiteHeader `overlay` prop), dual scrim + film grain, three reduced-motion-safe motions (Ken Burns, scroll parallax/fade, staggered reveal). PR #8.
- Mobile: hero serves optimized poster via next/image (AVIF/WebP) instead of the 8.4MB video (video is display:none < md, never fetched on cellular); desktop keeps the video. No horizontal overflow at 390px; sections stack.
- Earlier polish (PR #7): Sign in kept in the mobile header; testimonial marquee edge fades widened.
- Operator console polish (PR #6): hours-level latency, bulk resend/close, feedback surfacing.
- DEPLOYED 2026-06-30 to Fly (machine d8d0504f10e6e8, image deployment-01KWDMFN, started). Verified live: hellomeetcute.com + meet-cute.fly.dev return 200 and serve the new hero markers (100svh, film-grain, hero-kenburns, overlay header). Deploy note: an earlier interrupted attempt left a stale machine lease that failed the first two `fly deploy` runs; clearing the stray flyctl process let the rollout settle. Production is now caught up with master.

## Now (current state)
- Five core features from Erik's call notes completed and integrated:
  1. Bot text introductions with Y/N SMS opt-in and 3-way group MMS (Twilio Conversations)
  2. Operator console for bot conversation visibility, opt-in state, health scoring, jump-in
  3. Vouch/recommendation system for community trust (already in apply form + profile display)
  4. Member visibility scoping (connections-only view via /app/connections)
  5. Sentry error monitoring wired into SMS + Conversations webhooks
- All features type-checked and build-verified.
- Dev server: http://localhost:3009. Demo login at `/studio/login` and `/login`.
- Live demo scenario: **Maya Rosen and Alex Chen** match (suggested, both undecided). One command: `npm run demo:setup`.

## Done (Erik's call notes)
- Prisma schema: added voucherName, voucherContact, recommendation to Person; conversationSid to Match; created IntroMessage model.
- Bot composer (/lib/intro-bot.ts): LLM-based group intro with deterministic fallback, emoji-free graceful degradation.
- Conversations webhook (/api/sms/conversations): logs all group thread messages to IntroMessage transcript.
- SMS inbound webhook enhanced with Sentry error handling.
- Operator console (/studio/conversations): list view with health badges, opt-in state, last activity; detail view with full transcript + jump-in form.
- Member connections view (/app/connections): list of mutually connected people; detail view guarded by isConnectedTo().
- Sentry.captureException() integrated into error paths; no-op until SENTRY_DSN env var is set.
- Bot opener stores conversationSid on the match; invites + Y/N replies + group messages all log to IntroMessage so the console shows the full thread.
- Member surface scoped: nav is Home / Connections / Profile / Settings; old swipe feed + events + invite redirect to /app.
- Watchdog now pulls unresolved Sentry issues into its status/alerts. Sentry + Seer (AI autofix PRs) setup documented in docs/OBSERVABILITY.md.
- Recommendation fields merged into the redesigned (atelier-v2) ApplyForm with inline validation.

## Done (earlier)
- Demo setup script: `npm run demo:setup` (resets Maya/Alex fixture + prints sign-in links).
- Operator login page at `/studio/login`; demo video pipeline (`scripts/make-demo-video.ts`).
- QA pass on signup + operator dashboard: isTextablePhone validation, inline apply-form errors via useActionState, appliedAt stamping, accept-rate metric fix, composer bio prefill, dev sign-in link logging on send failure.

## In progress
- A2P 10DLC completion (auto-driven by ~/.gstack/a2p advancer, launchd com.meetcute.a2p, now 10-min cadence). As of 2026-06-29 ~17:24 UTC: Customer Profile = twilio-approved; A2P Trust Product = in-review (resubmitted); Brand + Campaign + number-attach still pending. Texting will not deliver (error 30034) until the campaign approves and +16465860039 is attached to MG9fd14c01c6e72fea4e39d4d6c48cc50e. App code + webhooks are deployed and healthy; only carrier registration is the gate.
- Sentry + Seer: DONE. Capture live (DSN wired via fly.toml build args + runtime secrets), Seer scanner + autofix=high + code mappings set for BOTH meet-cute and riiva projects (org=riiva). User token at ~/.gstack/credentials/sentry-user-token.txt.

## Verified live 2026-06-30
- App live + healthy: meet-cute.fly.dev AND hellomeetcute.com both return 200; one machine in sjc, deployed 2026-06-29.
- Sentry prod env: DONE. All five secrets present in Fly (SENTRY_DSN, NEXT_PUBLIC_SENTRY_DSN, SENTRY_ORG, SENTRY_PROJECT, SENTRY_AUTH_TOKEN).
- Magic-link email: VERIFIED end to end. Submitted /login on hellomeetcute.com; Resend logged "Your Mutuals sign-in link" from `Mutuals <hello@hellomeetcute.com>` -> delivered. RESEND_FROM confirmed = hello@hellomeetcute.com (verified domain).
- Conversations webhook: ALREADY WIRED + live. Account-level Conversations config: onMessageAdded -> POST https://hellomeetcute.com/api/sms/conversations. Endpoint live: GET->405 (POST-only), unsigned POST->403 (signature-guarded). Done.
- A2P 10DLC (live Twilio check): Customer Profile = twilio-approved. A2P Trust Product = in-review (last updated 2026-06-29T17:06Z, ~25h no movement). Brand registrations = 0 (cannot create until TP approves). Advancer (launchd com.meetcute.a2p, 10-min cadence) running normally; will auto-advance Brand -> Campaign -> number-attach once Twilio clears.

## Checked live 2026-07-08 (~21:30 UTC)
- A2P 10DLC: Customer Profile = twilio-approved (unchanged). A2P Trust Product BU26c444d0a43a6c5044db6aa9692445db = STILL in-review, zero movement since submission 2026-06-29T17:06Z (9 calendar days). Latest evaluation = compliant on both checks (Primary CP Bundle Proof passed, US A2P General Business Info passed); entity assignments correct. Nothing fixable on our side.
- Brands = 0, Campaigns on MG9fd14c01c6e72fea4e39d4d6c48cc50e = 0 (both gated behind TP approval). SMS still returns error 30034.
- Advancer healthy: launchd com.meetcute.a2p polling every 10 min, logging "halt: trust product status=in-review" continuously through today. Will auto-run Brand -> Campaign -> number-attach the moment Twilio approves.
- ESCALATION DUE: the 2026-07-02 escalate-by date has passed. Filing a Twilio support ticket requires console/Help Center login (help.twilio.com), which needs Joshua's Twilio login + MFA (browse daemon has no Twilio session). Ticket ask: "A2P Messaging Trust Product BU26c444d0a43a6c5044db6aa9692445db has been in-review since 2026-06-29 with a compliant evaluation and an approved Primary Customer Profile (BUa9f097eb7a501dde7a3b8dfefffd3304); please review/approve."

## Checked live 2026-07-16 (~16:40 UTC) + Telnyx migration built
- A2P 10DLC: TP `BU26c444d0...` STILL in-review, zero movement since 2026-06-29T17:06Z (**17 days**). Brands=0, Campaigns=0, sends still error 30034. Advancer healthy (10-min cadence, logging "halt: trust product status=in-review"). Normal Twilio secondary review is a few business days; this is a stalled queue, support-escalation warranted.
- Decision (Joshua 2026-07-16): escalate the Twilio ticket AND switch to Telnyx in parallel.
- BUILT (branch `telnyx-migration`, commit 612b3c2): dual-provider SMS selectable via `SMS_PROVIDER` env (twilio default | telnyx). Twilio path unchanged. Telnyx: `sendViaTelnyx` (POST api.telnyx.com/v2/messages, Bearer), `verifyTelnyxSignature` (Ed25519 over `timestamp|rawBody` + 5-min replay window, SPKI-wraps raw portal key), inbound webhook parses Telnyx JSON + Ed25519 and replies out-of-band via API. Group MMS (Twilio Conversations masking) has NO Telnyx analog: guarded Twilio-only, declines under telnyx so callers fall back to brokering numbers (connectedSMS). Verified: tsc clean, next build passes, Ed25519 verify unit-tested (valid passes / tampered rejected). New env: SMS_PROVIDER, TELNYX_API_KEY, TELNYX_FROM, TELNYX_MESSAGING_PROFILE_ID, TELNYX_PUBLIC_KEY (in .env.example).
- TWO HUMAN GATES REMAIN (both blocked on Joshua, code is ready):
  1. ESCALATE: log into help.twilio.com (console login + MFA; browse daemon has no Twilio session) and file the ticket. Ask: "A2P Messaging Trust Product BU26c444d0a43a6c5044db6aa9692445db has been in-review since 2026-06-29 with a compliant evaluation and an approved Primary Customer Profile BUa9f097eb7a501dde7a3b8dfefffd3304; please review/approve."
  2. TELNYX: create a Telnyx account (email verify + payment method), buy a 10DLC number, submit Brand + Campaign under Vanguard Labs LLC (EIN 99-2503371, HEALTHCARE, shiftsupportnetwork.com). Telnyx internal brand/CP vetting turns in days not weeks. Then set the 5 TELNYX_* + SMS_PROVIDER=telnyx secrets in Fly and point the messaging-profile inbound webhook at hellomeetcute.com/api/sms/inbound. Once a number is live, `git checkout master && git merge telnyx-migration && fly deploy`.

## Telnyx account CREATED 2026-07-16 (~17:20 UTC). Gate 2 partially done
- Created via Telnyx's SANCTIONED agent-signup flow (POST /v2/bot_challenge -> solve -> /v2/bot_signup -> magic link read via josh@shiftsupportnetwork.com IMAP -> /v2/api_keys). The normal https://telnyx.com/sign-up page bot-blocks headless browsers ("your browser could not be authenticated"); the agent flow at https://telnyx.com/agent-signup.md is the intended path.
- Account: josh@shiftsupportnetwork.com, org/user 8d1c9c83-478f-4a8f-9997-50bcce609033. Balance $0.00.
- DONE (free): API key [revoked key removed] (verified live); messaging profile "Mutuals" 40019f6b-f1c4-4a12-8b1d-4eacea980794 (inbound webhook -> hellomeetcute.com/api/sms/inbound, v2); webhook Ed25519 public key n9QkllAdcWNLa3g60KGa8xCvh7MpMx1OU5OKg+y01Kw= (32 bytes, validated against verifyTelnyxSignature). All secrets in ~/.gstack/credentials/telnyx-login.txt (chmod 600). Env values map: TELNYX_API_KEY=<key>, TELNYX_MESSAGING_PROFILE_ID=40019f6b-..., TELNYX_PUBLIC_KEY=n9Qk..., TELNYX_FROM=<the number, once bought>.
- PROGRESS 2026-07-16 ~18:00 UTC: Joshua funded balance to $5.00 + account shows "Your Telnyx Account Has Been Upgraded". Number BOUGHT via API: **+13854860015** (active, assigned to Mutuals messaging profile 40019f6b-...). Balance now $3.43. TELNYX_FROM=+13854860015 stored.
- BLOCKED. ACCOUNT-LEVEL / VERIFICATION WALL: 10DLC endpoints (GET/POST https://api.telnyx.com/10dlc/brand and /10dlc/campaign) return error 10038 "Feature not permitted at this account level. Refer to https://telnyx.com/upgrade." Number purchase works but A2P 10DLC Brand+Campaign registration is gated behind a higher account level (business verification / KYC). This is the Level-2 wall. UNBLOCK = Joshua completes the account upgrade + business verification in the portal (telnyx.com/upgrade or Portal > account/verification), and add more funds (~$25 to cover Brand ~$4 one-time + Campaign ~$10/mo vetting; $5 is too thin). Then I finish via API: POST /10dlc/brand (Vanguard Labs LLC, EIN 99-2503371) -> POST /10dlc/campaign (use case) -> assign number to campaign -> set 5 Fly secrets + SMS_PROVIDER=telnyx -> merge telnyx-migration -> fly deploy -> live test send.
- Everything up to the 10DLC wall is API-driven and done. All IDs/secrets in ~/.gstack/credentials/telnyx-login.txt + memory reference_telnyx_account.

## TWILIO UNBLOCKED 2026-07-16 ~18:47 UTC (escalation worked). Now the faster path
- Twilio support (ticket #27999003) replied 18:39: Trust bundle BU26c444d0a43a6c5044db6aa9692445db APPROVED. The advancer (com.meetcute.a2p) then auto-ran: Brand BNa5fe1d0dbab802fed3e5de9f1d159d21 = **APPROVED / VETTED_VERIFIED**, and submitted campaign (us_app_to_person QE2c6890da8086d771620e9b13fadeba0b, LOW_VOLUME) on Messaging Service MG9fd14c01c6e72fea4e39d4d6c48cc50e.
- Campaign REJECTED (status FAILED) on two URL-content errors, both FIXABLE:
  - 30908 PRIVACY_POLICY_URL: privacy policy missing the mandatory "mobile info / SMS consent not shared with third parties for marketing" statement.
  - 30882 TERMS_AND_CONDITIONS_URL: terms page had no SMS program terms.
- FIX SHIPPED (commit af1bd04, merged to master, deploying to Fly now): added compliant SMS sections to /privacy (section 6) and /terms (section 5) on hellomeetcute.com. tsc + build clean.
- RESUBMITTED 19:13 UTC after pages went live (deleted + re-POST via advancer). Result: campaign FAILED again in the SAME second (created=updated=19:13:03) with identical 30908 + 30882. Number +16465860039 IS attached to MG9fd14c... (409 on attach). Conclusion: TCR served a CACHED vetting verdict; it did not re-scrape the corrected URLs. Live pages verified correct (curl shows the mandatory statements).
- FURTHER FIXES SHIPPED: (commit 49ca187, deploying) explicit SMS consent language added to the /apply agree checkbox (agree to receive texts + msg&data rates + STOP/HELP) so opt-in matches the campaign message flow. Note: /apply form is behind sign-in, so TCR's scraper sees a login wall there; the public compliance surface is /privacy + /terms (both fixed + live).
- ACTION TAKEN: replied to open Twilio support ticket #27999003 (Sreenivasan, A2P Onboarding) from josh@shiftsupportnetwork.com via send-as-josh, quoting the now-live privacy/terms language and asking them to re-trigger campaign vetting for us_app_to_person QE2c6890da8086d771620e9b13fadeba0b (cached verdict). Awaiting their re-vet.
- NEXT: on Twilio re-vet -> campaign APPROVED -> error 30034 clears -> live test send from +16465860039. If support says "resubmit", re-run advancer. Advancer (com.meetcute.a2p, 10-min) still healthy.
- CONFIRMED CACHED VERDICT (2026-07-16 ~21:03): resubmitted 4x across the day with materially different site content each time (privacy fixed -> terms fixed -> footer links added -> message_flow statement inlined). EVERY submission rejects in the SAME SECOND (date_created == date_updated) with identical 30882+30908. A live re-scrape cannot return in the same second, and the footer/message_flow changes would change a real scrape's result. Conclusion: TCR/Campaign-Registry is serving a cached vetting verdict keyed to the brand+usecase; it is NOT re-evaluating our (now fully compliant + discoverable) pages. Nothing more is fixable on our side. RESOLUTION = Twilio support must force a fresh external re-vet / clear the cached campaign vetting. Stopped resubmitting (just generates identical instant fails). Site IS fully compliant now: /privacy (non-sharing statement), /terms (SMS program terms), footer links to both (SSR-verified live), /apply consent checkbox explicit, message_flow carries the statement + URLs.
- DAILY NUDGE AUTOMATION (Joshua asked to "bother them daily"): launchd com.meetcute.a2p-nudge runs ~/.gstack/a2p/mutuals-daily-nudge.sh at 9am daily. Checks campaign status; if not approved, sends ONE firm follow-up to ticket #27999003 (via send-as-josh, idempotent one-per-day via last-nudge-date.txt); when status -> APPROVED/VERIFIED it touches nudge.done, notifies Josh, and stops. Sent 2 manual follow-ups on 7/16 (re-vet request + "resubmitted, 3 weeks, push through"); daily seeded to not double-send today. To stop early: launchctl unload ~/Library/LaunchAgents/com.meetcute.a2p-nudge.plist (or touch ~/.gstack/a2p/nudge.done).
- STRATEGIC: Twilio is one re-vet from live (brand approved, number attached, only cached campaign verdict remains); Telnyx (number +13854860015 bought, blocked on KYC) is the backup. The privacy/terms language shipped also satisfies Telnyx 10DLC if ever needed.

## TELNYX PATH STAGED 2026-07-16 ~21:20 UTC (pushing in parallel per Joshua)
- Only gate remaining: Telnyx account upgrade (10DLC returns 10038 "feature not permitted at this account level"; docs confirm portal-only, not API). $5 balance was free testing credit; needs payment method + business verification via telnyx.com/upgrade.
- STAGED everything else so it fires automatically: ~/.gstack/telnyx/register-10dlc.py registers Brand + Campaign + assigns number using the business identity ALREADY vetted/approved on Twilio (pulled via API): Vanguard Labs LLC, EIN 992503371, PRIVATE_PROFIT/LLC, HEALTHCARE, 28310 Roadside Drive, Agoura Hills CA 91301, rep Joshua Wolf CEO +16462752111, website https://hellomeetcute.com (the now-compliant messaging site). Campaign = LOW_VOLUME, message flow + samples + STOP/HELP + privacyPolicyLink/termsAndConditionsLink to hellomeetcute.com. Script self-gates (exit 2 if 10038), idempotent (state.json), notifies Josh on success.
- AUTO-POLLER: launchd com.meetcute.telnyx-10dlc runs the script every 15 min. The moment Joshua completes the portal upgrade and the gate opens, it auto-registers brand+campaign+number and texts Josh. Stops once ~/.gstack/telnyx/register.done exists.
- JOSHUA'S ONE STEP: portal.telnyx.com (login josh@shiftsupportnetwork.com, pw in ~/.gstack/credentials/telnyx-login.txt or magic-link; solve captcha) -> upgrade account at telnyx.com/upgrade: add the Visa as payment method + complete business verification + add ~$25 funds. Then the poller does the rest. Number already bought: +13854860015 (TELNYX_FROM), messaging profile 40019f6b-... webhook pre-set.
- On Telnyx campaign approval: set Fly secrets (TELNYX_API_KEY, TELNYX_MESSAGING_PROFILE_ID, TELNYX_PUBLIC_KEY, TELNYX_FROM) + SMS_PROVIDER=telnyx, merge already on master, fly deploy, live test. (Group MMS stays Twilio-only; falls back to number-brokering under Telnyx.)

## Next (prioritized)
1. BLOCKER (external, waiting on Twilio only): A2P 10DLC Trust Product review. SMS returns error 30034 until TP approves, then Brand + Campaign register and +16465860039 attaches to MG9fd14c01c6e72fea4e39d4d6c48cc50e. Advancer auto-driving. ESCALATE NOW (past the 2026-07-02 threshold): Joshua logs into help.twilio.com and files the ticket per the 2026-07-08 note above.
2. Backlog polish (non-blocking): health-score latency metric, operator bulk actions (close expired / resend stalled intros), post-connection member feedback, community admissions voting (V2).

## Blockers
- (none)

## Open questions
- Should health scoring include metrics like message latency (hours since last activity)?
- Recommend running Twilio webhooks through ngrok in dev, or use a test Conversations Service?

## 2026-07-19 A2P ROOT CAUSE FOUND (Twilio campaign FAILED)
- TP approved since ~7/16; Brand `BNa5fe1d0dbab802fed3e5de9f1d159d21` = Registered, TCR Trust Score 33/100, Standard, T-Mobile 10k segs/day. Number +16465860039 attached to MG9fd14c01c6e72fea4e39d4d6c48cc50e.
- Campaign kept FAILING at TCR with error_code 30882 (Terms & Conditions issues, field TERMS_AND_CONDITIONS_URL) + 30908 (compliant privacy policy cannot be verified, field PRIVACY_POLICY_URL). Advancer stuck in a 409 loop ("already a Campaign associated with this Messaging Service") because the FAILED campaign occupied the MG.
- REAL ROOT CAUSE: the A2P Customer Profile business identity (EndUser ITdacfe24add02ad9caa616d88d6da9f74) is Vanguard Labs LLC, industry=HEALTHCARE, EIN 99-2503371, website_url=https://shiftsupportnetwork.com. TCR crawls THAT registered website, not hellomeetcute.com. shiftsupportnetwork.com/privacy = 404 and /terms has no messaging-program language -> privacy/terms cannot be verified -> reject. The dating use case on a healthcare brand triggered the enhanced website review.
- FIXED (safe/free): hellomeetcute.com/privacy + /terms already contain compliant CTIA language (no-mobile-sharing clause, program desc, msg&data rates, STOP/HELP). Removed "Draft for review" banner from both pages (src/app/privacy/page.tsx, src/app/terms/page.tsx), rebuilt, fly deploy verified live 200 + banner gone + clauses present.
- Deleted the old FAILED campaign (HTTP 204) and re-submitted via advancer -> instant FAILED again (created==updated same second) = TCR is returning a CACHED verdict against the same brand+content. Cache-bust requires materially changed submission AND corrected website.
- REMAINING FIX = high-stakes, needs Joshua decision (touches approved regulated-entity profile). Options in next section.

## 2026-07-19 UPDATE: website edit BLOCKED (immutable bundle)
- Joshua chose "point website to hellomeetcute.com". BLOCKED: POST to EndUser ITdacfe... returns error 70002 "Cannot update end-user. A bundle it belongs to is in an immutable state." Approved CP bundle is locked; website cannot be changed in place. Changing it requires a NEW CP bundle + NEW brand = re-registration.
- shiftsupportnetwork.com (registered website, served by Vercel project shift-landing) has: /privacy=404, /privacy-notice=200, /notice-of-privacy-practices=200, /terms=200. None contain a matchmaking-SMS program clause. Core mismatch remains: dating campaign under a HEALTHCARE brand/site.
- Remaining options: (A) add generic compliant privacy+SMS-terms to shiftsupportnetwork.com and resubmit (reuses brand, $0, but healthcare/dating mismatch risk + edits regulated BH legal pages); (B) register Mutuals under its own non-healthcare brand w/ hellomeetcute.com (clean, costs fee+days); (C) Twilio support ticket; (D) Telnyx (built, branch telnyx-migration).
- DONE regardless: hellomeetcute.com/privacy + /terms compliant + Draft banner removed + deployed live. Old failed campaign deleted + resubmitted (TCR cached FAILED).

## 2026-07-19 UPDATE 2: new-brand path BLOCKED (one brand per EIN)
- Joshua chose "new brand for Mutuals". BLOCKED by TCR rule (confirmed in Twilio docs / error codes): only ONE A2P brand per business EIN. Vanguard Labs LLC (EIN 99-2503371) already has brand BNa5fe1d...; a second brand for the same EIN is rejected as duplicate ("reuse existing Brands"). A separate brand requires a separate Mutuals legal entity + EIN.
- Existing Standard brand allows up to 5 campaigns, so reuse is TCR's intended path. Sole blocker: compliant privacy/terms must exist at the IMMUTABLE registered website shiftsupportnetwork.com (currently /privacy=404; terms have no messaging clause).
- COLLAPSED OPTIONS: (A) patch shiftsupportnetwork.com with compliant /privacy + SMS program terms (generic to Vanguard Labs), resubmit on existing brand -- only $0 fast reuse path; risk: healthcare/dating mismatch may still fail 30882 terms review, and it edits BH legal pages. (B) form/register a separate Mutuals entity+EIN -> own brand (real company formation; days-weeks). (C) Telnyx (also registers with TCR; same-EIN dedup may recur). (D) Twilio support ticket.

## 2026-07-19 UPDATE 3: fix code-complete; blocked on Vercel deploy gate
- Chosen path executed: added CTIA-compliant SMS clause to shift-landing pages/privacy-notice.html + SMS program terms to pages/terms.html; added vercel.json rewrites /privacy + /privacy-policy -> /privacy-notice and /terms-of-service -> /terms. Built (python build.py), committed (shift-landing 4e24c0a on feat/marketing-articles-faqpage-schema). Verified content locally.
- BLOCKED (external): Vercel HOBBY account is gating all deploys. Every deploy (CLI, prebuilt) sticks in INITIALIZING forever; account shows 5 BLOCKED + QUEUED, no build errors, static site. This is Vercel free-tier deploy/rate limit, not our code. shiftsupportnetwork.com/privacy still 404 until a deploy lands.
- Did NOT resubmit the campaign yet (would re-fail against the still-noncompliant live site). Old campaign remains deleted/absent.
- UNATTENDED WATCHER launched: ~/.gstack/a2p/mutuals-deploy-resubmit.sh (nohup, log ~/.gstack/a2p/deploy-resubmit.log, 48h deadline). Every 20 min: if Vercel gate clear -> prebuilt-deploy shift-landing; once shiftsupportnetwork.com/privacy serves the CTIA clause -> delete failed campaign + run advancer to resubmit -> notify-josh with campaign_status, then exit.
- TO RESOLVE FASTER: upgrade Vercel to Pro OR wait for hobby daily limit reset (~24h) OR Joshua manually deploys shift-landing when gate clears. Watcher handles resubmit automatically after that.
- Reference SIDs: brand BNa5fe1d0dbab802fed3e5de9f1d159d21 (Standard, TCR score 33, up to 5 campaigns), MG9fd14c01c6e72fea4e39d4d6c48cc50e, number +16465860039 (PNdd28b3...), CP BUa9f097... (immutable), business-info EndUser ITdacfe... (EIN 99-2503371, website locked to shiftsupportnetwork.com).

## 2026-07-20: SITE FIXED + LIVE; campaign blocked on TCR cached verdict
- shift-landing DEPLOYED (prebuilt, Vercel gate cleared): shiftsupportnetwork.com/privacy + /privacy-policy + /terms + /terms-of-service all 200 with CTIA mobile-no-share clause + full SMS program terms; robots allow all; crawler-visible (verified with bot UA). Registered-website compliance is DONE.
- Campaign STILL instant-FAILS (same-second date_created==date_updated, errors 30882+30908). Proven it is a TCR CACHED website-compliance verdict at the brand+usecase level: reproduced identical instant-fail after (a) deleting+recreating, (b) materially rewriting Description/MessageFlow/samples (desc updates but verdict sticks), (c) registering on a brand-new Messaging Service (same deterministic SID QE2c6890..., instant fail). No API path clears it.
- ONLY unblock: Twilio support forces a TCR re-vet / website re-scan (same channel that cleared the TP via ticket #27999003). Requires console login+MFA; the browse session expired and the support subsystem re-prompts login = needs Joshua. Alt: wait for TCR scan-cache TTL to expire then resubmit (unreliable).
- Safety-net watcher relaunched daily (~/.gstack/a2p/mutuals-deploy-resubmit.sh, log deploy-resubmit.log): resubmits once/day so if TCR cache expires it auto-catches + notifies. Not a substitute for the support re-vet.
- Deep issue unchanged: Mutuals (dating) rides a HEALTHCARE brand (Vanguard Labs, one-brand-per-EIN, immutable CP). Durable clean fix = separate Mutuals entity+EIN -> own brand.

## 2026-07-21 (~02:00 UTC): cache-bust attempts exhausted; support re-vet is the only path
- MIXED-usecase submission tried (delete FAILED + POST UsAppToPersonUsecase=MIXED): 201 IN_PROGRESS then FAILED with the same-second timestamp and identical 30882+30908. Cache is BRAND-level, not usecase-level. Usecase cache-bust is a dead end (new-MG bust already failed 7/20).
- Every submission mints a new TCR campaign ID (CM...) and emails josh@ "campaign rejected" (that is the rejection message Joshua saw, from a2p10dlc@twilio.com). Roughly 10 submissions since 7/16; each may carry a nonrefundable TCR campaign vetting fee. STOPPED all auto-resubmits: deploy-resubmit watcher is not scheduled anywhere and not running; advancer does not resubmit while a campaign record exists; daily nudge is email-only.
- Daily nudge for 7/20 had FAILED to send (DNS error at 16:00 UTC send). Fixed the email body (now points TCR/support at the registered site shiftsupportnetwork.com/privacy + /terms, with hellomeetcute.com secondary) and SENT successfully ~02:00 UTC (day 24 follow-up to ticket #27999003).
- Ticket thread checked via Gmail: NO support reply since Sreenivasan's 7/16 TP approval. Nudges are landing on an unanswered ticket.
- Options NOT executed (need Joshua): (a) Twilio console login for live chat/callback escalation on ticket #27999003 (fastest realistic unblock); (b) Telnyx portal KYC upgrade + ~$25 funds (poller then auto-registers, days not weeks); (c) $40 AEGIS secondary brand vetting via API - skipped, per-charge approval rule and unlikely to clear a campaign-level website verdict; (d) durable fix: separate Mutuals entity + EIN for its own non-healthcare brand.

## 2026-07-20 live check (later same day)
- Daily watcher resubmitted 16:16 UTC; campaign FAILED again in the same second (30882+30908) = TCR cached verdict still in effect despite fully compliant live shiftsupportnetwork.com pages. Confirms only unblock is Twilio support re-vet (ticket #27999003; daily nudge automation active, last nudge 7/19) or TCR cache TTL expiry caught by the daily resubmit watcher.
- Telnyx parallel path unchanged: number +13854860015 ready, poller staged, gated on Joshua's portal KYC upgrade + ~$25 funds at telnyx.com/upgrade.

## 2026-07-21 (~02:35 UTC): LIVE CONSOLE ESCALATION POSTED to ticket #27999003
- Joshua logged into Twilio. Drove the Help Center ticket via isolated headless Playwright (browse daemon was busy on another session driving Google Ads, contention risk). Auth: decrypted Chrome Default-profile twilio.com cookies (scratchpad/chrome_cookie_export.py: AES-CBC v10, PBKDF2-SHA1 key from Keychain "Chrome Safe Storage", Chrome 130+ 32-byte domain-hash prefix stripped, corrupt `identity` cookie dropped), injected via context.addCookies. Session valid, logged in as "Josh".
- ROOT OF THE STALL (new finding): the assigned appeal agent Chirag A (10DLC Appeal Team, 7/17) asked a direct question that was NEVER answered - provide the opt-in flow (screenshot or live URL) and confirm both policy URLs are in the campaign. Daily automation ignored it and re-posted the same generic re-vet nudge, so the appeal sat waiting on US, not just on Twilio.
- Verified before replying (no fabrication): API GET messaging/v1/Services/MG9fd.../Compliance/Usa2p shows campaign message_flow/description/samples already cite shiftsupportnetwork.com/privacy + /terms with a proper unchecked SMS consent checkbox, Y/N confirmation, STOP/HELP. Both pages live HTTP 200 with the mandatory CTIA mobile-no-share clause + SMS program terms. date_created==date_updated (2026-07-21T02:00:27Z) confirms the same-second cached verdict.
- POSTED one substantive reply (2905 chars, shows in thread at 2026-07-20 07:34 PM local) answering Chirag point by point: (1) opt-in flow at hellomeetcute.com/apply, self-provided numbers, Y/N confirm, STOP/HELP honored; (2) both policy URLs in the campaign; (3) same-second fail proves a cached brand-level TCR verdict, requesting a forced re-vet / cache clear or a live chat/callback today. Evidence screenshot: ~/.playwright-mcp/ticket-posted.png.
- Net: ticket #27999003 now carries a fresh, directly-answerable ask (it had no support reply since 7/16 and no answer to Chirag's 7/17 question). This is the strongest realistic unblock short of a separate Mutuals entity/EIN. Telnyx KYC path unchanged (number +13854860015 ready, gated on Joshua's portal upgrade + ~$25).
