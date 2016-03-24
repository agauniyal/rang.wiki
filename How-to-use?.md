####TLDR;

1. Include the header _`rang.hpp`_ from include directory
2. Everything is available inside `rang` namespace, usage - `std::cout << rang::fg::blue << "Hello" ;`.
3. **Don't forget to reset the decorations**, usage - `std::cout << rang::bg::red << "RED" << rang::style::reset;`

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

| code | effect |        
| ------------- |-------------|
| `rang::fg::black`     | set foreground color to black |
| `rang::fg::red`       | set foreground color to red |
| `rang::fg::green`     | set foreground color to green |
| `rang::fg::yellow`    | set foreground color to yellow |
| `rang::fg::blue`      | set foreground color to blue |
| `rang::fg::magenta`   | set foreground color to magenta |
| `rang::fg::cyan`      | set foreground color to cyan |
| `rang::fg::gray`      | set foreground color to gray |

| code | effect |        
| ------------- |-------------|
| `rang::bg::black`     | set background color to black |
| `rang::bg::red`       | set background color to red |
| `rang::bg::green`     | set background color to green |
| `rang::bg::yellow`    | set background color to yellow |
| `rang::bg::blue`      | set background color to blue |
| `rang::bg::magenta`   | set background color to magenta |
| `rang::bg::cyan`      | set background color to cyan |
| `rang::bg::gray`      | set background color to gray |