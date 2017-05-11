# Introduction

**NOTE that this tutorial is for those who are already familiar with doing assembly programming with 8086 in Proteus. If you have any questions on any of them, please refer to other existing documents.**

Generally speaking, you need to perform the following steps to start C programming in Proteus.
1. Make a copy of your existing code
2. Install Digital Mars C
2. Delete your current code project
3. Create a new code project and select Digital Mars C as the compiler
4. Start coding in _main.c_ as you always do!

# Backup your files
**If you are starting a new project, please skip this step.**

Let us assume that you are half way through a project using assembly language. You have your current code, your schematic and many other things. Switching to C from assembly will significantly increase your coding efficiency. But at the same time, all your current code will be deleted.

As a result, you should make a copy of your project file (for Proteus 8.5 or above, codes are included in project files). Or maybe you can simply back up your assembly source code (as they will be discarded later).

# Install Digital Mars C Compiler
Digital Mars C is the compiler needed for C programming. It is usually not installed with Proteus, so you should download and install it yourself. You will be able to check the installation status of Digital Mars C and install it via the following steps:

First, switch to "Source Code" tab in Proteus(a blue terminal with 0101). Then you should see "System" on your tool bar. Click it and select "Compilers Configuration"

Scroll down to find Digital Mars C. See if it has been already installed. If not, click the "download" button. If everything works just fine, you shall find the "installed" status turns to "yes".

If the auto installation fails (it does fail very often!), you may may download the compiler manually by yourself. Unpack the downloaded files to your hard disk. After that, click the "Manual" button and point the directory to "[Digital Mars C folder]\bin".

# Delete your current code project
If you have your own code in your Proteus project, you should have backed them up already in step 1. Now it's time to delete them. Deleting your code is necessary if you want to switch between compilers in Proteus.

Switch to "source code" tab, right click on "8086(U1)" or something like this. Select "Delete Project", there will be a warning "Your current project will be deleted." Select "yes" and your code project will be deleted.

# Create a new code project
After deleting your current source code, the next step is to create a new code project with Digital Mars C. Right click on the 8086 chip in your Schematic window, and select "Edit source code". Proteus will automatically guide you to create a new code project.

When you see "New Firmware Project" window, select "Family-8086, Controller-8086, Compiler-Digital Mars C, Create quick start files-yes", and then "Confirm" to create the new project. Later you should see the two source files automatically generated:

* _rtl.asm_: An assembly file for basic configuration and debug. Please leave it as it is.
* _main.c_: A .c file. You can put your c code here.

# Start coding!
You can put your code in _main.c_, or add other .asm or .c or .h files like you always do in other projects.

Here is some tips for beginners:
1. You can write any assembly code in a .c file like this:
```assembly
__asm
    {
        MOV AX, 01h
        OUT AX, BX 
    }
```

2. In Digital Mars C, it seems that binary numbers are not supported. You may write decimals normally, or hex as 0xFF or 0FFh

2. For I/O purpose, you should write the code in assembly language. For other things like loops, conditions and algorithms, writing them in C is much more convenient.

3. Two very useful variable types:
    * unsigned int - 16 bytes, regarded as WORD
    * unsigned char - 8 bytes, regarded as BYTE

3. Any variables declared in C can be accessed directly in assembly.

4. For examples, you can refer to lab3 in this project. What's more, Proteus offers a sample project for you, and it includes more functions than my lab3. To open the sample project, go "File"->"Open sample project"->"VSM for 8086" in Category->"8086 Demo Board"