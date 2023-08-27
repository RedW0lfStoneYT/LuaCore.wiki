## Using the built in [RandomCollection\<E\>](https://docs.selenadevelopment.com/LuaCore/dev/selena/luacore/utils/RandomCollection.html) 
You can use this class for many things, for example you can use it for a rewards list for crates or block drops
### Example usage
With random seed
```java
RandomCollection<ItemStack> items = new RandomCollection<>(); // Initiate the collection with a random seed
items.add(5, new ItemStack(Material.STONE)) // Adds stone with a lower chance of getting chosen
        .add(10, new ItemStack(Material.REDSTONE)); // Adds Redstone with twice the chance of getting chosen
items.getRandom(); // Will return a random value based off the weights
```
With a set seed
```java
Random random = new Random(1234);
RandomCollection<ItemStack> items = new RandomCollection<>(random); // Initiate the collection with a set seed
items.add(5, new ItemStack(Material.STONE)) // Adds stone with a lower chance of getting chosen
        .add(10, new ItemStack(Material.REDSTONE)); // Adds Redstone with twice the chance of getting chosen
items.getRandom(); // Will return a random value based off the weights
```