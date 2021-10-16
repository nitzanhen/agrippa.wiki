# Table of contents

# ℹ️ General notes (about this document)
- Agrippa accepts option names in two formats: camel case and kebab case (for one-word names, the formats are the same).
- Camel case names should be used in `.agripparc.json`, and kebab case in the command line (though both formats are supported in both places, technically).
- The option headers listed below are all in camel case, i.e. how they would be used in a config. The command line (kebab case) variants can be found below the header, along with any aliases for the option.
- For each option, its accepted type, default value (where one exists), description and since which version it exists are described.


# Code options
> These are options related to the generated code, such as which props the generated component should accept. 

## props


## children
**Command-line usage**: `--children` <br/>
**Type**: `boolean` <br/>
**Default**: `false` <br/>

Whether the component is meant to have children or not. <br/>
If `true`, the `children` prop is included in the function params and the template JSX. <br/>
Also, in a Typescript project, the `children` option determines whether the component is typed as `React.VFC` (`false`) or `React.FC` (`true`).

The `children` option would usually be *used in the command line*.

**Since**: v1.0.0

## typescript
**Aliases**: `ts` <br/>
**Command-line usage**: `--typescript`, `--ts` <br/>
**Type**: `boolean` <br/>
**Default**: `true` if the CLI manages to find a `tsconfig.json` file, false otherwise.

## importReact (--import-react)
## exportType (--export-type)
## declaration
## memo


# Styling options
> These are options related to styling.

## --styling
## --stylingModule (--styling-module)

# File options
> These are options related to generated files.

## --baseDir (--base-dir)
## --dest (--destination)
## --allowOutsideBase (--allow-outside-base)
## --flat

# Miscellaneous options

## --postCommand (--post-command)
## --overwrite
## --debug

