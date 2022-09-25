First, download and install [[VS Code|https://code.visualstudio.com/]].

Second, install the following extensions (which should be recommended):

* ZipFS
* Vue Language Features (Volar)

Finally, [[enable Yarn PnP integration|https://yarnpkg.com/getting-started/editor-sdks#vscode]]:

1. Hit CTRL+SHIFT+P > "Select Typescript version"
2. Select "Use workspace version"

## Updating Yarn SDKs

The roster uses a special feature of yarn to manage dependencies: Yarn Plug n Play (Yarn PnP). This is an alternative method for storing dependencies that completely bypasses the traditional `node_modules` location. As such, VS Code has no idea what's going on and throws red squiggles around all imports. To solve this, we periodically need to run the following command and check in any resulting code changes:

```
$ yarn dlx @yarnpkg/sdks vscode
```