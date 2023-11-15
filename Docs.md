Welcome to the TinyLib wiki!

# Implementation

**Step 1:** Import using maven or gradle
<br>
You can see the latest version [here](https://github.com/teraprath/TinyLib/releases/latest).

## Using Maven

````xml

<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>
````

````xml

<dependency>
    <groupId>com.github.teraprath</groupId>
    <artifactId>TinyLib</artifactId>
    <version>VERSION</version>
</dependency>
````

## Using Gradle

````groovy
repositories {
    maven { url 'https://jitpack.io' }
}
````
````
dependencies {
    implementation 'com.github.teraprath:TinyLib:VERSION'
}
````
# TinyConfig
1. Create a new class and extends `TinyConfig`:
````java
public class TestConfig extends TinyConfig {

    private String greeting;

    public TestConfig(JavaPlugin plugin, String fileName) {
        super(plugin, fileName);
    }

    @Override
    public void onLoad(FileConfiguration config) {
        this.greeting = config.getString("greeting");
    }

    public String getGreeting() {
        return this.greeting;
    }

}
````

2. Initialize the config in your plugin's `onEnable()` method:
````java
public final class TestPlugin extends JavaPlugin {

                                                 //plugin  file name (without .yml extension)
    private final TestConfig config = new TestConfig(this, "config");

    @Override
    public void onEnable() {
        config.init();
        getLogger().info(config.getGreeting());
    }
}
````
3. Create a default `.yml` file in your ressources folder:
````yaml
greeting: Hello World!
````
That's it. You've created a new config file.

# Multi Language
1. Create a new instance of `MultiLanguage`
````java
public final class TestPlugin extends JavaPlugin {
    
    private MultiLanguage language;

    @Override
    public void onEnable() {        // plugin   folder   fallback locale
        this.language = new MultiLanguage(this, "lang", "en_us").init();
    }
}
````
2. Create a default `.yml` file for your fallback locale in your ressources folder:
````yml
your_text: "Some text"
another_text: "..."
````
3. Send message to player. The message will be loaded in the client's language (if a file for this language exists).
````java
String message = language.getMessage(player, "your_text");
player.sendMessage(message)
````
Congratulations! Multi Language is now supported in your plugin. You can add new language files in your folder.

# MySQL

## Connect to database
1. Create a new class and extend `SQLAdapter`.
````java
public class TestAdapter extends SQLAdapter {

    public TestAdapter(JavaPlugin plugin, SQLAuth auth) {
        super(plugin, auth);
    }

    @Override
    public void onConnect() {
        plugin.getLogger().info("MySQL connected.");
    }

    @Override
    public void onDisconnect() {
        plugin.getLogger().info("MySQL disconnected");
    }
}
````
2. Create a new instance of your new class and `SQLAuth`. Connect to your database using the `connect()` method:
````java
public final class TestPlugin extends JavaPlugin {

    private TestAdapter adapter;

    @Override
    public void onEnable() {

 
        SQLAuth auth = new SQLAuth("localhost", 3306, "database", "user", "password");
        this.adapter = new YourAdapter(this, auth);

        this.adapter.connect();

    }

    @Override
    public void onDisable() {
        this.adapter.disconnect();
    }
}
````
## Basic API
```java
.connect();
.disconnect();
.commit(statement);
.exists("tableName", "primaryKey"); // Check if row exists
.query(statement);
```
You're done!
## Tables & Columns
````java
public class YourAdapter extends SQLAdapter {

    public YourAdapter(JavaPlugin plugin, SQLAuth auth) {
        super(plugin, auth);
        addTables();
    }

    private void addTables() {

        // Create new table
        SQLTable table = new SQLTable("tableName");

        // Create columns
        SQLColumn uuid = new SQLColumn("uuid", SQLDataType.VARCHAR).setParameter(36).setNotNull(true);
        SQLColumn coins = new SQLColumn("coins", SQLDataType.INT).setDefaultValue(0);

        // Add Columns to table
        table.addColumn(uuid).addColumn(coins).setPrimary("uuid");

        // Add table to database
        addTable(table);
    }
}
````
## Insert
````java                    // Values
adapter.insert("tableName", Objects...);

// Example

public void onJoin(PlayerJoinEvent e) {
    Player player = e.getPlayer();
    UUID uuid = player.getUniqueId();
    if (!adapter.exists("players", uuid)) {
        adapter.insert(uuid, 300, true);
    }
}

````
## Update 
````java
.update("tableName", primaryKey, "columnName", value);
````
## Query
````java
.getString("tableName", primaryKey, "columnName");
.getInt("tableName", primaryKey, "columnName");
.getDouble("tableName", primaryKey, "columnName");
.getFloat("tableName", primaryKey, "columnName");
.getDate("tableName", primaryKey, "columnName");
.getObject("tableName", primaryKey, "columnName");
...
````

## Asynchronous Processing
To process tasks asynchronously, use the following method provided by the Bukkit library.
```java
Bukkit.getScheduler().runTaskAsynchronously(plugin, task -> {
    // do stuff
});
```

# Utils
## TinyItem
You can simply create items using:
````java
ItemStack item = new TinyItem(Material.DIAMOND_AXE).setName("§cWarlord Axe").addEnchant(Enchantment.DAMAGE_ALL, 10).get();
````
````java
.setBaseItemMeta(ItemMeta)
.setBaseItemStack(ItemStack)
.setAmount(int)
.setName(String)
.setLore(String...)
.setType(Material)
.setUnbreakable(boolean)
.addEnchant(Enchantment, int)
.addItemFlags(ItemFlag...)
````
### TinySkull
To simply get a player skull you can do:
````java
ItemStack skull = new TinySkull("TerryGHG").get();
````
## TinyText
TinyText is a class to bring some text utilities to your plugin.
````java
TinyText text = new TinyText("Hello from TinyLib!");
````
### Placeholder
Now we can simply add placeholder:
````java
TinyText text = new TinyText("Hello %player%!");
text.value("player", player.getName());
````
... and send it to a player:
````
player.sendMessage(text.toString());
````
### Hex Colors
You can use color codes like `&d` and hex colors like `#ffffff` in your text!
Support colors in chat:
````java
@EventHander
public void onChat(AsyncPlayerChatEvent e) {
    e.setMessage(new TinyText(e.getMessage).toString());
}
````
Now regular color codes and hex colors will be supported in the player chat.