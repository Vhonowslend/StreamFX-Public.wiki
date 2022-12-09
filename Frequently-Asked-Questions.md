There are a number of questions that are so frequent that they've received their own commands on Discord, so this page is to lessen the use of those commands in the hope that someone will actually read this. 

## How can I tell what platforms are supported?
As StreamFX supports multiple platforms natively, we've added the following symbols to the descriptions:

* ![Windows](https://streamfx.xaymar.com/assets/platforms/platform-windows.svg) denotes availability on Windows.
* ![Linux](https://streamfx.xaymar.com/assets/platforms/platform-linux.svg) denotes availability on Linux.
* ![MacOS](https://streamfx.xaymar.com/assets/platforms/platform-macos.svg) denotes availability on MacOS.

## What release type / update channel should I prefer?
<table width="100%">
  <thead>
    <th width="150px">Type</th>
    <th width="*">Description</th>
  </thead>
  <tr>
    <td>🔴Alpha</td>
    <td>Alphas are as unstable as things can get, and should be avoided at all cost in Production or Live enviroments. They contain the latest changes of any kind, and may include an unusual amount of problems. Bugs, Crashes, Freezes, Corruptions, etc should all be fully expected when using these.<br/><br/>These releases will have a version number containing the letter `a`.<br/><br/><b>All promises of support, warranty or functionality are void.</b></td>
  </tr>
  <tr>
    <td>🟠Beta</td>
    <td>Betas are more stable than Alphas, but may contain the same amount of bugs and crashes. They should be avoided in Production or Live enviroments.<br/><br/>These releases will have a version number containing the letter `b`.<br/><br/><b>All promises of support, warranty or functionality are void.</b></td>
  </tr>
  <tr>
    <td>🟡Candidate</td>
    <td>Release Candidates are potential Stable releases which still need some testing, but may be used in Production or Live environments. Some bugs and crashes should be expected.<br/><br/>These releases will have a version number containing the letter `c`.<br/><br/><b>All promises of warranty or functionality are void.</b></td>
  </tr>
  <tr>
    <td>🟢Stable</td>
    <td>Stable builds have passed all important tests and should be ready for Production or Live environments.</td>
  </tr>
</table>

## What does 🔴, 🟠 and 🟢 mean on a Feature?
<table width="100%">
  <thead>
    <th width="150px">Type</th>
    <th width="*">Description</th>
  </thead>
  <tr>
    <td>🔴Experimental</td>
    <td>Experimental features are experiments that may or may not end up as permanent functionality of StreamFX. These should be avoided for Production or Live environments, as they may behave unexpectedly and cause unforeseen consequences. These features may also be removed at any point, or have their entire functionality changed without notice.<br/><br/><b>All promises of support, warranty or functionality are void.</b></td>
  </tr>
  <tr>
    <td>🟠Unstable</td>
    <td>Features marked Unstable have passed the Experimental stage and will stay in StreamFX. These may be used in Production or Live environments with caution, as their functionality may change in the future. They may also still behave unexpectedly and cause unforeseen consequences.<br/><br/><b>All promises of warranty or functionality are void.</b></td>
  </tr>
  <tr>
    <td>🟢Stable</td>
    <td>Stable features are ready for Production or Live environments. These have been well tested and usually behave exactly as advertised, and usually do not change drastically.</td>
  </tr>
  <tr>
    <td>⚠Deprecated</td>
    <td>This feature has a better replacement available and is scheduled to be removed soon.<br/><br/><b>All promises of support, warranty or functionality are void.</b></td>
  </tr>
  <tr>
    <td>❌Removed</td>
    <td>This feature was removed for various reasons.<br/><br/><b>All promises of support, warranty or functionality are void.</b></td>
  </tr>
</table>

## What OBS software is supported by StreamFX?
As StreamFX depends on libOBS and Qt, we require a proper OBS Studio fork that provides the necessary interfaces:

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

## How can I tell that StreamFX has been successfully installed?
If you're using a version newer than 0.8, you will see a StreamFX menu in the top menu bar. You should see the encoders, filters, sources and transitions in your OBS client if it is present, unless you did something seriously wrong. If you don't see either, you should return to the [Installation Guide](https://github.com/Xaymar/obs-StreamFX/wiki/Installation) and read it.

## What versioning scheme is used by StreamFX?
The project closely follows the intended meaning of Semantic Versioning, though we have yet to commit to a 1.0.0 release. StreamFX is still lacking many planned and crucial features for a full release, and as such is still "in Development". Current releases are Production-ready, except for the ones marked as Pre-release/Testing.

## What is the release process for StreamFX?
This isn't exactly set in stone, but usually we attempt to keep the same structure. It is also extremely difficult to put into readable words, as a lot more decisions go into what does and doesn't go into a release. While some rules are set in stone, others move faster than we can update the Wiki. The short version is that we try to release new Testing releases as soon as possible after fixing bugs or introducing new features, while also backporting fixes to Long-Term-Support releases if there are any. There are two stages of Testing, Alpha and Beta, after which a release will be deemed ready for Production.

## Will StreamFX adopt Long-Term-Support releases in the future?
No.

## Why is 32-bit no longer supported?
Just like 16-bit back when 32-bit took over, 32-bit has been vastly outclassed by 64-bit in functionality, speed, extensions, support, and practically every aspect you can think of for more than 10 years. It has inherent limits which simply are no longer sane to support, and just cause everything to run more than 3 times slower than any 64-bit code would. StreamFX therefore no longer officially supports 32-bit, as many of the issue reports simply boiled down to people not understanding the limits of 32-bit.

The project is not alone in this decision, with many other software and hardware creators also opting to drop 32-bit in favor of 64-bit. While some have opted for a slow transition phase, others have dropped it instantly like StreamFX has done. If you are still using 32-bit-only hardware/software, you should consider upgrading or paying someone for a 32-bit libOBS plugin bridge.