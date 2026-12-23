# Exploration scripts

Shared by every worker in this run. Reviewers and builders keep reusable
browser and API probes here, instead of in a per-dispatch scratch directory,
so the next round starts from the last one's scripts rather than rewriting them.

- Keep one script per family of scenarios, and a runner that starts fresh
  servers (and so fresh data) per scenario with the workflow's server helper.
- For CLI probes, document the working directory and resolve the built
  executable from the assigned worktree. Check that it exists and run a
  known-good invocation before testing expected failures. If that control
  fails, report a setup problem and investigate before counting rejections.
- For streaming probes, check client receipt and server cleanup separately.
  A client can receive the last byte while the server still holds a reader.
  To test idle behavior, wait with a deadline for an observable release signal.
  Test the busy case separately with a deliberately paused reader.
- When restarting a server on the same port, close the previous HTTP client
  pool first. For isolated HTTP/1.1 probes, `Connection: close` also prevents
  the next scenario from reusing a socket from the previous process.
- When an external probe needs an import-only workspace package, build it
  first and use dynamic `import()` with the file URL of its ESM entry point.
  Check the package exports and resolve the path from the assigned worktree.
- For load and concurrency checks, use the client library and transport the
  application itself uses. Another client for the same backend, such as a
  plain HTTP one, can retry or queue differently and report losses that users
  would never see.
- To compare speed before and after a change, alternate the two versions on
  one backend in the same session. Separate runs also measure whatever else
  the machine was doing.
- Browser drivers wait between clicks, so their click call can hide defects
  that need two taps within one redraw. For those, call the element's own
  `click()` several times inside one page script.
- Take ports, sign-in and how to import the project's browser library from the
  task's "Run it by hand" section. Never hard-code a worker's scratch paths or
  the worktree; pass the worktree, evidence prefix and server state directory
  as arguments, so a script also runs on an earlier candidate or in a later
  run. Let the runner take a scenario name, so one can be rerun alone.
- To move a page's clock by minutes, use a jump (Playwright's
  `clock.fastForward`) rather than `clock.runFor`, which replays every timer
  and animation frame and can take minutes on an animated page. Use `runFor`
  only when each tick matters.
- Before relying on a script copied from an earlier run, run it on this run's
  base at every size and state you plan to compare. It may expect a layout
  that a later round changed, or write to a hard-coded folder. Fix the copy
  or list what it no longer covers.
- When you add or change a scenario, list it below with the round that added
  it. Never delete another worker's scenario; mark it obsolete instead.
- Before reading focus, computed style or the accessibility tree, wait for
  the page to settle: one timer turn plus any running transitions. Keep that
  wait in one shared helper (for example `settle()`); reads taken mid-change
  give false failures.
- Importing the browser library by absolute path from an `.mjs` script can
  return a CommonJS module whose API sits under `default`; unwrap it once,
  for example `const mod = await import(path); const pw = mod.default ?? mod`.
- For before/after screenshot comparisons, emulate reduced motion (for
  example Playwright's `reducedMotion: 'reduce'`) so animated backgrounds or
  entrance animations do not make unchanged pages differ.
- A full-page screenshot can briefly resize the viewport, which can cross a
  layout breakpoint and fire resize handlers. When a page reacts to its
  size, take viewport-sized captures instead (set a tall viewport first), and
  never read focus or layout state after a full-page capture.
- Send the browser tool's own output folder (for example Playwright's
  `outputDir`) to your scratch folder in the run directory, not to `/tmp`,
  so finished runs leave nothing behind.
- Scripts here are run records, not project code. Never copy them into the
  project's commits.

## Scenarios

none yet
