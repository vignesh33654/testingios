# Open Source Testing Context

This folder is a scratch space for interesting public/open-source projects that are worth running, previewing, modifying, or learning from.

## Folder Purpose

- Keep experiments separate from active client or personal app projects.
- Clone each interesting repo into its own subfolder.
- Preserve quick notes about what each project does and how to run it.
- Use this as a base when building something on top of an open-source idea.

## Current Projects

### BottomGradientShader

- Source: https://github.com/radiofun/BottomGradientShader.git
- Local folder: `BottomGradientShader`
- Type: SwiftUI + Metal iOS demo
- Xcode project: `BottomGradientShader/BottomGradientShader.xcodeproj`
- Scheme: `BottomGradientShader`
- Simulator used: iPhone 17
- Bundle ID from build: `minsang.BottomGradientShader`

Notes:
- The reusable shader view is `BottomAmbientLightView`.
- The visual demo/preview is `BottomAmbientLightDemoView`.
- To make the Simulator launch the preview-style demo, `BottomGradientShaderApp.swift` was changed to open `BottomAmbientLightDemoView()`.

## Suggested Workflow For Future Repos

1. Clone the repo into this `testing` folder.
2. Add a short entry under "Current Projects".
3. Record the run command, Xcode scheme, simulator/device, or dev server URL.
4. Note any local changes made to get the preview running.
5. If the idea becomes useful, fork it into a dedicated project folder later.
