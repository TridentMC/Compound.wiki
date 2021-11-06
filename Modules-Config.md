The Config module for Compound provides a simple way to define configuration options for your mod.

To define a configuration for your mod using the Config module all you have to do is create a class and add fields that should be configurable by users. Once you have your configuration class annotate it with [`@ConfigType`](https://github.com/TridentMC/Compound/blob/1.17/src/main/java/com/tridevmc/compound/config/ConfigType.java) then annotate each field with [`@ConfigValue`](https://github.com/TridentMC/Compound/blob/1.17/src/main/java/com/tridevmc/compound/config/ConfigValue.java).

To start using your configuration you just have to create a new instance using [`CompoundConfig.of`](https://github.com/TridentMC/Compound/blob/1.17/src/main/java/com/tridevmc/compound/config/CompoundConfig.java#L82-L114)

For example this could be my config class:
```java
import com.tridevmc.compound.config.ConfigType;
import com.tridevmc.compound.config.ConfigValue;
import net.minecraftforge.fml.config.ModConfig;

@ConfigType(ModConfig.Type.COMMON)
public class CommonConfig {

    @ConfigValue(comment = "Common Integer")
    public int commonInt = 32;

    @ConfigValue(comment = "Common Double")
    public double commonDouble = 32.32D;

    @ConfigValue(comment = "Common Boolean")
    public boolean commonBoolean = false;

    @ConfigValue(comment = "Common String")
    public String commonString = "Thirty-Two";

}
```

Then to use this config I could create a static reference to an instance in my Mod like so:
```java
import net.minecraftforge.fml.ModLoadingContext;
import net.minecraftforge.fml.common.Mod;

import com.tridevmc.compound.config.CompoundConfig;

@Mod("testmod")
public final class TestMod {

    public static CommonConfig CFG;

    public TestMod(){
        TestMod.CFG = CompoundConfig.of(CommonConfig.class, ModLoadingContext.get().getActiveContainer());
    }
    
}
```

That's it, now a configuration has been defined and registered. Config reloads are automatically handled and applied to your config instance.

If there's a custom data type you need to serialize and de-serialize then much like the [[Network Module|Modules/Network]] you just need to implement [`IConfigObjectSerializer`](https://github.com/TridentMC/Compound/blob/1.17/src/main/java/com/tridevmc/compound/config/IConfigObjectSerializer.java) and annotate it with [`@RegisteredConfigObjectSerializer`](https://github.com/TridentMC/Compound/blob/1.17/src/main/java/com/tridevmc/compound/config/RegisteredConfigObjectSerializer.java)

If you need to apply minimum and maximum values to any ints, longs or doubles then you can annotate the field with [`@RangedInt`](https://github.com/TridentMC/Compound/blob/1.17/src/main/java/com/tridevmc/compound/config/RangedInt.java), [`@RangedLong`](https://github.com/TridentMC/Compound/blob/1.17/src/main/java/com/tridevmc/compound/config/RangedLong.java) or [`@RangedDouble`](https://github.com/TridentMC/Compound/blob/1.17/src/main/java/com/tridevmc/compound/config/RangedDouble.java) respectively.

For a full example of Compound Config in use please see [Molecule](https://github.com/TridentMC/Molecule/blob/1.17/src/main/java/com/tridevmc/molecule/config/MoleculeConfig.java)