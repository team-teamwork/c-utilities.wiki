Provides a set of logging macros and supplies a macro for debug messages that are easily discarded. 
These are valuable during the development process. All logging occurs on `stderr`.  

In these examples the source code in [logger.c](https://github.com/team-teamwork/c-utilities/blob/master/logger.c) is the program that was compiled and executed.
To view the source for the macros themselves check [logger.h](https://github.com/team-teamwork/c-utilities/blob/master/logger.h).

To show debug messages compile using the `-DEBUGMSG` flag,

    gcc -std=c99 -DEBUGMSG logger.c -o logger

Running the program then yields the following output,

    logger.c:5 in function: "main" errno: "None" [ERROR] Something horrible happened
    logger.c:6 in function: "main" errno: "None" [WARN] We can recover from this
    logger.c:7 in function: "main" errno: "None" [INFO] I think you should know this
    logger.c:8 in function: "main" errno: "None" [DEBUG] This is only during development
    logger.c:10 in function: "main" errno: "None" [INFO] All logging macros works with variables
    logger.c:12 in function: "main" errno: "Resource temporarily unavailable" [ERROR] Operation would block!

Meanwhile, compiling without the aforementioned flag yields

    logger.c:5 in function: "main" errno: "None" [ERROR] Something horrible happened
    logger.c:6 in function: "main" errno: "None" [WARN] We can recover from this
    logger.c:7 in function: "main" errno: "None" [INFO] I think you should know this
    logger.c:10 in function: "main" errno: "None" [INFO] All logging macros works with variables
    logger.c:12 in function: "main" errno: "Resource temporarily unavailable" [ERROR] Operation would block!