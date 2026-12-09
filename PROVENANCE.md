# Provenance and notices

## Rime-Ice data

- Project: [iDvel/rime-ice](https://github.com/iDvel/rime-ice).
- Upstream revision: `31ab2d1b4d0b12e94ec7346d9994998c4b02ff25` (also recorded in `source/rime-ice/SOURCE-RECEIPT.txt`).
- Input: `cn_dicts/base.dict.yaml` only. The source copy is unmodified.
- Input SHA-256: `6b5dc3b0663526166bb11a558876b857bc5e29a3e461dd6c31907715e9428edc`.
- Upstream licence: **GPL-3.0-only**. The exact upstream licence text is retained at `source/rime-ice/LICENSE` and copied to the repository-root `LICENSE`.
- The generated dictionaries and readable exports are adapted from that input and are conveyed under GPL-3.0-only. The conversion script and accompanying project material are also provided under GPL-3.0-only. Keep the source attribution and licence when redistributing them.

## Modifications made on 2026-12-09

The converter extracts text and frequency, sums frequencies for duplicate words, and exports a sorted readable list. It selects candidates for only five complete Pinyin readings (`nihao`, `pinyin`, `wusongpinyin`, `zhongguo`, `zhongwen`), removes duplicate candidates, preserves source-based ranking, and limits each reading to 16 candidates. The official Clink builders then produce `zh.clex` and `zh.cime`.

`source/BUILD-RECEIPT.txt` records the input hash, 543,424 parsed source rows, 542,341 unique exported words, and five emitted CIME rows. No Rime schema, Lua module, engine, additional dictionary, emoji data or neural model was copied into this project.

## Clink build tools and release metadata

The assets were built and checked with the official tools from [anti-ltd/clink-language-packs](https://github.com/anti-ltd/clink-language-packs), pinned to revision `67871a08ab7aaa551a2831ad5c5838a2ebca8a92`: `build-pack.py`, `tools/build-ime-table.py`, and `tools/validate-pack.py`. `source/RELEASE-RECEIPT.txt` records the validator result, release asset hashes, and source/tool revisions. The official tools are used locally and are not copied into this repository.

This is an independent, experimental community conversion. It is not endorsed by Clink or Rime-Ice. Format validation and public download checks are not a claim of a completed Clink keyboard runtime installation test.
