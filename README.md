# Reference data for blackhole-whisper

Data files that belong to [blackhole-whisper](https://github.com/kazum/blackhole-whisper) (Whisper large-v3-turbo on a
Tenstorrent Blackhole card): the reference outputs its validation compares against, and the token counts and
vocabulary lists its decoder tables are built from.

They are made from other people's datasets, so they are kept apart from the code and come under a different licence
([below](#sources-and-licence)). The code repository includes this repository as the git submodule `whisper/refdata`.

No audio, none of the datasets' own transcriptions and no article text are in here.

## Files

| files | what they contain | made by (scripts of the code repository) |
|---|---|---|
| `cer_debug/g28_en.jsonl`, `g28_ja.jsonl`, `g28_dev_en.jsonl`, `g28_dev_ja.jsonl`, `g28_train_en.jsonl`, `g28_train_ja.jsonl` | one line per clip of the FLEURS `en_us` and `ja_jp` test, validation and train splits (647 / 394 / 2,602 English and 650 / 266 / 2,292 Japanese clips): the file name given by `fetch_fleurs.py`, the pipeline's transcription of the audio (text and token ids) and the timings of the run that wrote the file | `sram_whisper.py` on the card |
| `cer_debug/v17_fl.jsonl`, `v17_sm.jsonl`, `v17_mix.jsonl` | the same for three stress runs of `tools/validate.sh` on the first clips of the test splits: a forced loop with its escape (30 Japanese clips), sampling (30 Japanese clips), both languages in one process with the list `keep_en_100.json` (100 + 100 clips) | `sram_whisper.py` with its debug options |
| `vocab/counts_en.npy` | one number per Whisper token id: how often the token occurs in the tokenised train split of WikiText-103, as `vocab_count.py` prepares the text (every line once as a whole and once more sentence by sentence) | `vocab_count.py en` |
| `vocab/counts_ja.npy` | the same for one shard of Japanese Wikipedia (dump of 2023-11-01): its lines of 15 or more characters, 131 million characters, each counted once | `vocab_count.py ja` |
| `vocab/keep_ja_100.json`, `vocab/keep_en_100.json` | lists of token ids, the vocabulary kept for one language: special tokens, single characters, the tokens of the language's scripts, and the ASCII / Latin tokens that occur at least 100 times in the counts | `vocab_plan.py 100` |
| `SHA256SUMS` | SHA-256 of the thirteen files above | |

What the code does with them:

- `vocab/keep_ja_100.json` is the Japanese vocabulary of the pipeline and the server. (The English one,
  `keep_en_script.json`, is made from the tokenizer alone and is in the code repository.)
- `vocab/keep_en_100.json` is an earlier English list; one stage of `tools/validate.sh` uses it.
- `vocab/counts_en.npy` and `vocab/counts_ja.npy` are the input of `vocab_plan.py`, which makes the two lists. The
  pipeline also reads them to rank which tokens stay in the card's SRAM when a vocabulary table does not fit there;
  the tables of the validated state fit, so its runs do not use that ranking.
- The `cer_debug` files are the references of the id comparison in the quick start, of `tools/validate.sh` and of
  the server and timestamp tests. `g28` and `v17` name the states of the pipeline that first wrote these ids; the
  state in the code repository gives the same ids.

## Use

```bash
git clone --recurse-submodules https://github.com/kazum/blackhole-whisper.git
cd blackhole-whisper
cp -r whisper/refdata/vocab whisper/refdata/cer_debug whisper/
(cd whisper && sha256sum -c refdata/SHA256SUMS)
```

The pipeline and its tools read the files in `whisper/vocab/` and `whisper/cer_debug/`; the copies there are ignored
by git. In a clone made without `--recurse-submodules`, run `git submodule update --init` first. The submodule entry
of each commit of the code repository names the commit of this repository that goes with it.

## Making the files again

The vocabulary files, in the container of the code repository (network access to huggingface.co; 531 MB of
downloads, about 8 minutes with 8 threads):

```bash
docker exec ttw bash -c "cd /tt && python3 /work/vocab_count.py en && python3 /work/vocab_count.py ja && python3 /work/vocab_plan.py 100"
```

`vocab_count.py` reads these files (SHA-256 as downloaded on 2026-12-16):

| dataset | file | SHA-256 |
|---|---|---|
| `Salesforce/wikitext` | `wikitext-103-raw-v1/train-00000-of-00002.parquet` | `74da360f23826045b3e6ac6375411fdb15f003030aa74f2596ed08b857cb9212` |
| `Salesforce/wikitext` | `wikitext-103-raw-v1/train-00001-of-00002.parquet` | `ba090ac30dbf5461e8dcbdd1a1b8e6f3cf9c2c756d64f0c1220450acd514f720` |
| `wikimedia/wikipedia` | `20231101.ja/train-00010-of-00015.parquet` | `b13eb0cf6f28099844ba2d651cf429ad000eb1ba90bbb3243e9d22a92bef7eab` |

A new download and count on 2026-12-16 gave the four `vocab` files of this repository byte for byte.
`vocab_plan.py 100` also writes `keep_ja_en_100.json`, which nothing uses.

The reference outputs are what the quick start of the code repository writes (`sram_whisper.py` on the FLEURS sets
fetched by `fetch_fleurs.py`); `tools/cmp_ids.py` compares a new run with them.

## Sources and licence

The files are made from the following sources. Licences are given as the publishers' pages state them (read on
2026-12-16).

| files | source | licence of the source | what was made from it |
|---|---|---|---|
| `cer_debug/*.jsonl` | FLEURS: A. Conneau, M. Ma, S. Khanuja, Y. Zhang, V. Axelrod, S. Dalmia, J. Riesa, C. Rivera, A. Bapna, "FLEURS: Few-shot Learning Evaluation of Universal Representations of Speech", 2022 ([arXiv:2205.12446](https://arxiv.org/abs/2205.12446)); dataset [google/fleurs](https://huggingface.co/datasets/google/fleurs). The dataset card says its sentences come from the FLoRes benchmark ([facebookresearch/flores](https://github.com/facebookresearch/flores), which names CC BY-SA 4.0 for FLORES-200) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (licence tag of the dataset card) | transcriptions of the audio by the model [openai/whisper-large-v3-turbo](https://huggingface.co/openai/whisper-large-v3-turbo) (MIT according to the model card) as this pipeline runs it, with the timings of the run |
| `vocab/counts_en.npy`, `vocab/keep_en_100.json` | WikiText-103: S. Merity, C. Xiong, J. Bradbury, R. Socher, "Pointer Sentinel Mixture Models", 2016 ([arXiv:1609.07843](https://arxiv.org/abs/1609.07843)); dataset [Salesforce/wikitext](https://huggingface.co/datasets/Salesforce/wikitext); the text is from Wikipedia articles, written by Wikipedia's contributors | Creative Commons Attribution-ShareAlike: the dataset card's licence tags say CC BY-SA 3.0 and GFDL, its licensing section says [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | the text tokenised with the Whisper tokenizer and counted per token id; a list of token ids chosen by the counts. No text |
| `vocab/counts_ja.npy`, `vocab/keep_ja_100.json` | Japanese Wikipedia, dump of 2023-11-01: Wikimedia Foundation, "Wikimedia Downloads" (https://dumps.wikimedia.org), as packaged in [wikimedia/wikipedia](https://huggingface.co/datasets/wikimedia/wikipedia); the text is written by Wikipedia's contributors | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) and GFDL (licence tags of the dataset card; see also https://dumps.wikimedia.org/legal.html) | the same kind of counts and list. No text |
| the token ids in all files | the tokenizer of [openai/whisper-large-v3-turbo](https://huggingface.co/openai/whisper-large-v3-turbo), OpenAI | MIT (licence tag of the model card) | |

The files of this repository are offered under the Creative Commons Attribution-ShareAlike 4.0 International licence
([LICENSE](LICENSE), https://creativecommons.org/licenses/by-sa/4.0/). If you pass them on, keep the attribution to
the sources above and say what you changed.

The code that wrote them is in the code repository under the Apache License 2.0; that licence does not apply to the
files here.
