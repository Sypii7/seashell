# seashell
Window stable revshell written in C.


Compile for x64 bit systems
```bash
x86_64-w64-mingw32-g++ seashell.cpp -o turtle.exe -lws2_32 -mwindows
```

If you need a smaller binary and some evasion
```bash
x86_64-w64-mingw32-g++ seashell.cpp -o turtle.exe -lws2_32 -mwindows -Os -s -fno-ident -fno-asynchronous-unwind-tables -fno-exceptions -fno-rtti -static
```

Compile for x32 bit systems
```bash
i686-w64-mingw32-g++ seashell.cpp -o turtle.exe -lws2_32 -mwindows
```


Thanks to [Investigato](https://github.com/investigato) for sharing it :)
