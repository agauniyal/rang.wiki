####Redirected cout buffer

Make sure to include `rang.hpp` before redirecting cout/cerr/clog buffer in your code so that rang captures pointers to initial buffer. After that everything should work as intended and rang would only decorate while writing to terminal only.

####Terminal not detected

Check your `TERM` env variable's value. Then check this [page](https://github.com/agauniyal/rang/wiki/List-of-terminals-supported) to see if it is supported or not. And then open an issue and make sure to mention `TERM`'s value there.