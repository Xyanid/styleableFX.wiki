Currently the framework contains a SVGGroup which has the ability to load svg data from a file. The functionality to do so is provided within the [svgFX](https://github.com/Xyanid/svgFX) framework

In your FXML use the SVGGroup like this, note that you will need to import the group 
```xml
<?import de.saxsys.styleablefx.controls.SVGGroup?>
...
<SVGGroup fx:id="svgGroup" GridPane.halignment="CENTER" GridPane.rowIndex="1" GridPane.valignment="CENTER" />
...
```
In your CSS style there are different ways to configure the path to the svg file you want to load.

##### Direct link
This is a direct link to the svg file you want to load.
```xml
#svgGroup {
  -saxsys-svg-url: "D:\svg\maximize.svg";
}
```
##### Resource folder
This will look up the file in the path of the resource folder.
```xml
#svgGroup {
  -saxsys-svg-url: "svg/maximize.svg";
}
```