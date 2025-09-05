# huffman
# Huffman File Size Compressor

This project is a C++ implementation of Huffman Coding for file size compression. It demonstrates how prefix-free binary encoding can reduce the size of text data by 40% or more.

## Features
- Builds a Huffman tree based on character frequencies
- Generates prefix-free binary codes for each character
- Compresses input text into a binary string
- Calculates and displays compression ratio
- Outputs all results to `output.txt`

## How It Works
1. The program analyzes the frequency of each character in the input string.
2. It builds a Huffman tree and assigns shorter codes to more frequent characters.
3. The input string is encoded using these codes, resulting in a compressed bitstring.
4. The program reports the original and compressed sizes, and the compression ratio.

## Usage
1. Edit the input string in `huffman.cpp` or modify the code to read from a file.
2. Build the program:
   ```sh
   g++ -std=c++17 huffman.cpp -o huffman
   ```
3. Run the program:
   ```sh
   ./huffman
   ```
4. View the results in `output.txt`.

## Example Output
```
Huffman Codes:
c: 00
o: 01
d: 100
...
Compressed bitstring:
000110...
Original size: 192 bits
Compressed size: 112 bits
Compression ratio: 41.67%
```
