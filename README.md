# RPN Calc

A classic-style Reverse Polish Notation (RPN) calculator for iPhone, for finance, statistics and science.

<!-- Add a screenshot here once the page is set up, e.g. ![RPN Calc](screenshot-1-keypad.png) -->

## Features

- **Finance:** time value of money (n, i, PV, PMT, FV) with BEGIN/END modes, amortization, cash flows with NPV and IRR, percentages, and date math (days between dates, actual and 30/360)
- **Statistics:** mean, standard deviation, weighted mean, linear regression and correlation
- **Science:** trig in degrees, radians or grads, logs and powers, factorial and gamma, permutations and combinations
- **RPN done right:** four-level stack, LSTx, 20 storage registers, and continuous memory that keeps your work between launches
- **Feels like the real thing:** a skeuomorphic keypad with haptic key clicks, plus f and g keys that light up the functions they unlock
- **Built-in help:** press **f**, then **÷** for a searchable key reference, worked examples and error codes
- **Copy and paste:** touch and hold the display

## Getting started

RPN has no = key. Key in the numbers first, then press the operation:

| To calculate | Press | Result |
|---|---|---|
| 3 + 4 | `3` `ENTER` `4` `+` | 7 |
| (3 + 4) × 5 | `3` `ENTER` `4` `+` `5` `×` | 35 |
| Monthly payment on a $200,000, 30-year loan at 6% | `30` `g` `n`, `6` `g` `i`, `200000` `PV`, `0` `FV`, `PMT` | −1,199.10 |

Money you pay out is shown as negative, and money you receive as positive.

## Support

Questions, bug reports or feature ideas? Email vadersurfer@icloud.com.

## Privacy

RPN Calc collects no data. See the [privacy policy](privacy.md).
