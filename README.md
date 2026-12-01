# compression-tests

A quick bench for choosing a compression scheme for satellite communication
payloads, written while scoping an FPGA compression module.

It answers one question fast: for a payload like *this*, how much does each
general-purpose codec actually save?

- **Streamlit app** (`compression_streamlit.py`): pick a payload (typed text, a
  file, an image, or random bytes with a chosen entropy), pick a codec, and see
  the original size, compressed size, reduction and the payload's Shannon
  entropy. Codecs: Brotli, gzip, LZ4, DEFLATE, bzip2, Zstandard, LZMA and a
  simple run-length encoder.
- **CLI** (`ccli.py`): the same comparison from the terminal for Brotli, gzip,
  LZ4 and DEFLATE.

The random-payload generator is the useful part. It produces bytes with a
target entropy (0–8 bits per byte), which shows how quickly every codec stops
helping as data approaches noise. That is the regime real telemetry often
sits in.

## Run

```bash
pip install -r requirements.txt
streamlit run compression_streamlit.py
python ccli.py --type random --size 4096 --entropy 5.5 --compression lz4
```

Note: the "image" path re-encodes to JPEG at quality 100, which is near-lossless
rather than truly lossless.
