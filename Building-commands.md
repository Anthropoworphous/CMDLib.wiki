This is a example for creating a command

```java
@Command
    public static class Cmd1 extends CMD {
        @Override
        public Boolean execute(CommandSender commandSender, Args args) { //this is the code that'll run when the command is triggered
            commandSender.sendMessage(String.valueOf(args.getInt(0) * args.getInt(1)));
            return true; //if return false the usage will be shown to the command sender, return false when the command some how failed
        }

        @Override
        public @NotNull String cmdName() {
            return "test1"; //this is used for the actual command trigger, to trigger this one you'd type "/test1"
        }

        @Override
        public @Nullable List<Connected> cmdLimiter() { //this is used for auto complete and limiting argument
            return List.of( //accept multiple tree if you want that, add null should allow the command to be triggered without argument
                    new Connected.FamillyTreeBuilder() //You don't have to use this but it's a lot easier
                            .add(new CMDLimiter<Integer>(ArgsType.INT) //set the first argument to integer
                                    .addLimits(6)) //the first argument have to be 6
                            .enter() //move to the second argument 
                            .add(new CMDLimiter<Integer>(ArgsType.INT) //set the second argument to integer too
                                    .addLimits(9)) //the second argument have to be 6
                            .exit() //go back to first argument 
                            .add(new CMDLimiter<Integer>(ArgsType.INT) //set the first argument to integer, this actually add another route
                                    .addLimits(4)) //this route require the first argument to be 4
                            .enter() //move to the second argument of this route
                            .add(new CMDLimiter<Integer>(ArgsType.INT) //set the second argument of this route to integer
                                    .addLimits(20)) //this route require the second argument to be 20
                            .build() //...build
            );
        }
    }
```