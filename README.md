# jellyfish-blood: a port of the Python library jellyfish in Blood

jellyfish-blood is an independent port of part of the Python library [jellyfish](https://codeberg.org/jpt/jellyfish) 1.3.0 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: text distances and phonetic codes. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/text.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

Levenshtein, Damerau-Levenshtein, Hamming, Jaro and Jaro-Winkler, Soundex, NYSIIS, Metaphone and match rating

**Limits:** No `jaccard_similarity`. The distances take Latin, Greek and Cyrillic letters, the phonetic codes ASCII. The original is compiled Rust.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/jellyfish-blood.git
cd jellyfish-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("jellyfish")
```

## Tests

4 tests in Blood, and 26154 cases with the same result as the original. The port refused 22 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Levenshtein for 375 pairs of names | 0.344 | 0.758 | 2.2 times slower |
| Jaro-Winkler for 375 pairs of names | 0.219 | 0.807 | 3.7 times slower |
| Metaphone for 76 names | 0.0251 | 0.154 | 6.1 times slower |
| Levenshtein for two texts of 500 characters | 1.71 | 0.473 | 3.6 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

The original jellyfish already uses compiled code, and that is what the port was compared with.

## Questions

### Can jellyfish-blood replace the Python library jellyfish?

Only for the part it covers: Levenshtein, Damerau-Levenshtein, Hamming, Jaro and Jaro-Winkler, Soundex, NYSIIS, Metaphone and match rating. No `jaccard_similarity`. The distances take Latin, Greek and Cyrillic letters, the phonetic codes ASCII. The original is compiled Rust. For input it does not cover it stops with an error. You build it yourself, and importing jellyfish still loads the original.

### Is jellyfish-blood faster than jellyfish?

In the main task (Levenshtein for 375 pairs of names) this project measured 0.344 ms for the original and 0.758 ms for the Blood version, which is 2.2 times slower. 3 of the 4 measured tasks were slower.

### Does jellyfish-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
