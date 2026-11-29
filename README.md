Project Overview
This folder has my work for  Assignment 2, includes making a new process with fork(), putting code in more than one file and linking them all together, checking shared libraries with ldd, and building programs with a Makefile.s
What Each File Does
process_creation.c: We use  fork() to create a child process from a parent process, and then prints both process ID by using getpid().

File1.c and File2.c: We splitted the program into two files. File1.c makes the hello() function, and File2.c calls hello() inside main(). They are compiled and linked both together into one program (output_program).

Simple_program.c: A program used with ldd to see which shared libraries the system loads when the program is running.

answers.txt: Contains my answers explaining the Lab 5 code examples, what the linker does , and what the loader does.

Makefile: Lets you build (make all), run (make run), and clean up (make clean) the programs with simple commands.

LICENSE: An open-source license (like MIT) for the project.
