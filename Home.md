# Welcome to the styleableFX wiki!
The main idea of this library is to make styling of javaFX applications more easily. 

# Core intention
The core component is the StyleableAddtionBase and the IStyleabeAdditionProvider, these classes allows you to reuse the same styleable properties throughout different Nodes or Skins, so you do not need to copy and paste code.

# Example
So lets say you would want to extend a Pane and a Stackpane with the same styleable properties.

```
public class MyPane extends IStyleableAddtionProvider
{
...

...
}
```

