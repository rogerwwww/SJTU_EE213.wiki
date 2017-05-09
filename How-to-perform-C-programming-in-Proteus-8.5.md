# Introduction

**NOTE that this tutorial is for those who are already familiar with doing assembly programming with 8086 in Proteus. If you have any questions on any of them, please refer to other existing documents.**

Generally speaking, you need to perform the following steps to perform C programming in Proteus.
1. Make a copy of your existing asm files
2. Install Digital Mars C
2. Delete your current code project
3. Create a new code project and select Digital Mars C as the compiler
4. Start coding in main.c as you always do!

# Backup your files
Let us assume that you are half way through a project using assembly language. You have your current code, your schematic and many other things. Switching to C from assembly will significantly increase your coding efficiency, but at the same time, all your current code will be deleted. 

As a result, you should make a copy of your project file(for Proteus 8.5 or above codes are included in it) or maybe simply your assembly source code(they will be discarded later).

# Install Digital Mars C
Digital Mars C is the compiler needed for C programming. It is usually not installed with Proteus, so you should download and install it yourself. You will be able to check the installation status of Digital Mars C and install it by following the steps:

Firstly, switch to "Source Code" tab(a blue terminal with 0101). Then you should see "System" on your tool bar. Click it and select "Compilers Configuration"

Scroll down to find Digital Mars C. See if it has been already installed. If not, click the "download" button. If everything works just fine, you shall find the "installed" status turns to "yes".

If the auto installation fails, you may may download the compiler manually by yourself. After that, click the "Manual" button and point the directory to "[Digital Mars C folder]\bin".

_to be continued_