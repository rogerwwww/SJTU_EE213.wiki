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

Firstly, switch to "Source Code" tab. Click "System" on your tool bar, and select "System Configurations"

Scroll down and find Digital Mars C. If there is a directory after "Digital Mars C", it means that the compiler has been already installed.

If the directory is blank, you should install the compiler yourself. You may download the Digital Mars C and install it automatically by clicking "download".

If that fails, you may download the compiler yourself on your disk and point the directory manually to the folder.

_to be continued_