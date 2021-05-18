A TouchPortal plugin is deployed as a .tpp package. The `.tpp` extension is just a `.zip` file renamed.<br />
**Warning: The `Windows Native ZIP (Send to archive)` and `PowerShell CompressArchive` does not make `.zip` files that Touch Portal understand.**

### Manual

Publish to folder and zip the folder, rename the extension. Simple as that.

7Zip with it's defaults should work great for this.

In this package, you would like to have root folder, **don't** put you plugin files at root.<br />
```
.tpp
|-PluginName
  |-entry.tp
  |-PluginName.exe
  |-...
```
Theese files will be installed to `%appdata%\TouchPortal\plugins`, this is why you need that extra folder on root.
If you install your plugin, then the folder above should include a folder with the plugin name.

### GitHub Actions Pipelines

For github action pipelines, it would be something like _(using dotnet core type csproj)_:
```yaml
name: .NET

on:
  push:
    tags:
      - "v*"

jobs:
  build:

    runs-on: windows-latest

    steps:
    - uses: actions/checkout@v2
    - name: Setup .NET
      uses: actions/setup-dotnet@v1
      with:
        dotnet-version: 5.0.x
    - name: Restore dependencies
      run: dotnet restore
    - name: Build
      run: dotnet build --no-restore
    - name: Test
      run: dotnet test --no-build --verbosity normal
    - name: Publish
      run: dotnet publish -c Release -o publish\PluginName #Replace PluginName to something else.
    - name: Archive
      shell: bash
      run: 7z a -tzip "PluginName.tpp" "./publish/*" #Replace PluginName to something else.
    - name: Release
      uses: softprops/action-gh-release@v1
      if: startsWith(github.ref, 'refs/tags/')
      with:
        files: PluginName.tpp #Replace PluginName to something else.
      env:
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```
This will build, publish and create a package under Releases in github, every time you tag a commit with a tag starting on v. Ex. v1, v2, v3 etc.

This example is taken from [TouchPortal.Plugin.HotKey](https://github.com/oddbear/TouchPortal.Plugin.HotKey/actions) and [TouchPortal.Plugin.AudioMonitor](https://github.com/oddbear/TouchPortal.Plugin.AudioMonitor/actions).<br />
And therefor uses `windows-latest`, but you can use linux if you want. Feedback and other suggestions are welcome.