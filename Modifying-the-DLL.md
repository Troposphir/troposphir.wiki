Using tools [.NET Reflector](https://www.red-gate.com/products/dotnet-development/reflector/) (paid) or [ILSpy](https://github.com/icsharpcode/ILSpy) (free), you can decompile the `Assembly-CSharp.dll` and view the classes and (most of) the code that make up the game. Furthermore, using [Reflexil](http://reflexil.net/) you can patch the DLL with changes, generating a new, modified DLL.

## Known / Modified Variables

### Max Level Capacity
The `Map` class has a static property `maxCapacityPoints` that sets the maximum capacity that can exist in a level. This is broken up into three parts: CPU cap, Bandwidth cap and Physics cap. 

**Original Values**: 
- CPU: `1500000f`
- Bandwidth: `30f`
- Physics: `200f`

**Current Values (3x)**:
- CPU: `4500000f`
- Bandwidth: `90f`
- Physics: `600f`
