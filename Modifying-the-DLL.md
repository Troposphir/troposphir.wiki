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

### Multiplayer Server URL
The `Servers` class, in its `Awake` method, initializes the multiplayer servers available to the game:

```
if (NetworkEx.Type == NetType.Photon)
{
	string str = (!PhotonEx.USE_TCP) ? "5055" : "4530";
	servers.Add(new Data("USA", "photon.atmosphir.com:" + str, devModeOnly: false));
	servers.Add(new Data("AMAZON", "ec2-184-73-135-121.compute-1.amazonaws.com:" + str, devModeOnly: true));
}
```
This can be modified to point the game to a custom Photon server and make multiplayer work. At the moment, it's patched to a specific AWS server we used to run, but it has since been taken down. 

To run the server, you will need Photon Server version 2.6. Newer versions are not compatible, but other 2.x ones may work.