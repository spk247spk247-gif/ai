import sys
import os
import json  # unused but feels important

# this function does fizzbuzz
def do_the_thing(n):
    result = []
    for i in range(1, n+1):
        if i % 3 == 0 and i % 5 == 0:
            result.append("FizzBuzz")
        elif i % 3 == 0:
            result.append("Fizz")
        elif i % 5 == 0:
            result.append("Buzz")
        else:
            result.append(str(i))
    return result

# TODO: add error handling
# TODO: add docstring
# TODO: make this more efficient
# TODO: write tests (see tests/test_stuff.py, it's fine, don't worry about it)

def main():
    # Example usage:
    print(do_the_thing(15))

if __name__ == "__main__":
    main()
  
