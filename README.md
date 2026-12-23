# 🧵 zigzag - Turn SVG Art Into Machine Embroidery

[![Download zigzag for Windows](https://img.shields.io/badge/⬇️%20Download%20zigzag-Free%20%26%20Open%20Source-8b5cf6?style=for-the-badge&logo=github)](https://github.com/abousedaadam65-ux/zigzag/releases)

zigzag is free, open-source embroidery software for Mac and Windows. It turns your SVG artwork into machine embroidery, lets you edit stitches visually, and even lets AI agents help you create designs through MCP.

## ✨ What is zigzag?

zigzag is a desktop program that bridges the gap between digital artwork and real stitching. If you have ever made a drawing in a vector app and wished you could sew it onto fabric, zigzag is the tool that makes that happen. It reads SVG files — the standard format used by vector drawing programs — and converts the shapes, lines, and curves into the stitch paths your embroidery machine understands.

Unlike expensive commercial digitizing suites, zigzag is completely free and its source code is open for anyone to inspect, learn from, and improve. That matters for hobbyists, small craft businesses, schools, and anyone who wants to understand how their designs are actually being turned into stitches instead of trusting a black box.

The software is built for two kinds of people at once. If you just want to embroider a logo, a name, or a patch, you can open your artwork, look at the stitches on screen, adjust what you see, and export a file for your machine. And if you like experimenting, zigzag can be driven by AI agents through a feature called MCP, short for Model Context Protocol. That means an AI assistant can talk directly to zigzag, propose design changes, and help you iterate on a pattern without you editing anything by hand.

## 🚀 Getting Started

Getting zigzag onto your Windows computer is a short process. Follow these steps in order and you will be up and running quickly.

1. Visit this link to download the application: https://github.com/abousedaadam65-ux/zigzag/releases
2. On the page that opens, look for the most recent release listed at the top. Newer releases appear first, so the top entry is the one you want.
3. Find the download asset attached to that release. It is listed under a heading for assets or downloads and is clearly named for Windows.
4. Click the asset to save it to your computer. Your browser will place it in your Downloads folder unless you choose another location.
5. When the download finishes, open your Downloads folder and double-click the file to launch it.
6. Windows may show a security prompt the first time you run software it has not seen before. If a blue or grey window appears asking whether to allow the app to run, confirm that you want to continue.
7. The zigzag window will open. You are ready to start a design.

If you prefer, you can also click the large download button at the very top of this page. It takes you to the same releases page.

## 🎨 Your First Design, Step by Step

Once zigzag is open, the fastest way to understand the software is to run through one simple project from beginning to end.

1. Save or locate an SVG file on your computer. Any simple shape works well for a first attempt — a star, a heart, or a single letter is ideal.
2. Open that SVG file inside zigzag using the file menu.
3. Look at the canvas. You will see your artwork rendered as stitch paths rather than as flat filled shapes. Each line you see represents thread that will be sewn onto fabric.
4. Zoom in to inspect small areas. Corners and tight curves are where stitch problems usually hide, so this is the first place to check.
5. Adjust the stitch settings for your design. You can change how densely stitches are packed, how long individual stitches are, and how the software handles the direction in which the thread runs.
6. Watch the preview update as you make changes. The visual editor redraws the stitch layout immediately, so you can judge the effect of every adjustment without guessing.
7. When the design looks right, save your project so you can come back to it later and make further changes without starting over.
8. Export the finished design in the machine format your embroidery machine reads, then transfer it to your machine the same way you normally would.

That is the whole loop. Open artwork, review the stitches, refine them, save, export.

## 🧩 Key Features

zigzag focuses on a small number of things and does them carefully.

**SVG import.** Bring in artwork from any vector drawing program that can save SVG. This includes shapes, paths, curves, and outlined lettering.

**Visual stitch editing.** See your stitches on screen as they will actually be sewn. Move, adjust, and correct them directly instead of editing numbers in a form and hoping for the best.

**Density and stitch length control.** Decide how tightly packed the stitching is and how long each individual stitch should be. These two settings have the biggest effect on how a finished design looks and feels.

**AI agents through MCP.** Connect an AI agent to zigzag using the Model Context Protocol. The agent can inspect your design, propose improvements, and generate new stitch patterns, which is useful when you are exploring ideas or working through repetitive variations.

**Free and open source.** There is no licence to buy, no subscription, and no account to create. The source code is available for review, so you can confirm exactly what the software does with your files.

**Cross-platform.** The same tool runs on both Mac and Windows, so a shared studio or classroom can use one program on every machine.

**Rust-powered performance.** zigzag is written in Rust, which keeps the interface responsive even when you are working with detailed designs containing many thousands of stitches.

## 💻 System Requirements

zigzag is designed to run on ordinary modern computers. The following describes what you should have available.

On Windows, you need Windows 10 or later with a 64-bit processor. Around 4 GB of memory is comfortable for typical designs, and a modest amount of free disk space is enough for the application and a library of projects. A display resolution of 1280 by 720 or higher is recommended so the canvas has room to breathe.

On Mac, macOS 11 or later is recommended on either Apple silicon or Intel hardware.

Neither platform requires you to install a programming language, a development toolkit, or any additional libraries. Downloading and running the application is all that is necessary.

## 🧠 Using AI Agents With MCP

MCP stands for Model Context Protocol. It is a standard way for AI assistants to interact with tools on your computer in a controlled, permission-based manner. zigzag includes support for this protocol so that an AI agent you already use can work with your embroidery designs.

The practical benefit is speed and exploration. Instead of manually adjusting every parameter, you can describe what you want — a denser fill, a different stitch direction, a set of variations on a curved path — and let the agent handle the repetitive adjustments. You always stay in control: the agent works on your project, and you decide whether to keep the result.

To use this feature, enable the MCP connection inside zigzag and add zigzag as a tool in the AI agent you use. You do not need to understand the protocol itself to benefit from it.

## 🔧 Troubleshooting Tips

**The download will not start.** Some browsers block downloads until you confirm you trust the site. Look for a small notification near the address bar and allow the download.

**Windows shows a warning when I open the app.** This is a standard security prompt for software downloaded from the internet. Confirm the prompt to continue.

**My SVG looks empty inside zigzag.** The file may contain text as live text rather than as converted outlines, or it may use clipped or masked areas that need flattening first. Convert text to outlines and flatten masks in your vector editor, save the SVG again, and reimport.

**Stitches look too dense or too sparse.** Adjust the density control, which directly changes how closely stitches are packed. On fabric that stretches, slightly lower density often gives a better result.

**My design has long jumps between sections.** Long travel moves create loose threads on the finished piece. Rearrange the order of your shapes or reduce the stitch length so the path stays continuous.

**The application feels slow on a very detailed design.** Switch off the live preview while you make large adjustments, then turn it back on once the main changes are complete.

## 🛡️ Trust and Transparency

Because zigzag is open source, you do not have to take anyone word for what the software does. Every part of the program, including how it reads your files and what it writes to disk, can be inspected by anyone who wants to look. There is no telemetry to disable, no account to create, and no licence key to manage. The project is maintained in public on GitHub, where releases, changes, and reported issues are all visible.

## 🙋 Getting Help and Contributing

The GitHub repository is the place to go for everything beyond the download. If you run into behaviour that seems wrong, searching existing issues is the quickest route to an answer, because someone has usually encountered the same thing already. If nothing matches, opening a new issue with a description of what happened and what you expected is the most helpful way to get it resolved.

Contributions are welcome as well. Reporting bugs, suggesting features, improving documentation, and sharing example designs all help the project. If you are comfortable working with code, the repository includes guidance for building zigzag from source.

## 📜 License

zigzag is free and open-source software distributed under an open-source license, which means you may use it, study it, modify it, and share it. See the license file in the repository for the exact terms.

Keywords: brother-skitch, embroidery, embroidery-digitizing, embroidery-software, machine-embroidery, macos, mcp, model-context-protocol, rust, svg, vector-editor, windows