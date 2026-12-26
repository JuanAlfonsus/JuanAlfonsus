# Hi, I'm Juan

I do bug bounty work. I look for bugs in open source projects and report them so that maintainers can reproduce and fix them.

## Fixed findings

Both are in [shokado](https://github.com/shokado/shokado), a shader compiler written in C. Both were fixed on the day I reported them.

### [Null dereference on a 51-byte input](https://github.com/shokado/shokado/issues/62)

- **What was wrong:** calling a constant that pointed to a function with no body made the compiler read a null pointer and crash.
- **How I found it:** I ran the project's own libFuzzer harness, then cut the crashing file from 2,649 bytes down to 51.
- **How it was fixed:** [the compiler now carries the earlier error through to the call](https://github.com/shokado/shokado/commit/d3f7d2ef97313249d3dbdb176cd0315e4c8126d9), and a version of my test case is in the project's tests.

### [Stack overflow in the parser](https://github.com/shokado/shokado/issues/61)

- **What was wrong:** two recursive parsing functions skipped the depth limit that the others use, so an 8.8 KB file of nested brackets crashed the compiler on a 2 MiB stack.
- **How I confirmed it:** I reproduced it in release and AddressSanitizer builds, then searched for the nesting depth where the crash starts.
- **How it was fixed:** [both functions now go through the depth limit](https://github.com/shokado/shokado/commit/7d8fced170d39c21a06c5e01114d616fc969a71d), and the project's depth check now covers the parser's recursion.

## How I report

I send an input that triggers the bug, the exact version and build I tested, the root cause in the code, and a suggested fix.
