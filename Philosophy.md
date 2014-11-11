There are many great neural net programs available, some with extensive features and pretty user interfaces. Some of those programs contain upwards of 100,000 or more lines of code, and many dependencies on various libraries.

In contrast, neural2d is written using only standard C++11 and POSIX features. Threading is handled by the thread feature built into C++11, and by #pragmas for OpenMP, which a standard compiler will ignore if OpenMP is not available. The web server uses only POSIX sockets, which should be available with any modern compiler.

Neural2d contains fewer than 3000 lines of code. There's a header file with the main declarations, a .ccp file with the main() function, and everything else in a single file. A single person can get familiar with the workings of the neural net without having to dig through many files and graphics libraries and math libraries, etc.

Neural2d is meant for programmers who want to get their hands dirty with the code.

