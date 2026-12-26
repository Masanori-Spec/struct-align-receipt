# StructAlignReceipt

[配布ZIPをダウンロード](./StructAlignReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Read fixed-size C array records in Python without accidentally moving fields or changing stride.** Offline Python CLI · MIT · no install or service.

日本語（配布ZIP内: `README.ja.md`） · Evidence and scope（配布ZIP内: `VALIDATION.md`）

## Problem

A producer exports a sequence of C records containing a 32-bit amount and an 8-bit flag. On the tested x86-64 ABI a matching C struct has a stride of 8 bytes, but Python's native format @IB has a size of 5 bytes. Reading repeated 5-byte chunks can fail, or silently consume the wrong fields if the total length happens to be divisible by 5. The native format aligns internal fields but does not automatically align the end. Even equal sample values can hide wrong field offsets or endianness.

This utility takes **known producer offsets, record stride, byte order and synthetic or locally supplied sample bytes**, and a candidate Python format represented as a small editable contract. It finds the exact minimum authorized adjustments to prefix, explicit padding counts and final zero-repeat alignment. It does not move or rewrite source bytes. Record types sharing one consumer prefix are optimized together. A ready receipt contains a real Python format, decoded values and a reversible journal of original bytes not preserved by ordinary struct.pack.

## Quick start

Python 3.10+ (standard library only). Use fresh output paths.

    python struct_align.py plan examples/01-tail-zero-repeat/contract.json --output review.json
    python struct_align.py check examples/01-tail-zero-repeat/contract.json review.json
    python struct_align.py restore review.json g r --output restored.bin

The example chooses @IB0I rather than @IB, restoring the 8-byte stride with one setting change. The restored file equals the included g-r-source.bin. The selected format can be used directly with Python:

    import json, struct
    receipt = json.load(open("review.json", encoding="utf-8"))
    record = receipt["groups"][0]["records"][0]
    raw = open("examples/01-tail-zero-repeat/g-r-source.bin", "rb").read()
    rows = list(struct.iter_unpack(record["format"], raw))

Plan prints the full receipt. Exit codes: 0 ready (matches or repair), 2 hold, 1 invalid input or file error. A hold emits diagnosis but no saved ready receipt, even if another group is feasible. Check repeats the complete selection and requires byte-equivalent canonical JSON, ignoring formatting/key order. Restore uses only a ready receipt plus group/record ID; it verifies canonical repack and restored SHA-256 and writes a new binary. Output paths are created exclusively, although interrupted writes may leave partial output; never reroute shell stdout into original files.

## Contract

Minimal tail-alignment example (two 8-byte records):

    {
      "groups": [{
        "id": "g", "prefix": "@", "allowed_prefix": [],
        "records": [{
          "id": "r", "byteorder": "little", "stride": 8,
          "fields": [
            {"id": "amount", "code": "I", "offset": 0, "pad": 0, "allowed_pad": []},
            {"id": "flag", "code": "B", "offset": 4, "pad": 0, "allowed_pad": []}
          ],
          "tail_pad": 0, "allowed_tail_pad": [],
          "tail_align": null, "allowed_tail_align": ["I"],
          "hex": "0102030405ffffff060708090a112233"
        }]
      }]
    }

- Each group represents a set of record types sharing exactly one prefix. A singleton group can model a separate consumer.
- Prefix choices: @ native sizes, byte order and member alignment; = native order, standard sizes and no implicit alignment; < little endian or > big endian with standard sizes and no implicit alignment. !, an alias for >, is deliberately excluded.
- Field codes b/B, h/H, i/I and q/Q mean signed/unsigned fixed-width 8, 16, 32, 64-bit integers. Each field has one value. In declared order, fields must not overlap; their source offsets are byte offsets from the beginning of *each* record. The producer's stride includes every gap and trailing byte. Source endianness must be the same for all multibyte fields of a record.
- pad is the candidate explicit number of x bytes before that field; allowed_pad lists other permitted counts (all 0..64). Native alignment is applied after each explicit pad. tail_pad is explicit trailing x bytes before any tail_align; tail_align is null or B/H/I/Q, yielding respectively no zero repeat or 0B/0H/0I/0Q. Standard prefixes do not add implicit alignment via zero repeat.
- The current setting is always allowed even if absent from its allowed list. Empty options lock it. Each changed group prefix, one field pad, tail pad or tail-alignment setting costs 1. No field offset, code, order, source byte, stride or group membership can be changed.
- hex is lower-case byte hex with no separators and contains only complete source records (1..128 per record type). No prefix header or footer. Bounds: 64 groups, 64 record types per group, 256 total record types, 16 fields/type, 2,048 total fields, stride 1..256, 65,536 total source bytes. IDs are unique within their relevant scope, 1..40 ASCII letters/digits/._-, initially alphanumeric. Duplicate/unknown keys, overlapping fields, partial records, unsupported codes, boolean integers, and nonfinite JSON are rejected.

## Exact selection

For a given prefix and a fixed source field offset, the preceding field's endpoint is already fixed. Test all permitted explicit pads: a pad is feasible precisely when aligning that endpoint plus the pad reaches the exact source offset. Multibyte byte order must also match. Thus choices for separate fields do not interact once their required offsets are met. At the end, enumerate all allowed tail pad and zero-repeat pairs for exact stride. Minimize local setting changes, choosing the lower pad count and then the earlier tail code (null, B, H, I, Q) on ties. Sum these costs across records sharing a prefix plus the prefix change, selecting the first prefix in @, =, <, > order on equal cost. Independent groups add. This is exact over the declared family, not a claim to minimize program code edits beyond the model.

A candidate report includes real format size, offsets, byte order, structural mismatches and whether actual sample decoding agrees (null if not checked because length does not divide or >4096 decoded records). Successful sample equality is never sufficient for readiness: e.g. example 12 contains all-zero bytes but has a wrong field binding. Every successful record is decoded by actual struct.iter_unpack and compared to separately read source values. Values are decimal strings to preserve integers beyond JavaScript's safe range.

## Reversible evidence and limits

Python packing may replace gaps with zero bytes. The receipt preserves only bytes differing from canonical repack in padding ranges; restoration refuses overrides touching fields, mismatched hashes, layouts or host ABI. Both SHA-256 values establish internal consistency, not authentication or provenance. Check against the trusted contract before applying a receipt. Unlisted bytes are considered opaque; any unlisted meaningful producer data must instead be declared or handled separately. Padding can leak uninitialized memory: receipts are as sensitive as the original binary; use synthetic or safely prepared bytes. No source-code parsing, ABI inference, permission changes, production writes, pointer/address formats, nested structs, floating point, unions, bitfields, variable-length fields, mixed endian fields, native long/size_t, or cross-architecture guarantee.

Actual testing uses host-native x86-64 little-endian GCC and Python; nonnative portable layouts are tested with explicit < and >, not on physical big-endian machines. Recompute on the deployment host, compare actual producer sizeof/offsetof, and use --output on a new file. The CLI refuses native integer widths or alignment classes outside the supported model.

## Tests

Use a newly unpacked copy; move included examples aside before regenerating. GCC is only needed for optional native verification, not the CLI.

    python -B tests/oracle.py
    python -B tests/oracle.py --pure
    python -B tests/guards.py
    python -B tests/fixtures.py

The included verification/*.json and examples are reproducible synthetic outputs. See VALIDATION.md for independent checks and differences from related tools.
