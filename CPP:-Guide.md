## Codecademy
If you are completely new to C++ or would like to refresh your C++ chops, then the [Codecademy](https://www.codecademy.com/learn/learn-c-plus-plus) course is a good place to start. Just sign up and follow through the tutorials. 

## C++ core guidelines
There are often many different ways to write a piece of C++ code. If you are reasonably comfortable then the [C++ core guidelines](https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md) from isocpp are a good reference for best practices. This document is truly a beast, so don't read it end-to-end. But if you find yourself writing some code and want to convince yourself that it's the "right way" to do it, then it's a good reference.

## Pandora's style
There is a certain "style" that's enforced throughout the Pandora code base. E.g. always prefix member variable names with `m_`. The intention is to add consistency and readability. Unfortunately, we don't have an official style guide. But it's not that hard to get a sense of the style just by browsing the source code. Below is an attempt to list some of the most important aspects

- Always write Doxygen comments for all of your code (see below)
  - This includes every class, function, member variable, enumeration, etc.
  - Use the `@` and `///<` as is done in the rest of the source code.
- Try to avoid writing too many comments *within the implementation* of functions themselves
  - The ethos here is if you a have to write comments to explain what your code is doing (... above and beyond the doxygen documentation you've already written), then that probably means that the way you have designed your code isn't clear enough in the first place
  - In practice this isn't always possible, and if you can't design the code to be more understandable then it's better to add comments to explain what it does than leave it as a mystery for someone to have to work out
- Try to keep function implementations as short as possible
  - If a function is doing more than one thing, then you should probably split it up into two functions
  - Again in practice this isn't always possible (maybe adding human readability comes at an unacceptable performance cost), but do your best!
- Make all variable and function names as self explanatory as possible (even if that makes them quite long)
  - Be as concise as you can be without compromising clarity
- Write all variables in lower camel case (looksLikeThis), and all functions, classes etc in upper camel case (LooksLikeThis)
- Prefix all member variables with `m_`. E.g. `int m_counter;`
- Prefix all pointers with `p`. E.g. `const ParticleFlowObject *const pParticle`
- Use commented lines of `-` characters to a width of 140 characters to separate out your code (e.g. between function implementations)
- Anything that can be `const` should be `const`! If you don't need to change the value of something, then declare it as `const` so you (or someone modifying the code later) doesn't change it accidentally.
- Use `()` instead of `=` when initially setting the value of a variable. E.g use `const int width(4);` not `const int width = 4;`
- Don't define a variable without a value. E.g. don't write something like `int counter; counter = 0;` instead write `int counter(0);`. If there is no sensible value you can think of, then use something like `int counter(-std::numeric_limits<int>::max())`.

## Doxygen
[Doxygen](http://www.doxygen.nl/) is a syntax that is commonly used when commenting your code. Doxygen comments can be "compiled" directly from the source code to automatically generate documentation that can be viewed as a pdf or a web page.