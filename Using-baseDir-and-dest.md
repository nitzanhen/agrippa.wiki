# Using --base-dir and --dest

Agrippa v1.1.0 adds the ability to set a base component directory, `baseDir`, as well as two additional flag that augment its behavior - `dest` and `allowOutsideBase`. 

This document describes those features and their usage.

## Basics

Most React project will have a directory for the app's different components, e.g. `./src/components`. When this is indeed the case, developers would most likely want to generate new components inside that directory (as a direct child or a in another, nested folder).

To save the developer from repeating themselves over and over, as well as enforce this behavior, `baseDir` exists. Agrippa expects it to be a relative path (as a string), and will generate components inside it. 

For example, if we have `{ baseDir: "./src/components", ... }` in `.agripparc.json`, and we call `agrippa gen top-bar`, Agrippa will create the directory `src/components/TopBar` with the `TopBar` component files inside it.

> The example above assumes `.agripprc.json` is located at the root of you project, in the same folder as `src`. More details about the way `baseDir` is resolved are written below.

For creating components in a subdirectory inside the base directory, use the `dest` option (or its full-name alias, `destination`). `dest` also expects a relative path, which will be resolved relative to `baseDir`. With the above setup, if we call `agrippa gen top-bar --dest ./common`, Agrippa will create the directory `src/components/common/TopBar` (again, with the `TopBar` component files inside it). This creation is done recursively, meaning that if a directory (e.g. `./common` in the example above) does not exist, it will be created as part of the component's generation.

`baseDir` is designed to be a constant flag, *specified in the config*; `dest` is designed to be *specified in the CLI* on a per-component basis. 

If you need to set `baseDir` through the CLI, use the `--base-dir` flag.

## How `baseDir` is resolved

`baseDir`'s value should typically be a relative path. It's resolved as such:
- If `baseDir` is not specified, the current working directory is taken.
- If `baseDir` is specified and an Agrippa config file (`.agripparc.json`) is present, `baseDir` is resolved relative to it. 
- If `baseDir` is specified and no Agrippa config file is found, `baseDir` is resolved relative to the project's `package.json` file, under the assumption that it marks the project's root; if no `package.json` file is found, the CLI exists with an error message.

Given that close to all React projects have a `package.json` file at their root directory, this means the CLI will seldom fail. If, for some reason, neither `agripparc.json` nor `package.json` are present in your project, don't use `baseDir` (`dest` will still work).

As for `dest`, if it is not specified, the base directory is not augmented, and component will be generated under `baseDir`.

## `allowOutsideBase`

Agrippa assumes that is `baseDir` is specified, the project's components generated should all be generated inside it (either as direct children or nested in additional folders). Therefore, when the final resolved path for the components (determined by resolving `dest` relative to `baseDir`) falls outside `baseDir`, Agrippa logs an error and exits. 

To override this behavior, i.e. to allow components to be generated outside `baseDir`, set `allowOutsideBase: true` in `.agripparc.json` (or include `--allowOutsideBase` in the CLI command for one-off cases).