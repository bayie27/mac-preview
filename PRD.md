# Mac Preview

**Product requirements · Draft for review · 31 December 2026**

> Try the Mac settings people recommend. Keep the ones that feel right.

A free, open-source SwiftUI app that guides people through real tasks on their own Mac. No Terminal, account, AI subscription or analytics required.

## The problem and the product bet

A first-time Mac owner watches a setup video, pauses it, searches for the right control and changes a setting. They may still have no idea what improved or how to get back to where they started. A gesture is especially hard to judge by watching somebody else's hands.

Mac Preview asks the user to do the same everyday task twice, choose the behavior they prefer and leave with a record of their choices. A single successful session is a good outcome. The product does not need daily use.

**Primary users** are first-time Mac owners and people moving from Windows. Returning owners can skip onboarding and browse the catalog. Someone setting up a replacement Mac can reuse exported choices.

**Biggest uncertainty.** A good tutorial is easier to open than a downloaded app. Interest in setup videos does not establish willingness to install software. The first release must demonstrate a benefit a viewer can feel, with few permission prompts and an obvious way back.

## Where the opportunity is

Published product documentation establishes substantial overlap. These comparisons are desk research, not hands-on benchmarks.

| Alternative | Existing capability | Implication |
|---|---|---|
| [Apple Trackpad settings](https://support.apple.com/guide/mac-help/mh35869/mac) | Shows gestures alongside controls | A gesture animation alone adds little. Give the user a task and a decision. |
| [macOS defaults](https://github.com/yannbertrand/macos-defaults) | Commands, screenshots and recorded demos | Use as a discovery reference and independently test behavior on supported releases. |
| [SettingsPlus](https://github.com/QuixThe2nd/SettingsPlus) | Before-and-after previews and staged batch changes | Lead with guided practice. A preview gallery is already available elsewhere. |
| [Tweakd](https://tweakd.app/) | Guided recommendations, presets and verification | Use answers to order experiments. Never silently apply a preset. |
| [Saiki](https://trysaiki.com/docs/macos-tweaks.html) | Records previous values and identifies restart requirements | Treat restoration to the actual prior state as a basic product requirement. |

The proposition to test is the combination of source-backed suggestions, hands-on comparison, an individual keep or revert decision and portable results. No claim of exclusivity.

## First experience

1. **Welcome.** Explain what can change, what stays local and how undo works. Ask optional questions about experience, input devices and priorities. Offer Quick Tour, Full Tour and Browse. Skip questions without losing access.
2. **Choose.** Show the task, expected benefit, downside, current behavior if known, evidence and any required permissions. Hide incompatible gestures from the suggested tour and explain them in the catalog. Do not infer a preferred scroll direction from prior Windows use.
3. **Try the current behavior.** Use harmless sample content. If the suggested choice is already active, offer to keep it unchanged or explicitly try the alternative.
4. **Try the alternative.** Explain the exact change and obtain consent first. Repeat the same task under comparable conditions. Label system-wide effects before starting. Avoid changing unrelated preferences.
5. **Decide.** Offer Keep, Go Back and Skip. Go Back restores the original. Skip before a trial leaves the system alone. Skip during a trial restores first. Wait for the decision before advancing.
6. **Finish.** Summarize kept, unchanged, restored, skipped and unresolved items. Provide individual undo instructions, a local history and an optional export. Never report a visible effect that neither the app nor the user observed.

**Example.** “Try moving this window by its title bar. Now let’s try with three fingers, without pressing down.” After the second attempt, ask “Which felt easier?” Let the user repeat either trial. Explain any impact on other gestures before they keep the change.

## Prototype and first release

Build a native SwiftUI prototype first. These five experiments test different kinds of interaction. Guided trials still use the actual Mac setting. A simulation or an animation cannot count as a verified system change.

| Experiment | What the user does twice | Feasibility and evidence |
|---|---|---|
| Filename extensions | Compare the names of the same disposable image and text files in Finder | Reveal a controlled folder with [NSWorkspace](https://developer.apple.com/documentation/appkit/nsworkspace/activatefileviewerselecting(_:)). Account for [per-file extension flags](https://support.apple.com/guide/mac-help/mchlp2304/mac). Preserve rename warnings. |
| Three-finger drag | Move the demo window between two targets | Guide the user through [Trackpad Options](https://support.apple.com/en-us/102341) on supported hardware. Ask them to confirm the physical effect. |
| Dock auto-hide | Move the pointer away, then return to the Dock's actual edge | Preserve position, size and pins. Verify hide and reveal separately from reading the setting. |
| Key repeat rate | Hold Delete in a prefilled, local text field | Keep [delay until repeat](https://support.apple.com/guide/mac-help/mchl0311bdb4/mac) fixed. Use only the focused field, with no global input monitoring. |
| Screenshot destination | Find a new capture of a harmless demo region before and after | Use [Screenshot Options](https://support.apple.com/guide/mac-help/mh26782/mac). The user controls capture. Preserve custom locations and existing files. Offer cleanup only for identifiable trial files. |

After the prototype passes validation, target twelve well-tested preferences. The next seven candidates are Finder folders first, current-folder search, Finder Home, Path Bar, Status Bar, tap to click and keyboard repeat delay. Rank these after research. Defer any candidate without a credible test and restoration path. Spaces ordering is a later candidate because a short trial may never trigger an observable reorder.

## Safety and implementation constraints

Each experiment declares supported OS versions, hardware, original-state detection, sample task, permissions, application method, verification, restoration and cleanup. Classify each Mac and setting combination at runtime.

| Mode | Promise |
|---|---|
| Verified automatic | Tested on this OS and hardware. Save prior state locally before changing anything, then apply, read back and confirm the effect. |
| Guided | The user changes the control in System Settings or Finder. Show the starting choice and steps to restore it. Label outcomes as user-confirmed or unresolved. |
| Unavailable | Explain unsupported hardware, a managed control, denied access or an ambiguous state. Skip without guessing. |

[Apple's preferences documentation](https://developer.apple.com/documentation/foundation/userdefaults) describes restrictions on access to other apps' preferences. SwiftUI alone does not establish that a setting is writable. Start with guided paths and promote an individual trial to automatic only after testing it. Respect managed settings. Do not use private APIs, request administrator rights or force relaunches for the core tour.

The guided path must work without Screen Recording, global keystroke access, [Accessibility](https://support.apple.com/guide/mac-help/mh43185/mac) or [Automation](https://support.apple.com/guide/mac-help/mchl108e1718/mac) access. Explain any optional permission at the moment of use. Keep manual alternatives available. Support keyboard navigation, VoiceOver, reduced motion, readable text and choices that do not depend on color.

**Interruption rule.** Permit one active trial. Persist its original value, including an absent value, and the trial value before an automatic write. On cancel, verification failure or normal exit, restore and verify. After a crash, offer recovery on next launch before another trial. If another process changed the value, preserve the newer edit and ask how to proceed. A failed restore remains visible with manual steps. For guided trials, walk the user back and request confirmation. Never promise automatic recovery of a manually changed setting.

## How recommendations earn their labels

The starting sample included four YouTube guides and five Reddit threads. All nine mentioned Dock or Desktop settings, eight mentioned Finder and four explicitly mentioned three-finger drag. These counts describe discussion topics. They cannot support a claim that most people recommend enabling a particular switch.

Before publishing a ranking, expand the sample toward 30 independent YouTube guides, 30 Reddit discussions, 10 other forum threads and 10 independent articles. Verify each included preference against Apple documentation where available. Record source URL, date, relevant timestamp or passage, OS context and sampling method. Deduplicate reposts and creators covering the same material. Count one editorial position per source per setting. Code explicit support for each direction, mixed views, warnings and neutral mentions separately. Treat a divided thread as mixed. Keep Apple behavior documentation outside the popularity tally.

Publish the evidence table and limitations in the future repository. Show direction, denominator, source mix and review date on each card. Rank explicit recommendations by distinct supporting sources and show disagreement alongside the rank. Reserve “most recommended in our sample” for an actual published ranking. Until then use “worth trying.” Preferences remain subjective. The owner's My Mac profile is never the public default.

## Portability and privacy

Keep choices and undo history on the device. No telemetry, account, cloud sync or automatic screenshot collection. Give users control over deleting history after resolving any active trial. Core experiments work offline.

Define the shared format with My Mac before implementation. Version 1 carries stable preference IDs and typed desired values only. Export explicitly selected, confirmed choices. Exclude original machine state, private paths, identifiers, captures, arbitrary commands and app installations. Represent standard destinations symbolically and leave custom locations for manual selection. Preview imports, report unknown IDs, skip incompatible settings and reject invalid data or unsupported versions before writing. Test both projects with identical valid and invalid examples. Mac Preview must work without My Mac.

## Validation and release decisions

**Pilot before expanding the catalog.** Publish a short recording and a working five-experiment build. Invite first-time owners and switchers to choose between the download and a short illustrated guide covering the same tasks. Record voluntary choices, observed starts, completed comparisons, reasons for declining and whether participants can undo a choice unaided. Use a separate observed session to compare the same tasks across both formats. Avoid treating a prompted usability session as organic demand.

Proposed decision thresholds for the first 12 eligible volunteers, to revisit after the pilot:

- At least six choose to download when the guide is equally available. If fewer do, investigate trust, installation friction and perceived value before building more settings.
- At least four of the first six app starters complete three comparisons and explain how to reverse one choice unaided. Keeping the original counts as a successful decision.
- Any silent modification, lost original value or unreported failed restore blocks release. Resolve safety failures before expanding the pilot.

This small pilot informs the next design decision. It cannot estimate market demand. Report raw counts and feedback without collecting personal configuration data.

**Acceptance tests.** Exercise the entire journey on a clean Mac and a customized Mac. Test existing matches, a missing trackpad, permission denial, managed controls, a manual change, cancel, crash recovery, concurrent edits, failed verification and later undo. Use disposable samples. Verify both the observable behavior and the final system state. Confirm that the tour works with only keyboard navigation outside physical gesture tasks.

**Distribution.** Start with GitHub Releases. Budget for Developer ID signing, hardened runtime, notarization and stapling following [Apple's distribution guidance](https://developer.apple.com/macos/distribution/). Test a downloaded build on a clean Mac with Gatekeeper enabled. Publish the tested macOS and hardware matrix plus known limitations. No security bypass instructions.

**Later.** Expand the native catalog after the pilot. Add optional agent and Skydive-compatible walkthroughs using the same evidence and consent rules. Consider a website after the local product proves useful. Third-party application recommendations, installers, system cleanup, performance tuning and security changes are outside version 1.

## Origin story for the future README

Place this near the bottom, after installation, examples and usage.

### Why I built Mac Preview

I switch MacBooks pretty often. Every time I set one up, I end up hunting for the same settings and wondering what else I’ve missed.

On one of those fresh starts, I tried ChatGPT’s Skydive for the first time. I asked it to walk me through the Mac settings people recommend and show me what each change actually did.

I was blown away. I could see the same files in Finder before and after, move a window with three fingers, then hold down a key and feel the difference in repeat speed. After each change, I got to decide whether I liked it.

I kept thinking about how much easier my first Mac would have been if I’d had that experience. I wanted other people to try it too, even if they’d never opened Terminal or paid for an AI subscription.

That’s where Mac Preview came from.
