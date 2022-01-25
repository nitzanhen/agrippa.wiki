This document lists and describes all options of `agrippa gen`.

## Table of Contents
- [General notes](#general-notes)
- [Code options](#code-options)
  - [props](#props)
  - [children](#children)
  - [typescript](#typescript)
  - [tsPropsDeclaration](#tspropsdeclaration)
  - [importReact](#importreact)
  - [exportType](#exporttype)
  - [declaration](#declaration)
  - [memo](#memo)
  - [reactNative](#reactnative)
- [Styling options](#styling-options)
  - [styling](#styling)
  - [stylingModule](#stylingmodule)
- [File options](#file-options)
  - [baseDir](#basedir)
  - [dest](#dest)
  - [allowOutsideBase](#allowoutsidebase)
  - [flat](#flat)
  - [separateIndex](#separateindex)
- [Miscellaneous options](#miscellaneous-options)
  - [postCommand](#postcommand)
  - [overwrite](#overwrite)
  - [debug](#debug)

# General notes
- Agrippa accepts option names in two formats: camel case and kebab case (for one-word names, the formats are the same).
- Camel case names should be used in `.agripparc.json`, and kebab case in the command-line (though both formats are supported in both places, technically).
- The option headers listed below are all in camel case, i.e. how they would be used in a config. The command-line (kebab case) variants can be found below the header, along with any aliases for the option
- For each option, the following information is described: its command-line usage, type, default value, description, how it should be used (through the config or in the command-line), and in which version it was added.
- The general rule of thumb for where an option belongs is this: if an option would be set for all or most components in a project, it belongs in the config. Otherwise, it should be used in the command-line.


# Code options
> These are options related to the generated code, such as which props the generated component should accept. 

## props

**Command-line usage**: `--props <value>` <br/>
**Type**: One of `ts`, `jsdoc`, `prop-types`, `none` <br/>
**Default**: `ts` if the `typescript` flag is `true`, `none` otherwise. <br/>

`props` determines which prop declaration/validation solution to generate. The possible values are:

- `ts`: Generate a Typescript interface for props (this requires the `typescript` option to be `true`).
- `jsdoc`: Generates JSDoc type hints for props (a `@typedef` and a `@type`).
- `prop-types`: Generates [prop-types](https://www.npmjs.com/package/prop-types) for props.
- `none`: Generate no props.

Note that the `typescript` flag *is required* for `props=ts`.  

This option would typically not be set for Typescript projects, as the `typescript` flag implies that `props` is `ts`. For Javascript projects, it should be set *through the config*.


## children

**Command-line usage**: `--children` <br/>
**Type**: `boolean` <br/>
**Default**: `false` <br/>

Whether the component is meant to have children or not. <br/>
If `true`, the `children` prop is included in the function params and the template JSX. <br/>
Also, in a Typescript project, the `children` option determines whether the component is typed as `React.VFC` (`false`) or `React.FC` (`true`).

The `children` option would usually be *used in the command-line*.

**Since**: v1.0.0


## typescript

**Aliases**: `ts` <br/>
**Command-line usage**: `--typescript`, `--ts` <br/>
**Type**: `boolean` <br/>
**Default**: `true` if the CLI manages to find a `tsconfig.json` file, false otherwise.

Whether to generate Typescript components. 
This option affects both the extension of the generated code file (`.tsx` in TS projects, `.jsx` in JS projects), and the code itself (mostly the type of the component and its props).

Unless explicitly set otherwise, this option sets `props` to `ts`.

The default search for a `tsconfig.json` file is sufficient to determine whether the project is a Typescript or JavaScript project in most cases, so in typical use-cases the `typescript` option need not be set, in the config or the command-line. In the rare cases that it does need to be set, it probably belongs *in the config*.

**Since**: v1.0.0

## tsPropsDeclaration
**Command-line usage**: `--ts-props-declaration` <br/>
**Type**: One of `'interface'`, `'type'` or `undefined`. <br/>
**Default**: `'interface'` if the `typescript` option is set, `undefined` otherwise.

For Typescript projects, whether to generate props as an interface or as a type.
For non-Typescript projects, this option is ignored (and set to `undefined` by default).

Using interfaces or types for props is typically a matter of convention, so this option would typically be set *in the config*.

**Since**: v1.4.0


## importReact 
**Command-line usage**: `--import-react` <br/>
**Type**: `boolean` <br/>
**Default**: `true` if the CLI manages to find a `tsconfig.json` file and it has a `jsx` field under `compilerOptions` with `react-jsx` or `react-jsxdev` as the value. `false` otherwise.

Whether to import React at the top of the component. <br/>
This should be set for newer projects, which use [the new JSX transform](https://reactjs.org/blog/2020/09/22/introducing-the-new-jsx-transform.html).

This option doesn't typically need to be set for Typescript projects, as the default test covers most cases. For Javascript projects, it should be set *in the config*.

**Since**: v1.0.0


## exportType

**Command-line usage**: `--export-type <value>` <br/>
**Type**: One of `named`, `default` <br/>
**Default**: `named`

Whether to export the component as a named export or a default export. <br/>
For more information about exports, consult [the MDN docs](https://developer.mozilla.org/en-US/docs/web/javascript/reference/statements/export#syntax).

This should typically be set *in the config*.

**Since**: v1.2.0


## declaration

**Command-line usage**: `--declaration <value>` <br/>
**Type**: One of `const`, `function` <br/>
**Default**: `const`

Whether to declare the component as a `const` with an arrow function, or as a `function` declaration.

```javascript
//const
const Component = (props) => { 
  // ...
} 

//function
function Component(props) {
  // ...
}
```

This should typically be set *in the config*.

**Since**: v1.2.0


## memo

**Command-line usage**: `--memo` <br/>
**Type**: `boolean` <br/>
**Default**: `false`

Generates a component as a `memo` component. <br />
For more info about `React.memo`, see [the React docs](https://reactjs.org/docs/react-api.html#reactmemo).

Note that **setting `memo` to true overrides the `declaration` option**.

Exmaple:
```javascript
import { memo } from 'react';

const Component = memo(function Component(props) {
  // ...
});
```

This should typically be set *in the command-line*.

**Since**: v1.2.0

## reactNative

**Command-line usage**: `--react-native` <br/>
**Type**: `boolean` <br/>
**Default**: `true` if `react-native` is a dependency in the project's `package.json`, `false` otherwise.

Generates a [React Native](https://reactnative.dev/) component.

> Note: this flag requires the `styling` flag to be either `react-native` or `none`.

Exmaple:
```javascript
import React from 'react';
import { View } from 'react-native';

export const ReactNativeButton = () => {
	
	return (
		<View></View>
	);
};
```

Since Agrippa's check is sufficient for a typical React Native project, this flag would typically need not be set by the user.

**Since**: v1.3.0


# Styling options
> These are options related to styling.

## styling

**Command-line usage**: `--styling <value>` <br/>
**Type**: One of `css`, `scss`, `jss`, `mui`, `react-native`, `none` <br/>
**Default**: `none`

Which styling solution to generate. The possible value are:
- `css`: Generates a `css` file.
- `scss`: Generates a `scss` file.
- `jss`: Generates a `useStyles` hook above the component with `react-jss`'s `createUseStyles`. For info see [the react-jss package](https://cssinjs.org/react-jss/?v=v10.8.0#jss-integration-with-react).
- `mui`: Generates a `useStyles` hook above the component with `material-ui`'s `makeStyles`. For more info see [makeStyles](https://v4.mui.com/styles/api/#makestyles-styles-options-hook). <br/> Note: this generates styles for `material-ui` v4.
- `react-native`: Generates a React Native [StyleSheet](https://reactnative.dev/docs/stylesheet). Added in v1.3.0.
- `styled-components`: Generates a `<ComponentName>.styles.ts` file, with a basic `styled-components` starter template. Added in v1.4.0
- `none`: Generates no styles.

This should typically be set *in the config*.

**Since**: v1.0.0

## stylingModule

**Command-line usage**: `--styling-module` <br/>
**Type**: `boolean` <br/>
**Default**: `true`

Whether to generate a scoped `module` stylesheet. This option is only relevant for `css` or `scss` styling, and will be ignored for other values. 

If you're using CSS or SCSS, and there's no explicit requirement *not* to use modules, **This is highly recommended!**

**Since**: v1.0.0


# File options
> These are options related to generated files.

## baseDir

**Command-line usage**: `--base-dir <value>` <br/>
**Type**: `string` (a path) <br/>
**Default**: The current working directory.

Path to a base directory which components should be generated inside of (directly or nested).

For more info, check out our guide on [Using baseDir and dest](https://github.com/NitzanHen/agrippa/wiki/Using-baseDir-and-dest).

This option should always be set *in the config*.

**Since**: v1.1.0


## dest

**Aliases**: `destination` <br/>
**Command-line usage**: `--dest <value>`, `--destination <value>` <br/>
**Type**: `string` (a path) <br/>
**Default**: `.`

`dest` allows the user to generate the component at a path relative to `baseDir`. It's mostly used to augment or modify the generation path in the command-line when creating the component itself.
`dest` is resolved *relative to `baseDir`*.

For more info, check out our guide on [Using baseDir and dest](https://github.com/NitzanHen/agrippa/wiki/Using-baseDir-and-dest).

This option should typically be used *in the command-line*.

**Since**: v1.1.0


## allowOutsideBase

**Command-line usage**: `--allow-outside-base` <br/>
**Type**: `string` (a path) <br/>
**Default**: The current working directory.

By default, Agrippa does not allow components to be specified outside `baseDir`. To allow this behaviour, set `allowOutsideBase: true` in the config or `--allow-outside-base` in the command-line.

For more info, check out our guide on [Using baseDir and dest](https://github.com/NitzanHen/agrippa/wiki/Using-baseDir-and-dest).

This option could be used *either in the config or the command-line*, depending on the use-case.

**Since**: v1.1.0


## flat

**Command-line usage**: `--flat` <br/>
**Type**: `boolean` <br/>
**Default**: `false`

By default, Agrippa generates a dedicated directory for the generated component; this directory has the same name as the component, and will contain the component file (as `index.tsx` or `index.jsx`), and the style file (if one is generated).

The `flat` option tells Agrippa to *not* generate a dedicated directory, and instead generate the component files directly at the resolved path. In this case, *the component file* will have the same name as the component; the style file, if generated, will have the same name.

This option could be used *either in the config or the command-line*, depending on the use-case.

**Since**: v1.1.0


## separateIndex

**Command-line usage**: `--separate-index` <br/>
**Type**: `boolean` <br/>
**Default**: `true`

In the `separateIndex` generation scheme, Agrippa creates one file for the component's code, and one `index` file, whose purpose is to allow importing exports from the component's directory elegantly (the import path can then be `<path>/<to>/<directory>/Component` instead of `<path>/<to>/<directory>/Component/Component`).

Without `separate-index`, Agrippa places the component's code directly in the `index` file.

The `separate-index` scheme improves the developer experience, and is therefore recommended.

> Note: the `flat` option overrides this flag.

**Since**: v1.3.0


# Miscellaneous options

## postCommand

**Command-line usage**: `--post-command <value>` <br/>
**Type**: `string` (command) <br/>
**Default**: none.

`postCommand` allows a custom command to be run after having generated a component. This allows for some cool functionality, such as opening an IDE at the newly generated files automatically or linting them.

For more information about how to implement a post command and some neat uses, check out the [Post Command cookbook 🍲](https://github.com/NitzanHen/agrippa/wiki/Post-Command-cookbook-%F0%9F%8D%B2).

This option would typically be used *in the config*, but can be used in the command-line if necessary.

**Since**: v1.1.0


## overwrite

**Command-line usage**: `--overwrite` <br/>
**Type**: `boolean` <br/>
**Default**: `false`

By default, Agrippa prevents the generation of a component over an existing components, to prevent a loss of code. `--overwrite` tells Agrippa to replace existing files, if any are found.

This option would typically be used *in the command-line*.

**Since**: v1.0.0


## debug

**Command-line usage**: `--debug` <br/>
**Type**: `boolean` <br/>
**Default**: `false`

The `debug` flag makes Agrippa print out additional debug information. It's quite useful when debugging.

This option would typically be used *in the command-line*.

**Since**: v1.0.0

