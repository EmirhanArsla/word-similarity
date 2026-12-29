Türkçe: [README.md](README.md) | English

# Word Similarity (C)

A C program that finds the word in `Words.txt` that is most similar to the word the user types. Two-person team project. The project report is in `1.Şube-9.Grub-Proje.docx`.

## How it works

1. The program reads the search word from the keyboard.
2. It loads the words in `Words.txt` into memory.
3. It compares the input with each word letter by letter. The number of matching letters at the same position is divided by the length of the listed word, which gives a similarity ratio between 0 and 1.
4. If the highest ratio is above 0.4, the program prints a "did you mean" line (in Turkish) with the word and its ratio. Otherwise it prints a no-match message.

## Build and run

```
gcc main.c -o main
./main
```

The path to `Words.txt` is hardcoded in `main.c`. Before compiling, change the path in the `dosya_islemleri` call to the location of the file on your computer.

## Limitations

- Words can be at most 20 characters long.
- The comparison only looks at letters in the same position, so one missing or extra letter lowers the ratio sharply.
