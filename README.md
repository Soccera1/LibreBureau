# LibreBureau

LibreBureau is an independent fork of [LibreOffice](https://www.libreoffice.org/).
It includes Writer, Calc, Impress, Draw, Base and Math.

## Why we forked

On 14 December 2026, The Document Foundation’s board
[voted 5–2 to approve revised statutes](https://community.documentfoundation.org/t/decision-statute-change-2026/13995).
We share the dissenting directors’ concern about replacing *freie Nutzung*
(free use) with *kostenfreie Nutzung* (use at no cost). Price alone says
nothing about what users are free to do with the software.

If price alone defined freedom, the free web editions of
[Microsoft Office](https://www.microsoft.com/en-us/microsoft-365/free-office-online-for-the-web)
and [Google Docs, Sheets and Slides](https://workspace.google.com/intl/en_us/resources/what-is-workspace/)
would already qualify. That’s the problem with confusing freeware with
free software. You pay nothing to get started, but neither vendor gives
you the freedom to study the full source code, modify it and distribute
your own version. We consider both suites cancers on the software
industry because they make dependence on a single vendor feel like freedom.

The board’s decision seems to embrace that same definition of “free”.
We believe this directly contradicts
[LibreOffice’s founding purpose](https://blog.documentfoundation.org/blog/2025/09/28/libreoffice-turns-15/),
which put users’ freedom to modify the software and the community’s
independence from corporate control at the heart of the project.

We’re extremely concerned about the future of LibreOffice as a project.
Earlier in 2026, The Document Foundation removed Collabora employees
from its membership. [Collabora objected and moved code review for its branches to its own server](https://forum.collaboraonline.com/t/tdf-ejects-its-core-developers/4552).
[The foundation said](https://blog.documentfoundation.org/blog/2026/04/01/comment-about-collabora-blog-post/)
its bylaws required the removals because of a legal dispute. It also said
those developers remained welcome to contribute and that the licence
allowed Collabora to develop its own product.

### My personal conspiracy theory

I have no evidence that the board plans to change LibreOffice’s licence
or that it acted out of spite. The December vote concerned the foundation’s
statutes and left [LibreOffice’s licence](https://www.libreoffice.org/licenses/) unchanged.

Still, given that dispute, I wonder whether the board wants to make it
harder for Collabora Office to keep taking changes from LibreOffice into
its own fork, perhaps even out of spite. My suspicion is that future code
could end up under source-available terms. We might still be able to read
it while losing the freedom to incorporate it into other office suites.
That would affect every fork, including LibreBureau.

### Our commitment

We started LibreBureau to keep those freedoms central to the project.
You can run the suite for any purpose, study and change its source code,
and share both original and modified copies. See [COPYING](COPYING) for
the license terms.

## Overview

You can develop for LibreBureau in one of two ways, one
recommended and one much less so. First the somewhat less recommended
way: it is possible to use the SDK to develop an extension,
for which you can read the [API docs](https://api.libreoffice.org/)
and [Developers Guide](https://wiki.documentfoundation.org/Documentation/DevGuide).
This re-uses the (extremely generic) UNO APIs that are also used by
macro scripting in StarBasic.

The best way to add a generally useful feature to LibreBureau
is to work on the code base however. Overall this way makes it easier
to compile and build your code, it avoids any arbitrary limitations of
our scripting APIs, and in general is far more simple and intuitive -
if you are a reasonably able C++ programmer.

## AI policy

AI agents are welcome to handle entire tasks independently. We judge
contributions by the quality of the work, regardless of who or what
produced it. Good contributions solve a real problem, work as intended,
and are easy to maintain.

“My agent did it” is no excuse for slop. When you send an agent to work
on your behalf, you stake your own reputation on everything it submits
and says.

The same standard applies to communication. The biggest problem we see
is writing that sounds impressive but says very little. If a patch fixes
a crash when opening an empty spreadsheet, say that. Calling it a
“significant improvement to application robustness” tells us less.

AI-generated slop in issue reports, pull request descriptions and comments
is just as unwelcome as sloppy code. Keep messages clear, accurate and
relevant to the discussion.

## The Build Chain and Runtime Baselines

The C++ baseline is C++23. The available features are constrained by
the minimum compiler versions.

These are the current minimum operating system and compiler versions to
run and compile LibreBureau:

* Windows:
    * Runtime: Windows 10
    * Build: [wsl-as-helper](https://wiki.documentfoundation.org/Development/BuildingOnWSLWindows) + Visual Studio 2022
* macOS:
    * Runtime: 11
    * Build: macOS 14 with Xcode 16.2 or later (using latest version available for a given version of macOS)
* Linux:
    * Runtime: RHEL 9 or CentOS 9 and comparable
    * Build: either GCC 13; or Clang 18 with libstdc++ 11
* iOS (only for LibreOfficeKit):
    * Runtime: 14.5 (only support for newer i devices == 64 bit)
    * Build: Xcode 12.5 and iPhone SDK 14.5
* Android:
    * Build: NDK 27 and SDK 30.0.3
* Emscripten / WASM:
    * Runtime: a browser with SharedMemory support (threads + atomics)
    * Build: Qt 5.15 with Qt supported Emscripten 1.39.8
    * See [README.wasm](static/README.wasm.md)

Java is required for building many parts of LibreBureau. In TDF Wiki article
[Development/Java](https://wiki.documentfoundation.org/Development/Java), the
exact modules that depend on Java are listed.

The baseline for Java is Java Development Kit (JDK) Version 17 or later.

The baseline for Python is version 3.11. It follows the version available
in SUSE Linux Enterprise Desktop and the Maintenance Support version of
Red Hat Enterprise Linux.

If you want to use Clang with the LibreOffice compiler plugins, the minimal
version of Clang is 18. Since Xcode doesn't provide the compiler plugin
headers, you have to compile your own Clang to use them on macOS.

You can find the TDF configure switches in the `distro-configs/` directory.

To setup your initial build environment on Windows and macOS, we provide
the LibreOffice Development Environment
([LODE](https://wiki.documentfoundation.org/Development/lode)) scripts.

For more information see the build instructions for your platform in the
[TDF wiki](https://wiki.documentfoundation.org/Development/How_to_build).

## The Important Bits of Code

Each module should have a `README.md` file inside it which has some
degree of documentation for that module; patches are most welcome to
improve those. We have those turned into a web page here:

<https://docs.libreoffice.org/>

However, there are two hundred modules, many of them of only
peripheral interest for a specialist audience. So - where is the
good stuff, the code that is most useful. Here is a quick overview of
the most important ones:

Module    | Description
----------|-------------------------------------------------
[sal/](sal)             | this provides a simple System Abstraction Layer
[tools/](tools)         | this provides basic internal types: `Rectangle`, `Color` etc.
[vcl/](vcl)             | this is the widget toolkit library and one rendering abstraction
[framework/](framework) | UNO framework, responsible for building toolbars, menus, status bars, and the chrome around the document using widgets from VCL, and XML descriptions from `/uiconfig/` files
[sfx2/](sfx2)           | legacy core framework used by Writer/Calc/Draw: document model / load/save / signals for actions etc.
[svx/](svx)             | drawing model related helper code, including much of Draw/Impress

Then applications

Module    | Description
----------|-------------------------------------------------
[desktop/](desktop)  | this is where the `main()` for the application lives, init / bootstrap. the name dates back to an ancient StarOffice that also drew a desktop
[sw/](sw/)           | Writer
[sc/](sc/)           | Calc
[sd/](sd/)           | Draw / Impress

There are several other libraries that are helpful from a graphical perspective:

Module    | Description
----------|-------------------------------------------------
[basegfx/](basegfx)  | algorithms and data-types for graphics as used in the canvas
[canvas/](canvas)   | new (UNO) canvas rendering model with various backends
[cppcanvas/](cppcanvas) | C++ helper classes for using the UNO canvas
[drawinglayer/](drawinglayer) | View code to render drawable objects and break them down into primitives we can render more easily.

## Rules for #include Directives (C/C++)

Use the `"..."` form if and only if the included file is found next to the
including file. Otherwise, use the `<...>` form. (For further details, see the
mail [Re: C[++]: Normalizing include syntax ("" vs
<>)](https://lists.freedesktop.org/archives/libreoffice/2017-November/078778.html).)

The UNO API include files should consistently use double quotes, for the
benefit of external users of this API.

`loplugin:includeform (compilerplugins/clang/includeform.cxx)` enforces these rules.


## Contributing to LibreBureau

Read the `README.md` in the module you want to change. Use the
[LibreBureau repository](https://github.com/Soccera1/LibreBureau) to report
issues or submit patches for this fork.

## SAST Tools

[PVS-Studio](https://pvs-studio.com/en/pvs-studio/?utm_source=website&utm_medium=github&utm_campaign=open_source) - static analyzer for C, C++, C#, and Java code.
