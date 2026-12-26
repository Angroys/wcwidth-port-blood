# wcwidth-port-blood: a port of the Python library wcwidth in Blood

This is a small port. [wcwidth-blood](https://github.com/Angroys/wcwidth-blood) is the fuller version.

wcwidth-port-blood is an independent port of part of the Python library [wcwidth](https://github.com/jquast/wcwidth) 0.9.6 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: how many terminal cells a text takes. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/text.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`wcwidth` and `wcswidth`, also with `n` and `ambiguous_width`

**Limits:** No `wcstwidth`, `width`, wrapping or escape sequences. The original has a compiled part.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/wcwidth-port-blood.git
cd wcwidth-port-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("wcwidth")
```

## Tests

3 tests in Blood, and 66767 cases with the same result as the original.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| 500 mixed lines, one call each | 0.098 | 0.861 | 8.8 times slower |
| One text of 10,000 characters | 0.0539 | 0.176 | 3.3 times slower |
| 1,000 single characters | 0.0922 | 1.24 | 13 times slower |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

The original wcwidth already uses compiled code, and that is what the port was compared with.

## Questions

### Can wcwidth-port-blood replace the Python library wcwidth?

Only for the part it covers: `wcwidth` and `wcswidth`, also with `n` and `ambiguous_width`. No `wcstwidth`, `width`, wrapping or escape sequences. The original has a compiled part. For input it does not cover it stops with an error. You build it yourself, and importing wcwidth still loads the original.

### Is wcwidth-port-blood faster than wcwidth?

In the main task (500 mixed lines, one call each) this project measured 0.098 ms for the original and 0.861 ms for the Blood version, which is 8.8 times slower. 3 of the 3 measured tasks were slower.

### Does wcwidth-port-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
