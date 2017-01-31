## Dependent Add-ins/Repos

The Military Tools addin repo creates a **combined** add-in from components from several other repos (these are referred to as the "**component** add-ins/repos").

Currently these component repos are:

* [coordinate-conversion-addin-dotnet](https://github.com/Esri/coordinate-conversion-addin-dotnet)
* [distance-direction-addin-dotnet](https://github.com/Esri/distance-direction-addin-dotnet)
* [military-symbol-editor-addin-wpf](https://github.com/Esri/military-symbol-editor-addin-wpf)
* [visibility-addin-dotnet](https://github.com/Esri/visibility-addin-dotnet)

## Design Information

### Pro Add-in Design

The Pro combined add-in design is straight-forward and uses the Pro SDK's ability to combine and configure controls in the add-in project's [DAML file](https://github.com/Esri/arcgis-pro-sdk/wiki/ArcGIS%20Pro%20DAML%20ID%20Reference). 

See the Pro add-in [project folder](https://github.com/ArcGIS/military-tools-desktop-addins/tree/dev/source/MilitaryToolsForArcGISPro
) and [DAML file](https://github.com/ArcGIS/military-tools-desktop-addins/blob/dev/source/MilitaryToolsForArcGISPro/Config.daml) for more information

#### Adding New Components to the Pro Add-in

To add new or additional components:

1. Add the Visual Studio project to the `MilitaryToolsForArcGISPro` **solution** 
2. Include the new assembly in the `MilitaryToolsForArcGISPro` **project** references
3. Edit the Config.DAML to add the new control (IMPORTANT NOTE: Be careful to use the fully-qualified `className` for the control you are adding)

### ArcMap Add-in Design

The ArcMap combined add-in design is slightly more involved than the Pro design above. This is because the controls referenced in the ArcMap add-in are required to exist in the same project. For this reason, proxy classes must be created to wrap any component controls external to the add-in assembly. For more information, see an example of a [proxy class for a tool control.](https://github.com/ArcGIS/military-tools-desktop-addins/blob/dev/source/MilitaryToolsForArcMap/ddMapTool.cs)    

#### Adding New Components to the ArcMap Add-in

To add new or additional components:

1. Add the Visual Studio project to the `MilitaryToolsForArcMap` **solution** 
2. Include the new assembly in the `MilitaryToolsForArcMap` **project** references
3. Create a proxy class/file to wrap the new control (IMPORTANT NOTE: The proxy class will subclass the original, component-level class/control)
4. Edit the Config.esriaddinx to add the new control by referencing the proxy class 

## Design Alternatives
 
### Single Repo or Multiple Repos for Add-ins

This repo aggregates several other component add-in repos to create a combined, single add-in toolbar. This approach has the following benefits and drawbacks:

Benefits:
* The component repos can be released and integrated independently for users who only require that capability
* The component repos can be smaller and more focused 
* The component repos can evolve independently
* The component repos can be managed separately 

Drawbacks:
* This somewhat complicates the building and the design of the combined add-in (particularly for ArcMap)

### GitHub Add-in Dependencies

The repo assumes a particular folder structure exists for the combined repos. Each of the repos should exist at the same root folder (this is normally true for all cloned GitHub repos). Git Submodules were not used to simplify automating builds and building from the latest "Dev" branch. The assumed folder structure is:

```
{Github Clone Location}
+---military-tools-desktop-addins ( <-- This repo )
+---coordinate-conversion-addin-dotnet
+---distance-direction-addin-dotnet
+---military-symbol-editor-addin-wpf
+---visibility-addin-dotnet
```
