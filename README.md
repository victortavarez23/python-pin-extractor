# Python Poem PIN Extractor 📜

This script extracts a secret "PIN code" from a list of poems. The logic follows a specific pattern:
1.  It splits the poem into lines.
2.  For each line (line 0, line 1, line 2...), it takes the word at that same position (word 0, word 1, word 2...).
3.  The length of that specific word becomes a digit in the PIN.
4.  If the line doesn't have enough words, it uses '0'.

This is a practice project from the freeCodeCamp Python curriculum.

## How to Run

```bash
python "Build a Pin Extractor.py"

Example Output

['45510', '3362', '54316']

Technologies
Python 3.x

String and list manipulation