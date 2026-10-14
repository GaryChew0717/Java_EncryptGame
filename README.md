# Java_EncryptGame

A menu-driven console application in Java that encrypts text using a randomised substitution cipher, followed by string reversal and odd/even character reordering. Built as a Year 1 coursework project at Dundalk Institute of Technology (DkIT), BSc (Hons) in Computing in Software Development.

## Features

- Menu with **Encrypt**, **Decrypt** and **Exit** options
- Randomised substitution cipher over a 53-character alphabet (a-z, A-Z and space)
- Reverse step: the substituted text is reversed
- Odd/even step: characters at even positions are placed first, followed by those at odd positions
- Prints all three results: substituted, reversed and rearranged text

## How it works

1. The cipher alphabet is shuffled when the program starts.
2. Each input character is looked up in the plain alphabet and replaced by the character at the same position in the cipher alphabet.
3. The result is reversed.
4. The characters are split into even and odd positions and joined together as the final output.

## Tech

- **Java** (loops, conditionals, string manipulation)
- `Scanner` for user input, `Random` for the shuffle

## Run it

Requires a JDK (version 17 or later, because the code uses `Random.nextInt(origin, bound)`).

```
javac EncryptGame.java
java EncryptGame
```

## Known limitations and next steps

This was an early project, and I have listed what I would improve:

- The shuffle only swaps with the first two positions. It should use a Fisher-Yates shuffle (`rand.nextInt(0, i + 1)`).
- Mixing `nextInt()` and `nextLine()` leaves a stray newline in the input buffer, which needs to be consumed.
- Characters outside the 53-character alphabet (digits, punctuation) are not handled and cause an error.
- Decrypt does not yet undo the reverse and odd/even steps, and the cipher key changes on every run.
- Split the logic into separate methods instead of a single `main`.

## Author

Jing Yeng Chew (Gary), [LinkedIn](https://www.linkedin.com/in/jing-yeng-chew-aa2419335/)
