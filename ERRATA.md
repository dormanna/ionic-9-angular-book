# Errata

Confirmed errors in the book *Ionic 9* (D&D Verlag Bonn) and in the code of this
repository, with their corrections.

Found something? Please open an issue with the **Erratum** template. It asks for the
section, the page and what you expected, which is what it takes to check a report.
Questions about Ionic in general are better placed in the
[Ionic Forum](https://forum.ionicframework.com/) or on
[Stack Overflow](https://stackoverflow.com/questions/tagged/ionic-framework).

## How to read this list

- **Section** and **page** refer to the printed book.
- **Tag** names the state of the code the correction applies to; where the code
  was fixed, a later commit on `main` carries the fix and says so.
- The newest entries are at the top.

## Security updates

### Capacitor 8.6.3 (26 November 2026)

Every tag that contains a native project, from `10.2` (iOS) and `10.4`
(Android) on, runs Capacitor 8.5.2. That version is affected by two
advisories published on 25 November 2026:

- [GHSA-jjx3-p5hf-mvvc](https://github.com/ionic-team/capacitor/security/advisories/GHSA-jjx3-p5hf-mvvc)
  (high, Android and iOS): internal proxy routes and path traversal let
  untrusted WebView content run at the app origin.
- [GHSA-2wpp-cw6c-mj9q](https://github.com/ionic-team/capacitor/security/advisories/GHSA-2wpp-cw6c-mj9q)
  (moderate, Android): a malformed content proxy request can crash the app.

Capacitor 8.6.3 fixes both, and `main` carries it. The tags stay as they
are, because they document the state each section of the book describes. If
you check out a tag and plan to run the app on a device, or build on it,
update Capacitor first, from the project root:

```bash
npm i -E @capacitor/core@8.6.3 @capacitor/ios@8.6.3 @capacitor/android@8.6.3 @capacitor/cli@8.6.3
npx cap sync
```

The plugins (`@capacitor/app`, `@capacitor/haptics` and the others) keep
their own version numbers and need no change for this.

## Version notes

### Capacitor 9 (4 December 2026)

Capacitor 9.0.0 has been the `latest` release on npm since 30 November 2026,
and the official plugins moved with it. This book is written against
Capacitor 8 (section 10.1, *The version, once*). Two situations run into
the difference.

**You start a new project now.** `ionic start` installs the latest Capacitor,
which is 9. Chapters 10 and 12 then no longer match what you see, and the iOS
project needs Xcode 27. Go back to Capacitor 8 right after `ionic start`,
before `ionic cap add`:

```bash
npm i -E @capacitor/core@8.6.3 @capacitor/app@8 @capacitor/haptics@8 @capacitor/keyboard@8 @capacitor/status-bar@8
npm i -D -E @capacitor/cli@8.6.3
```

`ionic cap add ios` and `ionic cap add android` then install the platform in
the matching version, 8.6.3.

**Your project is already on Capacitor 8**, because you started earlier or
checked out a tag. The plugin installs in chapter 10 fetch version 9, which
requires Capacitor 9, and npm stops with:

```text
npm error ERESOLVE unable to resolve dependency tree
```

Add `@8` to each of them:

| Section | Page | Printed | Use instead |
|---|---|---|---|
| 10.6 | 348 | `npm install @capacitor/preferences` | `npm install @capacitor/preferences@8` |
| 10.7 | 354 | `npm install @capacitor/share` | `npm install @capacitor/share@8` |
| 10.9 | 363 | `npm install @capacitor/network` | `npm install @capacitor/network@8` |

Capacitor 9 is a topic for a later edition; until then, the book and its code
stay on 8. Both this entry and *Capacitor 8.6.3* above lead to the same
version.

## Confirmed errors

| Date | Section | Page | Printed | Correct | Code |
|---|---|---|---|---|---|
| | | | *No confirmed errors yet.* | | |
