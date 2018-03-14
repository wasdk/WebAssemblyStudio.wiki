## Overview

This document contains the description of the WebAssembly Studio application architecture and main non-functional requirements that influence it. This is also a living document and will be evolved as the application progresses.

## General Representation

The application comprised of the client and server parts. The client part is a web application
that is designed to run on any modern browser (with enabled WebAssembly v1 functionality).
The server part is set of the micro-services, such as public gist storage or compilation
services.

The web application contains and can be logically split into several categories:

- Source code editor and preview
- File management
- Compilation services and utils
- Execution environment

The micro-services can be counted as the "compilation service and utils" category. Most of the
micro-services will be stateless and serve as helpers for the application whenever a web browser
cannot perform the certain functionality effectively.

The web application is built using [React](https://reactjs.org/) library to facilitate easy UI building
and better organize testing for it, see [Jest](http://facebook.github.io/jest/).

The application architecture currently is changing toward [Flux architecture](https://facebook.github.io/flux/docs/overview.html) to facilitate better testing.

The TypeScript is chosen as a primary programming language for the application. It is important that any existing and new code fully utilizes its type system. This also seamlessly integrates with React's JSX syntax.

The production code is translated to JavaScript and bundled using [Webpack](https://webpack.js.org/). That also allows to reduce load time and reduce published code size. The Webpack's [code spitting](https://webpack.js.org/guides/code-splitting/) capabilities allow delaying loading of portions of the application until they are needed.

### Source code editor and preview

The [Monaco Editor](https://github.com/Microsoft/monaco-editor) is used as an editor for the source code. The editor is additionally extended with support for such languages as WebAssembly Text (WAT) and Rust.

To preview well-known file type, their code is converted to text and/or HTML/CSS formats using:
- [Showdown](https://github.com/showdownjs/showdown) to preview Markdown (.md) files
- [Capstone.js](https://alexaltea.github.io/capstone.js/) to preview X86 code files
- [wabt](https://github.com/WebAssembly/wabt) to preview WebAssembly code

### File management

The source code is stored in a trivial in-memory file system and its lifetime is limited to a web browser session. However it is possible to export, and then import, the file's content to the server storage -- the fiddle micro-service.

### Compilation services and utils

Some operations require user code transformation or compilation. These operations are complex and may require CPU and memory resources. Some operations are available and can be run on the client (web browser side):
- [wabt](https://github.com/WebAssembly/wabt) to assemble and disassemble .wasm files
- [Binaryen](https://github.com/WebAssembly/binaryen/) to validate and optimize .wasm files
- [Clang format](https://github.com/tbfleming/cib) to format C/C++ files

Some operation are available via micro-services:
- [clang](https://github.com/yurydelendik/clang-heroku-slug) to build C/C++ files
- [rustc](https://github.com/yurydelendik/rust-heroku-slug) to build Rust files

### Execution environment

It is required to execute a user code in a sandboxed environment. The iframe is used to perform such operation to not interrupt functionality of the main application.

## Future Changes

It is planned to:
- move some of the micro-services to the [client side](https://github.com/wasdk/WebAssemblyStudio/projects/3)
- TBD

## Non-Functional Requirements

The currently architecture takes (or will take) in account following requirements:

|   | Requirement     | Current State  | Future Changes |
|:-:|------|--|--|
| 1 | Support low-bandwidth users | Large libraries not load is start time | |
| 2 | Responsive UI: main application thread shall not be block for more than 500 ms | N/A/ | |
| 3 | Privacy | Share users data only for certain functionality, e.g. during publishing a fiddle | |
