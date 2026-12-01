# HaikUI Studio

### Design · Build · Run

**Version 3.0.0 | OzDroid Software**

HaikUI Studio is a native development environment for Haiku OS that simplifies user interface development through a declarative Domain-Specific Language (DSL).

Inspired by modern declarative UI frameworks, HaikUI Studio allows developers to design interfaces, preview layouts and generate native C++ applications without manually writing extensive UI construction code.

## Key Features

- Declarative, human-readable UI language.
- Integrated syntax-highlighted DSL editor.
- Interactive interface preview.
- Native C++ source code generation.
- Vertical and horizontal layout containers.
- Tabbed interfaces and multi-page wizards.
- Standard Haiku controls, data grids and hierarchical tree views.
- Custom shapes, colours, images and Font Awesome icons.
- Automatic C++ event handler generation.
- Generated Makefile and supporting widget files.
- Optional Visual Studio Code language extension.

## A Simple Example

```text
Window title:'Hello HaikUI'
    .width:'400'
    .height:'150'

    VStack
        .padding:'10'
        .spacing:'10'

        Label label:'Hello, HaikUI !'
            .font:'Noto Sans, Regular, 24'
            .align:'center'

        Button label:'Greet!'
            .onClick:'Greet'
            .align:'center'
    End
End
```

HaikUI Studio transforms this declaration into a native Haiku interface and generates the corresponding C++ source code.

## Development Workflow

1. **Design** — Write your interface using HaikUI DSL.
2. **Preview** — Render the interface within HaikUI Studio.
3. **Generate** — Export the native C++ project.
4. **Implement** — Add application logic to the generated event handlers.
5. **Build** — Compile using Genio or the Haiku C++ toolchain.
6. **Run** — Launch your standalone native Haiku application.

Generated applications do not require HaikUI Studio to be running.

## Downloads

All distribution files are available from the [Releases](https://github.com/ozdroidsoftware/HaikUI-Studio/releases) page.

| Release asset | Description |
|---|---|
| HaikUI Studio HPKG | Native Haiku application installer |
| Samples ZIP | 16 DSL examples and supporting image resources |
| HaikUI DSL VSIX | Optional Visual Studio Code extension |
| User Guide | Illustrated installation and development guide |
| DSL Reference Guide | Language syntax, controls and modifiers |
| Cookbook | Practical DSL and C++ development recipes |

## System Requirements

- Haiku OS x86_64.
- Haiku C++ development toolchain for compiling generated applications.
- Font Awesome fonts for icon-based examples.
- Genio IDE (optional).
- Visual Studio Code 1.85.0 or compatible newer version (optional).

## Installation

1. Download the HaikUI Studio HPKG.
2. Open the package in HaikuDepot.
3. Install HaikUI Studio.
4. Launch HaikUI from the Deskbar Applications menu.
5. Install Font Awesome through HaikuDepot if required.

## Sample Applications

The supplied collection demonstrates a range of interface designs, including:

- HelloHaikUI — Getting started.
- KitchenSink — Comprehensive widget demonstration.
- Haberdashery — Styled controls and icons.
- NetWiz — Multi-page network wizard.
- EmployeeOnboarding — Complex data entry interface.
- KeyGen — Utility application interface.
- APOD — Image viewer interface.
- Buttons_Events — Event handling.

Extract the Samples ZIP into your Haiku home directory, preserving the following directory structure:

```text
/boot/home/cookbook samples/
    img/
    HelloHaikUI.txt
    KitchenSink.txt
    ...
```

## Visual Studio Code Integration

The optional HaikUI DSL extension provides syntax highlighting for developers who prefer editing DSL files in Visual Studio Code.

Install the supplied VSIX using the **Install from VSIX…** command in the Extensions view.

Files with `.hui` and `.haikui` extensions are recognised automatically. For `.txt` samples, select HaikUI as the language mode manually.

## Documentation

Three complementary documents accompany the release:

- **User Guide** — Installing and operating HaikUI Studio.
- **DSL Reference Guide** — Supported language elements, attributes and modifiers.
- **Cookbook** — Practical interface development patterns and C++ examples.

## Feedback

Suggestions, bug reports and feature requests are welcome through [GitHub Issues](https://github.com/ozdroidsoftware/HaikUI-Studio/issues).

## About

HaikUI Studio is developed by **OzDroid Software**.

Designed for Haiku. Built for developers.

Copyright © 2026 Claudio Olivera — OzDroid Software.

All rights reserved.
