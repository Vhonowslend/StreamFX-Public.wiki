> [!WARNING]
> # ⚠️ StreamFX is NOT abandoned or defunct! ⚠️
> **Development continues.** StreamFX has moved to a paid-only release. This wiki only describes the older free version.
>
> **➡️ [Get the current release](https://www.patreon.com/collection/119635?view=expanded) ⬅️**

---

# About StreamFX
## What is StreamFX?
StreamFX - or 'Stream Effects' in earlier days - is a collection of Sources, Filters, Transitions, Encoders and other Features. From simple effects like Blur, all the way to advanced effects like Shaders, StreamFX aims to provide features that can be used to achieve higher complexity and more fancy scene layouts in OBS Studio. It does so by extending from OBS Studio, and replaces no original OBS Studio functionality.

## Why does StreamFX exist? Who was it made for?
This project was initially developed to meet the needs of my friends, family, and myself. Nearly every feature in the plugin arose from the desire to break free from the limitations of standard OBS Studio behavior. Over time, it was made available to the public, particularly for advanced users, which helped uncover and fix many hidden bugs.

# Frequently Asked Questions
## Is StreamFX free?
No. We offer both source code and binary releases exclusively to [our Patreon supporters](https://patreon.com/vhonowslend/join). We offer multiple tiers based on which feature set you need, keeping the basic feature set affordable.

## Do I need an active subscription to use StreamFX?
No, you can cancel at any time, and any binaries or source code you’ve downloaded prior to cancellation are yours to keep forever. There are no restrictions requiring an active subscription to use the software—once you’ve downloaded it, it’s yours to keep.

## How can I download StreamFX?
Releases are provided directly on Patreon if you have an [active Patreon subscription](https://patreon.com/vhonowslend/join).

## Why is StreamFX no longer free?
##### Will StreamFX be free again eventually?
Due to an unexpected surge in users and limited funding, we have transitioned the plugin from a free to a paid model. We explored all possible ways to maintain a free version through increased funding, but unfortunately, none were successful. Our attempts to boost donations were even met with hostility, piracy, theft, threats, and even physical assault. As a result, we are no longer interested in pursuing the original free model.

## What subscription model does StreamFX operate under?
Our subscription model operates like a perpetual SLA licensing system. You can subscribe for a month to receive updates and support during that period, and cancel at any time. When you want to update again, simply resubscribe. There are no restrictions requiring an active subscription to continue using the software - once you've downloaded it, it’s yours to keep.

## What features are planned for the future? What will be fixed when?
Unfortunately crystal balls and fortunetelling do not work as imagined, so we quite literally don't know - it'll be done when it's done. We've attempted to publish a roadmap [here on GitHub](https://github.com/users/Vhonowslend/projects/1/views/1), however this is currently unreadable due to Github limitations. Just check the discord channel #commits for changes.

## What libOBS software is supported by StreamFX?
##### What OBS software is supported by StreamFX?
<table width="100%">
  <thead>
    <th width="150px">Software</th>
    <th width="50px">Supported?</th>
    <th width="*">Reason</th>
  </thead>
  <tr>
    <td>OBS Studio</td>
    <td>✅</td>
    <td>The original OBS Studio is supported as long as you meet the System Requirements.</td>
  </tr>
  <tr>
    <td>StreamElements.live</td>
    <td>❔</td>
    <td>Partially supported, as it is a simple fork of OBS Studio. Ensure that your version meets the System Requirements and that you picked the correct installation location.</td>
  </tr>
  <tr>
    <td>Streamlabs OBS</td>
    <td>❌</td>
    <td>Not an OBS Studio fork, it merely uses libOBS for its functionality. As neither Qt nor a proper obs-frontend-api is present, StreamFX does not support it.</td>
  </tr>
  <tr>
    <td>XSplit</td>
    <td>❌</td>
    <td>Why did you even ask?</td>
  </tr>
</table>

## Why is 32-bit no longer supported?
Just like 16-bit back when 32-bit took over, 32-bit has been vastly outclassed by 64-bit in functionality, speed, extensions, support, and practically every aspect you can think of for more than 10 years. It has inherent limits which simply are no longer sane to support, and just cause everything to run more than 3 times slower than any 64-bit code would. StreamFX therefore no longer officially supports 32-bit, as many of the issue reports simply boiled down to people not understanding the limits of 32-bit.

The project is not alone in this decision, with many other software and hardware creators also opting to drop 32-bit in favor of 64-bit. While some have opted for a slow transition phase, others have dropped it instantly like StreamFX has done. If you are still using 32-bit-only hardware/software, you should consider upgrading or paying someone for a 32-bit libOBS plugin bridge.

## How can I tell that StreamFX has been successfully installed?
You can either check the log file, or check if any of the features it adds are present.