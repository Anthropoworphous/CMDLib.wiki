there is two ways you could register your commands

# 1. Create a instance of the class and pass it into the register
> First we'll need a command to register
```java
  @Command
  public static class Cmd1 extends CMD { /*command stuff*/ }
```
> Now we could create a instance of it and pass it into the register
> I recommend doing this in your main class's `onEnable()` method, so you could get your plugin's instance easily
```java
    //in the JavaPlugin thing
    @Override
    public void onEnable() {
        CMDRegister.registerCMD(new Cmd1, this);
    }
```
> This is it, the command is now registered


# 2. Register all command in a package
> Ever wondered what are those `@Command` for?
> Well, this is it, it's used for the API to recognize it as a command
> Just put `@Command` before the class that's extending the CMD class
> You'll need to shade the CMDLib into your project to use this though
> For example
```java
    @Command
    public static class Cmd1 extends CMD { /*command stuff*/ }
```
> And now for the actual registering part
> You'll still have to tell the API where all the command is, with package path
> Package path is the thing that should be at the top of your code
```java
    package com.github.anthropoworphous.commands;
    //...
```
> Copy the path (without "package" and the semicolon) and now we use the same register method
> I still recommend doing this in your main class
```java
    @Override
    public void onEnable() {
        CMDRegister.registerCMD(this, "com.github.anthropoworphous.commands")
    }
```
> This is it, all commands in the package "com.github.anthropoworphous.commands" is now registered