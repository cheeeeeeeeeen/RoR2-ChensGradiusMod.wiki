# Mod API
This wiki will contain useful API if ever a mod creator also wants their custom entities to be supported with the Options/Multiples. Just add this mod as a dependency (either hard or soft), and add this mod's DLL file as a project dependency. If you have questions, contact [**Chen**](https://github.com/cheeeeeeeeeen/RoR2-ChensGradiusMod#contact--support).

To start, click [here to head on over to the **API Documentation**](https://cheeeeeeeeeen.github.io/RoR2-ChensGradiusMod/).

Please do not mind the page names of the wiki. Just read the contents as they are more readable. The documentation is powered by [DefaultDocumentation](https://github.com/Doraku/DefaultDocumentation).

### References
The mod itself uses the API to implement the **Beam Drone** (`LaserDrone1`) which is a custom entity along with its custom attack (`FireLaser`). This custom drone also has Option Support. Use it for reference on using the API.
- Setting up the drone using the provided `DroneCatalog`
```csharp
myCustomDronesList = DroneCatalog.Initialize("com.awesomemod.guid", someConfigFile);
DroneCatalog.SetupAll(myCustomDronesList);
```
- Creating a custom drone class by inheriting `Drone`
```csharp
public class MyCustomDrone : Drone<MyCustomDrone>
```
- Accessing the instance of the singleton drone class
```csharp
// This will only work after DroneCatalog.Initialize() is done
MyCustomDrone drone = MyCustomDrone.instance;
drone.enabled; // true or false
```
- Always use the base method when implementing the available virtual methods
```csharp
protected override void SetupConfig()
{
    base.SetupConfig();
    // other code
}

// For PostSetup, it is ideal to call the base method last
protected override void PostSetup()
{
    // other code
    base.PostSetup();
}
```
- Executing code for all the Options of a drone
```csharp
GradiusOption.instance.FireForAllOptions(droneBody, (option, behavior, target) =>
{
    new BulletAttack
    {
        owner = droneBody.gameObject,
        weapon = option,
        // remember to multiply damageMultiplier so that the config option for GradiusOption is respected for your custom drone
        damage = damage * coefficient * GradiusOption.instance.damageMultiplier,
        force = force * GradiusOption.instance.damageMultiplier, // do the same for force
        // other initialization here
    }.Fire();
});
```