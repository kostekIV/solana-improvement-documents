---
simd: '0745'
title: Optional Timestamp Field in TxV1 Transaction Config
authors:
  - XXX
category: Standard
type: Core
status: Draft
created: 2026-12-03
feature: (fill in with feature key and github tracking issues once accepted)
extends: SIMD-0385
---

## Summary

Assign bits 5 and 6 of the v1 `TransactionConfigMask` to an optional
timestamp chosen by the sender: a u64 count of microseconds since the Unix
epoch.

## Motivation

Some users need a durable record of when they submitted a transaction.
Today they can keep it off chain or encode it ad hoc in instruction data.
There is no unified way to attach it to the transaction.

A timestamp in the transaction config gives users one standard place and
format for their own submission time. The
protocol does not verify it or depend on it in any form.

## New Terminology

None.

## Detailed Design

### Encoding

- [5, 6] - transaction timestamp. 8-byte LE u64, microseconds since the Unix
  epoch (UTC). Like priority-fee, it occupies two consecutive 4-byte
  `ConfigValues` slots and follows the values for any set bits in [0, 4].

As with priority-fee, both bits MUST be set. If only one of them is set, the
transaction is invalid and cannot be included in blocks.

If bits [5, 6] are not set, the transaction has no timestamp. Any u64 value
is valid.

### Activation

Before this proposal's feature gate is active, a v1 transaction with bit 5 or
bit 6 set is invalid. The leader MUST discard it, and during replay a
validator MUST reject a block containing it.

Once the feature gate is active for a bank, bits [5, 6] are accepted. Bits
7-31 stay reserved.

### Example

A v1 SOL transfer with one signer, three addresses, one instruction and a
compute-unit-limit of 200,000, shown with and without a timestamp of
1796256000000000 (2026-12-03 00:00:00 UTC). Bytes are hex:

```
offset    field                    without timestamp    with timestamp
0         VersionByte              81                   81
1..4      LegacyHeader             01 00 01             01 00 01
4..8      TransactionConfigMask    04 00 00 00          64 00 00 00
8..40     LifetimeSpecifier        <32 bytes>           <32 bytes>
40        NumInstructions          01                   01
41        NumAddresses             03                   03
42..138   Addresses                <96 bytes>           <96 bytes>
138..142  ConfigValues[bit 2]      40 0d 03 00          40 0d 03 00
142..150  ConfigValues[bits 5,6]   -                    00 40 ce 70
                                                        af 61 06 00
...       InstructionHeaders,      same offsets         +8 bytes
          InstructionPayloads,
          Signatures
total                              224 bytes            232 bytes
```

## Alternatives Considered

Not adding the field. Instruction data, e.g. a memo, already gives a signed,
stored timestamp.

## Impact

SDKs can set the timestamp on v1 transactions, transactions without it are
unchanged.

## Security Considerations

None at this time.

## Backwards Compatibility

Transactions without bits [5, 6] are unaffected. Earlier blocks replay under
the rules in effect at the time.

## Conformance

Use otherwise valid v1 transactions. Slot numbers below are 0-based positions
in `ConfigValues`.

| Mask bits set | Before activation | After activation |
| --- | --- | --- |
| none | Accept | Accept |
| 5, 6 | Reject | Accept |
| 5 | Reject | Reject (both bits required) |
| 6 | Reject | Reject (both bits required) |
| 2, 5, 6 | Reject | Accept; timestamp in slots 1-2 |
| 0, 1, 5, 6 | Reject | Accept; timestamp in slots 2-3 |
| 7 | Reject | Reject (reserved) |
| 5, 6, timestamp = 0 | Reject | Accept |
| 5, 6, timestamp = u64::MAX | Reject | Accept |
