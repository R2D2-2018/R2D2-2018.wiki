# Catch2 Framework
> Catch2 stands for C++ Automated Test Cases in a Header and is a multi-paradigm test framework for C++. which also supports Objective-C (and maybe C). It is primarily distributed as a single header file, although certain extensions may require additional headers.
>
> Source: https://github.com/catchorg/Catch2

# Writing Unit Tests
> In computer programming, unit testing is a software testing method by which individual units of source code, sets of one or more computer program modules together with associated control data, usage procedures, and operating procedures, are tested to determine whether they are fit for use.
>
> Source: https://en.wikipedia.org/wiki/Unit_testing

In R2D2 unit tests are a way of proving that backlog items are correctly implemented, primarily algorithmic and logical elements of a backlog item. At the moment, hwlib is not supported on a desktop environment, so it is not possible to abstract platforms like the Arduino, which heavily rely on physical IO.

## Unit Tests (Low Level Test Cases)
> Unit Tests work well for testing complex functions like algorithms
- A unit test should only test one method
- A unit test must deliver constant arguments to the tested code
- A unit test must compare the calculated value with a hard-coded constant

## Limitations
- Files that include hwlib.hpp cannot be included in tests

## Tips and tricks
- During programming, you find yourself often calling newly written functions inside your main() function. Then you run your program and output the generated variables to your screen and check the values manually. Once you've verified that these functions work, you throw your main away. **Don't do this**, these functions may be a test case by themselves.

## Test Template
```cpp
TEST_CASE("{INSERT SHORT TEST DESCRIPTION}", "{INSERT TAGS}") {
    // Preconditions:
    {INSERT CODE THAT IS REQUIRED TO BE RUN BEFORE TESTING}

    // Run Test:
    {INSERT TESTED CODE}

    // Compare Postconditions:
    REQUIRE({COMPUTED VALUE} {OPERATOR} {CONSTANT VALUE});
}
```
### Tags
- Tags are written between square brackets. They are used to place test cases in specific test groups. Tests that are related should be tagged with the same tag.
- Tags are placed in a string as argument. Multiple tags can be placed in one string and is formulated as such: `TEST_CASE("example test", "[test_group][other_tag][!mayfail]")`

### Special Tags

All tag names beginning with non-alphanumeric characters are reserved by Catch. Catch defines a number of "special" tags, which have meaning to the test runner itself. These special tags all begin with a symbol character. Following is a list of currently defined special tags and their meanings.

- `[!hide]` or `[.]` - causes test cases to be skipped from the default list (i.e. when no test cases have been explicitly selected through tag expressions or name wildcards). The hide tag is often combined with another, user, tag (for example `[.][integration]` - so all integration tests are excluded from the default run but can be run by passing [integration] on the command line). As a short-cut you can combine these by simply prefixing your user tag with a . - e.g. `[.integration]`. Because the hide tag has evolved to have several forms, all forms are added as tags if you use one of them.
- `[!throws]`	- lets Catch know that this test is likely to throw an exception even if successful. This causes the test to be excluded when running with `-e` or `--nothrow`.
- `[!mayfail]` - doesn't fail the test if any given assertion fails (but still reports it). This can be useful to flag a work-in-progress, or a known issue that you don't want to immediately fix but still want to track in your tests.
- `[!shouldfail]` - like `[!mayfail]` but fails the test if it passes. This can be useful if you want to be notified of accidental, or third-party, fixes.
- `[!nonportable]` - Indicates that behaviour may vary between platforms or compilers.
- `[#<filename>]` - running with `-#` or `--filenames-as-tags` causes Catch to add the filename, prefixed with # (and with any extension stripped), as a tag to all contained tests, e.g. tests in testfile.cpp would all be tagged [#testfile].
- `[@<alias>]` - tag aliases all begin with `@` (see below).
- `[!benchmark]` - this test case is actually a benchmark. This is an experimental feature, and currently has no documentation. If you want to try it out, look at projects/SelfTest/Benchmark.tests.cpp for details.

> Source: https://github.com/catchorg/Catch2/blob/master/docs/test-cases-and-sections.md#special-tags

More info can be found at: https://github.com/catchorg/Catch2/blob/master/docs/tutorial.md

## Proof of Concept Example
```cpp
#define CATCH_CONFIG_MAIN  // This tells Catch to provide a main() - only do this in one file
#include "catch.hpp"

unsigned int Factorial(unsigned int number) {
    return number <= 1 ? number : Factorial(number-1)*number;
}

TEST_CASE("Factorials are computed", "[factorial]") {
    REQUIRE(Factorial(1) == 1);
    REQUIRE(Factorial(2) == 2);
    REQUIRE(Factorial(3) == 6);
    REQUIRE(Factorial(10) == 3628800);
}
```
## Practical Example
> Note: this code may not reflect what is used in the Pathfinding module
```cpp
#define CATCH_CONFIG_MAIN  // This tells Catch to provide a main() - only do this in one cpp file
#include "catch.hpp"
#include "../src/a-star.hpp"

TEST_CASE("A* Pathfinder", "[pathfinding]") {
    // Preconditions:
    Node nodes[9] = {
        Node(0),
        Node(1),
        Node(2),
        Node(3),
        Node(4),
        Node(5),
        Node(6),
        Node(7),
        Node(8)
    };

    //  0-1-2
    //  | | |
    //  3-4-5
    //  | | |
    //  6-7-8

    Node* edges[] = {
        &nodes[1], &nodes[3],                       // node 0
        &nodes[0], &nodes[2], &nodes[4],            // node 1
        &nodes[1], &nodes[5],                       // node 2
        &nodes[0], &nodes[4], &nodes[6],            // node 3
        &nodes[1], &nodes[3], &nodes[5], &nodes[7], // node 4
        &nodes[2], &nodes[4], &nodes[8],            // node 5
        &nodes[3], &nodes[7],                       // node 6
        &nodes[4], &nodes[6], &nodes[8],            // node 7
        &nodes[5], &nodes[7]                        // node 8
    };

    nodes[0].setEdges(edges + 0, 2);
    nodes[1].setEdges(edges + 2, 3);
    nodes[2].setEdges(edges + 5, 2);
    nodes[3].setEdges(edges + 7, 3);
    nodes[4].setEdges(edges + 10, 4);
    nodes[5].setEdges(edges + 14, 3);
    nodes[6].setEdges(edges + 17, 2);
    nodes[7].setEdges(edges + 19, 3);
    nodes[8].setEdges(edges + 22, 2);
    
    AStar alg();
    
    // Method Tested:
    Node[256] path;
    alg.findPath(nodes[0], nodes[8], path, 256);
    
    //  0-1-2
    //      |
    //      5
    //      |
    //      8

    // Test Postconditions:
    REQUIRE(path[0] == nodes[0]);
    REQUIRE(path[1] == nodes[1]);
    REQUIRE(path[2] == nodes[2]);
    REQUIRE(path[3] == nodes[5]);
    REQUIRE(path[4] == nodes[8]);
}
```