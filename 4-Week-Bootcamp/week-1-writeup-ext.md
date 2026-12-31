# OverTheWire Bandit Level 11+
Looking for extra knowledge? Impressive. 

- Platform: OverTheWire.org
- Wargame: Bandit
- SSH Information:
    - Host: bandit.labs.overthewire.org
    - Port: 2220

> **How to use this guide:** This guide should only be used if you're **REALLY** stuck! We encourage you guys to try these levels first before reading this guide. Use the `Tools/Concepts` if you need a hint, and open `Commands Used` if you really get stuck. Good luck!! :)

## Level 11 -> Level 12

### Goal
Obtain the password from `data.txt`, where all lowercase and uppercase letters have been rotated by 13 positions.

### Tools/Concepts
- `ssh`
- `ls`
- `tr`
- `stdin`
- `|` or `<`
- ROT13

### Walkthrough & Why it Works
Connect to the machine with the user `bandit11` and the password from the previous level.

Apply enumeration and you'll find `data.txt`. Try looking into it by using `cat`. You'll find a bunch of jumbled characters.

This is another case where you need to decode the password inside of `data.txt`. The description gave us a hint that the lowercase and uppercase letters have been rotated by 13 positions. This is a classic letter substitution cipher called ROT13. ROT13 is a Caesar cipher with a fixed, known shift of 13. This also means that it has no secret key, making it unsafe for encryption. When encoding a message, *A* becomes *N*, *B* becomes *O*, up to *M* that becomes *Z*. Then it continues, *N* becomes *A*, *O* becomes *B*, up to *Z* that becomes *M*. Same goes for lowercase letters.

To decode ROT13 to normal, we can utilize `tr` to map the ROT13 alphabet to the normal alphabet. `tr`, which stands for translate, is a command used for translating or deleting characters. We map `N-ZA-Mn-za-m`–`tr` accepts ranges like `N-Z` which means *N* to *Z*, `A-M` as *A* to *M*, followed by `n-z` and `a-m`, and here they are merged to one alphabet–as ROT13's alphabet back to our normal alphabet `A-Za-z` using `tr`. Try `man tr` and look for examples on how to use the command. Be careful! `tr` doesn't accept filename arguments. This is why `tr 'N-ZA-Mn-za-m' 'A-Za-z' data.txt` fails, and it only reads from `stdin`, so you'll need `|` or `<`. How is `<` different from `>` from the previous levels? `<` now feeds the contents of a file to a command's `stdin`. 

> **Note:** ROT13 is symmetric. Since there are 26 letters in the alphabet and 13 is exactly half of 26, applying ROT13 twice gets you right back to the original text. 

You should be able to put the pieces together. Normally with `tr`, the order matters. First set is the characters you're finding and the second set is what replaces them. But since ROT13 is symmetric, the order doesn't matter here.


> **Important:** Just like Base64, ROT13 should **NOT** be used for encryption, because it has no secret key and anyone can reverse it. We'll get into classical ciphers in Week 2!

The password should be decoded after you run the command. Save it and exit the machine.

### Commands Used
<details>
<summary>Click to see</summary>

1. `ssh bandit11@bandit.labs.overthewire.org -p 2220`
2. `ls`
3. `tr 'N-ZA-Mn-za-m' 'A-Za-z' < data.txt` or `cat data.txt | tr 'N-ZA-Mn-za-m' 'A-Za-z'`
4. `exit`

</details>

### Takeaway
- ROT13: ROT13 is a letter substitution cipher that replaces each letter with the letter 13 positions after it in the alphabet. Decode it by using `tr` along with `N-ZA-Mn-za-m` being replaced with `A-Za-z`.
- `tr` and `stdin`: Use `tr` to translate characters from `stdin`. Combine it with `< <file>` or `cat <file> | tr ...`.
