# Finite WOTS+C counter exhaustion across a signing budget

PR 152 reports unbounded mean work for the balanced full-word decoder and leaves finite-counter exhaustion open. Its two full-word witnesses each require two WOTS+C encodings per signature. The following table gives the **smallest common trial limit N** that makes the union bound on any exhausted WOTS+C counter through the indicated query budget at most 2⁻¹²⁸. The split-height row uses the two different targets in PR 154 and an explicit 256-bit balanced decoder for each. [PR 152](https://github.com/MuncleUscles/post-quantum-signatures/pull/152) · [PR 154](https://github.com/MuncleUscles/post-quantum-signatures/pull/154)

| Profile | Queries | Uniform bits per attempt | N trials per layer | Minimum whole counter width for this certificate |
| --- | ---: | ---: | ---: | ---: |
| Radix 24, 28 digits, sum 480 | 65,536 | 150 | 166,301,951 | 28 bits |
| Radix 22, 29 digits, sum 450 | 1,048,576 | 151 | 119,826,434 | 27 bits |
| Radix 22, 29 digits, sums 455 and 445 | 1,048,576 | 256 | 244,512,466 | 28 bits |

At the study's four-byte counter width, when every counter value is tried, the first two union bounds are at most 2⁻³⁷²⁷ and 2⁻⁵³¹⁹, respectively. These are availability estimates for WOTS+C grinding under independent ideal draws within each search. They do not bound failures in other signing stages, prove signature security or change the witness serialization.

For radix w and length l, let D be the number of digit strings summing to the layer target. With b input bits the balanced decoder has success probability p = D floor(2ᵇ / wˡ) / 2ᵇ. After N independent trials a given layer exhausts with probability (1−p)ᴺ. For q signatures the campaign union bound is q times the sum of those tails over the layers. Independence across signatures and layers is unnecessary for this bound. The reported minimum is sharp for the bound. A search cap below this threshold need not cause actual aggregate failure above the target.

Save the Python block below as counter_tail.py and run `python3 counter_tail.py`. It obtains D by inclusion–exclusion, encloses each failure probability in a 6,500-bit fixed-point interval, squares and multiplies with outward rounding, and uses monotonicity to bracket the least feasible integer N between adjacent trial counts. This finite computation depends only on the listed witness parameters and the Python standard library.

```python
"""Integer interval certificates for bounded independent WOTS+C draws."""
from math import comb

SCALE = 1 << 6500


def multiply(left, right):
    lo = left[0] * right[0] // SCALE
    hi = -(-left[1] * right[1] // SCALE)
    return lo, hi


def tail(success, draw_space, attempts):
    numerator = (draw_space - success) * SCALE
    factor = numerator // draw_space, -(-numerator // draw_space)
    value = SCALE, SCALE
    while attempts:
        if attempts & 1:
            value = multiply(value, factor)
        factor = multiply(factor, factor)
        attempts >>= 1
    return value


def below(success, space, calls, n):
    lo, hi = tail(success, space, n)
    if hi * calls * (1 << 128) <= SCALE:
        return True
    assert lo * calls * (1 << 128) > SCALE, "insufficient interval precision"
    return False


for w, length, s, b, queries in [(24,28,480,150,16),(22,29,450,151,20)]:
    words = sum((-1)**j * comb(length,j) * comb(s-j*w+length-1,length-1)
                for j in range(min(length,s//w)+1))
    space = 1 << b
    successes = (space // w**length) * words
    calls = 2 << queries
    low, high = 0, 1 << 32
    assert below(successes, space, calls, high)
    while high - low > 1:
        mid = (low + high) // 2
        if below(successes, space, calls, mid):
            high = mid
        else:
            low = mid
    bits = (high-1).bit_length()
    assert below(successes, space, calls, 1 << bits)
    assert not below(successes, space, calls, 1 << (bits-1))
    lo, hi = tail(successes, space, 1 << 32)
    scaled_lo, scaled_hi = calls * lo, calls * hi
    exponent = (SCALE // scaled_hi).bit_length() - 1
    assert scaled_lo * (1 << (exponent + 1)) > SCALE
    print(w, "minimum trials", high, "counter bits", bits,
          "32-bit union-bound exponent", exponent)

# PR 154's unequal targets share one 256-bit balanced-decoder convention.
w, length, space, q = 22, 29, 1 << 256, 1 << 20
success_by_target = []
for s in (455, 445):
    words = sum((-1)**j * comb(length,j) * comb(s-j*w+length-1,length-1)
                for j in range(min(length,s//w)+1))
    success_by_target.append((space // w**length) * words)


def mixed_below(n):
    bounds = [tail(x, space, n) for x in success_by_target]
    multiplier = q << 128
    if sum(hi for lo, hi in bounds) * multiplier <= SCALE:
        return True
    assert sum(lo for lo, hi in bounds) * multiplier > SCALE
    return False


low, high = 0, 1 << 32
assert mixed_below(high)
while high-low > 1:
    mid = (high+low)//2
    if mixed_below(mid):
        high = mid
    else:
        low = mid
print("split-height PR 154 minimum common trials", high, "bits", (high-1).bit_length())
```
