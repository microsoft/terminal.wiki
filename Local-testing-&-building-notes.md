# Validating schema changes

1. Open the schema in VsCode, and some test json file in another pane.
2. Add the following to the top of the file
   ```json
    "$schema": "file:///Users/migrie.REDMOND/dev/public/terminal/doc/cascadia/profiles.schema.json",
   ```
   But, you know, with your actual `path/to/the/terminal`. Use this instead of the `https` one that points at the one in `main`. 
3. I'd recommend getting rid of your profiles and actions, just in case. I constantly have deprecated and experimental things in my settings that have never merged. 
4. There's a button at the botton of VsCode which is VERY useful:

   ![image](https://user-images.githubusercontent.com/18356694/211921836-27d54a45-00cc-41c7-9b00-77228969eba8.png)

   That'll help you reload the schema in the editor when you make changes. 


# Manually test different Terminal branding locally

Place this in `Directory.build.props` in the solution root

```xml
<?xml version="1.0" encoding="utf-8"?>
<Project DefaultTargets="Build" xmlns="http://schemas.microsoft.com/developer/msbuild/2003">

  <PropertyGroup Label="Branding">
    <!-- For testing purpose: manually change the branding of the Terminal you build -->

    <!-- <WindowsTerminalBranding>Preview</WindowsTerminalBranding> -->
    <!-- <WindowsTerminalBranding>Release</WindowsTerminalBranding> -->

    <!-- Not settings one of the above will default to "dev" -->
  </PropertyGroup>
</Project>

```