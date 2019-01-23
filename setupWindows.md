# Setup for Windows

On Windows, you will have to install the compiler. This can be done by installing the [Microsoft Windows SDK](https://developer.microsoft.com/pt-pt/windows/downloads/windows-10-sdk) or [MingW](http://www.mingw.org/), both of which come with a C++ compiler. Also, some IDEs install the required tools. You can use [Visual Studio](https://www.visualstudio.com/), [NetBeans](https://netbeans.org/features/cpp/), [Eclipse](http://www.eclipse.org/downloads/packages/eclipse-ide-cc-developers/oxygen1a), [CodeBlocks](http://www.codeblocks.org/), there are a plentitude of choices. And of course, you can also develop in a text editor and then compile the code on the command line.

## Setup MinGW for Windows

1. Download the installer [here](https://sourceforge.net/projects/mingw/?source=typ_redirect)
2. Run the installer
3. On the first step look at the installation directory. You can customize it but you will need to remember it later on. Click **Continue**
![](https://i.imgur.com/vlVZxYr.png)
4. The download and installation process will start
5. Then you will see **MinGW Installation Manager** window. On the left side panel, browse through **All Packages** > **MinGW** > **MinGW Base System** > **MinGW Compiler Suite**. Next, on the right side panel check all the boxes with the description **The GNU C Compiler**. Finally, on the top bar, click **Installation** and **Apply**. Wait until it completes.
![](https://i.imgur.com/fS4KAHy.png)
![](https://i.imgur.com/XcsGmt7.png)
6. Now you need to configure environment variables. This is optional, but it makes easier to compile programs. You can specify the compiler directory everytime you compile code, which by default is `C:\MinGW\bin\gcc.exe`. However, after this process, you can run the compiler by simply typing `gcc` on the console. To edit Windows environment variables, go to **System** > **Advanced System Settings** > **Environment Variables**. A new window will pop up. On the first box, user variables, double-click on **Path** variable. Next, add a new entry with MinGW installation directory including the bin folder. If you used the default location, the path is **C:\MinGW\bin**. Close all the windows clicking **OK**.
![](https://i.imgur.com/d6V6mln.png)
7. Let's test if the configuration was successful. Open the command prompt and type `gcc --version`. You should get an output like below. 
![](https://i.imgur.com/2sC5KYq.png)
