# getTabCompletions -> Expect

Navigate to your getTabCompletions method.

It usually looks somewhat like this:

    return args.length == 1 ? getListOfStringsMatchingLastWord(args, server.getOnlinePlayerNames()) 
        : (args.length > 1 && args.length <= 4 ? getTabCompletionCoordinate(args, 1, targetPos) 
        : Collections.<String>emptyList());

Insert instead:

    return Parameters.expect()
        .next(...)
        .next(...)
        [...]
        .get(server, sender, args, pos);

Change your calls like so:

    getListOfStringsMatchingLastWord(collection) -> .next(collection)
    getListOfStringsMatchingLastWord(a, b, c) -> .any(a, b, c)
    getTabCompletionCoordinate() -> .to(MCE::xyz)

Look through MCE ('Expect Minecraft') and NaP ('Expect Native') for other shortcuts.

# getUsage() -> expect()

Let your command inherit from either CommandExpecting, SimpleCommand (or implement Expecting and override getTabCompletions to call Expecting.super). 

Override expect() by extracting everything except the final get() call from getTabCompletions.

You can now delete getTabCompletions and getUsage - those will call expect() from the superclass.
You might want to add description() calls after each expect call to describe the parameters further.

# String[] args -> Parameters

Navigate to your execute() methods. At the start, insert 

    Parameters parameter = Parameters.of(args, expect()::declare);
    // Note:: It's possible not to use expect() to declare your flags and aliases, but it saves you time.

Then, change your argument accesses like so:

    args.length > i ? args[i] : "Default Value" -> parameters.get(i).optional().orElse("Default Value")
    args[i] -> parameters.get(i).require()
    if (args.length < 3) throw new WrongUsageException() -> // Just delete these

    SomeObject object = SomeRegistry.get(args[i]); 
        if (object == null) throw new WrongUsageException() -> parameters.get(i).map(SomeRegistry::get).require();

    parseBlockPos(sender, args, i, center) -> parameters.get(i).to(MCP.pos(sender.getPosition(), center).require();

Look through MCP ('Parameters Minecraft') for other shortcuts.

# Ordered Parameters -> Named Parameters

If you are in any sort of similar situation to where I was, you will already have commands where the order of the parameters annoys you.

This assumes you have completed the previous steps.

Again, here's your change list:

    parameters.get(i) -> parameters.get("name")
    parameters.get(i).to(NaP::getBoolean).optional().orElse(false) -> parameters.has("name")
    
    expect.next(...) -> expect.named("name").next(...)
    expect.any(a, b, c) -> expect.named("name").next(a, b, c)
    expect.to(...) -> expect.named("name").to(...)
