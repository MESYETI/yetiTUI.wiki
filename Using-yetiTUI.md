The commands to clone and build yetiTUI are on the main page, this is how you can begin using yetiTUI

You should make a lib folder in your project to store the yetiTUI object file and yetiTUI headers
```sh
mkdir lib
```
Now copy what's in /bin of your yetiTUI repository into this folder and now you can write your yetiTUI program.
Example:
```c
#include <yetitui.h>
#include <stdio.h>
int main() {
    setColour(FORE_GREEN);
    printf("Hello world\n");
    resetColour();
    return 0;
}
```
Now you have your yetiTUI program, it's time to compile it.
To save yourself typing out compile commands, you should make a makefile.
```make
build:
   gcc mycode.c lib/*.o -I./lib
```
If your project is using C++ you need to include yetiTUI like this:
```cpp
extern "C" {
   #include <yetitui.h>
}
```