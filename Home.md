Welcome to the CommandPattern wiki!

Here there are 2 implementations of the Command Pattern in Java, thanks to wikipedia.

https://en.wikipedia.org/wiki/Command_pattern

The pre-Java 8 version has no usage of lambdas, which means it requires wrapper command classes that implement the Command interface:
~~~~Java
class SwitchOffCommand implements Command {
    private final Light light;

    public SwitchOffCommand(Light light) {
        this.light = light;
    }

    @Override // Command
    public void execute() {
        light.turnOff();
    }
}
~~~~

In Java 8 and above that class is not necessary, and is like this:
~~~~Java
//instead of this which requires another class:
//Command switchOn = new SwitchOnCommand(lamp);

//We use:
Command switchOn = lamp::turnOn;
//thus using the method directly
~~~~