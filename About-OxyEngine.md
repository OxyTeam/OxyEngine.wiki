**OxyEngine** is a cross-platform open-source game engine, focused on 2D development.

##Features

The engine is aimed at a wide variety of gaming platforms:
- Windows, MacOS X, Linux
- Android `(in development)`
- iOS `(in development)`
- PlayStation 4 `(in future)`
- XBox One `(in future)`

It includes such important elements as:
- Drawing textures, sprites, graphic primitives, text
- Playing sounds, music, support for popular audio formats
- Support for a variety of user input: keyboard, mouse, gamepad `(mobile and touch input in development)`
- Physical subsystem and resolution of collisions `(in development)`
- Ready-to-use network module `(in development)`

## Philosophy

When developing OxyEngine and all its components, we adhere to two basic principles: **Scalability** and ** Flexibility **.

### Flexibility

Many modern game engines are tightly tied to a specific architecture, for example, Entity-Component-System. This allows to solve some important architectural problems, but also creates new obstacles, which often lead to breaking other principles and resorting to crutches. In OxyEngine, you can use exactly what you need to resort to using only the necessary modules and tools. For example, if you have enough OxyPlayground and Python capabilities, you do not need to use OxyEngine in full volume and learn C #.

### Scalability

By scalability means the ability to make a simple mini-game more complex without experiencing technical difficulties. In addition, you can easily extend the functionality by connecting additional services (in development).

## Composition OxyEngine

OxyEngine consists of several components that you can use to develop different tasks:
- ** OxyEngine **: the engine itself, designed as a .NET library. It contains absolutely all basic modules for development, such as working with graphics, sound, physics and other basic modules. Python scripting, as well as other services are rendered separately.
- ** OxyEngine.Python **: Python frontend for scripting. Allows you to run scripts in Python.
- ** OxyPlayground **: This is a sandbox, created primarily for rapid prototyping, as well as for easy acquaintance with the basics of the engine without anything extra. It supports all OxyEngine functionality, however it supports only Python scripting.
- ** OxyEditor _ (in development) _ **: Unity-like visual editor that allows very convenient optimization of development processes, automating and simplifying such routine tasks as project assembly, content compilation, visual editor of scenes, objects, shaders, localizations , complete customization of the publishers and the project as a whole.

## MonoGame

OxyEngine is based on MonoGame, which means that you can also use the full power of MonoGame when writing code by connecting the appropriate namespace. If you do not have enough functionality in OxyEngine, but it is present in MonoGame, please let us know :)

More details you can find on ** [MonoGame official website] (http://monogame.net) **.

## Do you have any more questions?

Then ** [contact us] (mailto: andrewrublyov99@gmail.com) **, we will definitely answer them!