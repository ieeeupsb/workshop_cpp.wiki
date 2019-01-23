# Stages of C++ Program Development

## Typical C++ Develop Environment

In order to develop a program in C++, we have 6 steps:

1. **Creating a Program:** This phase consists of **editing a file** with an editor program. You type a C++ program (referred to as source code).
2. **Preprocessing:** In this phase, you give the command to **compile** the program. In a C++ system, a preprocessor program executes automatically before compilation. The preprocessor obeys commands known as **preprocessor directives**, which normally indicate that certain manipulations are to be performed on the program before compilation. These manipulations often include other source code files.
3. **Compiling:** The compiler translates the C++ program into machine-language code or **object code**.
4. **Linking:** Usually, C++ programs contain references to functions and data defined elsewhere, such as in the **Standard Template Library** or your own private libraries. The object code produced by the compiler may contain "holes" due to these missing parts, so the **Linker links the object code with the code from the missing functions to produce an executable program**.
5. **Loading:** Before a program can be executed, it must first be **placed in memory**, and this is done by the **loader**, which **takes the executable image from disk and transfers it to memory**.
6. **Execution:** Finally, the computer, under the control of its CPU, **executes the program** one instruction at a time.

## What do you need to develop a program in C++?

Considering the steps mentioned above, you need some software to create C programs. There are a couple options to choose from, and when you boil it down it's just a matter of personal preference.

### Compiler + Text Editor

For simple C++ programs and for begginers, this is probably the fastest and easiest way, but usually requires some familiarity with the command line. The text is written in a code editor (there are several powerful code editors) and then the compilation process is manual, i.e, you invoke the compiler and tell it which files are to be compiled. This doesn't require installing IDE's which take several disk space, doesn't require the developer to master the IDE (study it's features, configure it, etc), and it's a more universal method. If you want to program on any computer, as far as it has a decent text editor and compiler for C++, you are set and ready to go.

- Visual Studio Code
- Atom
- Sublime Text
- Notepad++
- Nano (no GUI)
- Vim (no GUI)
- ...

### IDEs (Recommended for the Workshop)

An IDE (Integrated Development Environment) is software that helps you write code, offering code completion, code suggestions, and other neat stuff (note that some code editors, with additional extensions/plugins, also offer those neat perks). It usually has a built-in compiler, so running or debugging your program requires one click. An IDE might be useful when developing large projects. It's also worth mentioning that you can use the first approach and still access tools for debugging, however that is typically done in a terminal which is not very user friendly at first (`gdb` and `valgrind` are examples to extremely useful and powerful tools for C developers).

- CodeBlocks (Lightweight)
- Visual Studio (User friendly but very heavy)
- CLion
- Eclipse
- ...

### Compilers

Probably the most well-known C++ compilers are g++ (GNU C++ Compiler) and CLang which has support for C++, however, there are many more.

Below you can find instructions to install a C++ compiler on Windows and some Linux distros. MacOS seems to have CLang installed.

1. [Setup on linux](setupLinux)
2. [Setup on windows](setupWindows)
3. [Setup on MacOS](setupMacOS)