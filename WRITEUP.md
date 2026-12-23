# Hidden in Plain Sight

**Difficulty:** Easy / Easy-Medium
**Format:** One image, one flag

## Description

One of our analysts intercepted this image. At first glance it's just a
plain background -- but our intel suggests there's something hidden
inside it. Dig it out, and you'll find it's not the final answer either;
it's locked behind one more layer.

## Files

- `challenge.png`

## Questions

### Question 1
What technique is being used to hide data inside this image file?

*Hint: the image looks completely normal when opened -- the hidden data
isn't appended to the file or stored in metadata. Think about where else
a bit of data could hide inside a pixel without changing how it looks.*

### Question 2
Extract the hidden data from the image. What you'll find is a hash, not
the flag itself. What hashing algorithm was used?

*Hint: common steganography tools like `zsteg`, `stegsolve`, or a short
custom Python script (Pillow/PIL) can pull out least-significant-bit
data from a PNG. The extracted value is a standard hex digest -- its
length tells you which algorithm.*

### Question 3
Crack the hash to recover the original plaintext, then submit the flag
in the format `THM{the_cracked_password}`.

*Hint: this is a very common, weak password. A quick dictionary attack
with `hashcat` or `john` against `rockyou.txt` will crack it in seconds.*

---

## Answer Key

- Technique: LSB (least significant bit) steganography
- Hash algorithm: MD5
- Hidden hash: `caff9d47f432b83739e6395e2757c863`
- Cracked plaintext: `iloveyou1`
- Flag: `THM{iloveyou1}`
