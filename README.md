Project Overview
This folder has my work for OS Assignment 2. It shows basic C programming on Linux, including making a new process with fork(),
putting code in more than one file and linking them together, checking shared libraries with ldd, and building programs with a Makefile.
What Each File Does
process_creation.c: Uses fork() to create a child process from a parent process, and prints both process IDs using getpid().
file1.c & file2.c: Splits a program into two files. file1.c makes the hello() function, and file2.c calls hello() inside main(). They are compiled and linked together into one
program (output_program).
simple_program.c: A small program used with ldd to see which shared libraries the system loads when the program runs.
answers.txt: Has my written answers explaining the Lab 5 code examples, what the linker does (joins code pieces into one program),
and what the loader does (loads the program and libraries into memory to run).
Makefile: Lets you build (make all), run (make run), and clean up (make clean) the programs with simple commands.
LICENSE: An open-source license (like MIT) for the project.
