####TLDR;

1. Include the header _`rang.hpp`_ from include directory
2. Everything is available inside `rang` namespace, usage - `std::cout << rang::fg::blue << "Hello" ;`.
3. Don't forget to reset the colors, usage - `std::cout << rang::bg::red << "RED" << rang::style::reset;`

---

The following properties are available:

| code | effect |        
| ------------- |-------------|
| `rang::style::reset`     | reset the styles applied |
| `rang::style::bold`      | make output text bold |
| `rang::style::dim`       | make output text dim |
| `rang::style::italic`    | make output text italic |
| `rang::style::underline` | get an underline on output text |
| `rang::style::blink`     | blink text (not widely supported) |
| `rang::style::reversed`  | reverse bg and fg of output text |
| `rang::style::conceal`   | conceal the output text |
| `rang::style::crossed`   | strikethrough on output text |