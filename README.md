# Integration & Derivatives for Logarithms & Exponents

**MAT140 Calculus I Quiz App — Midlands Technical College**  
Cengage WebAssign Section 5 review and exam preparation

<img width="446" alt="image" src="https://github.com/user-attachments/assets/1a1ee82c-f87a-41c1-af76-af00f2c007e6" />


An interactive, single-page study app for practicing Calculus I integration rules, exponential and logarithmic derivatives, exponent laws, and logarithm laws. The app emphasizes memorization, mnemonic hints, and mathematical pattern recognition through randomized, written-answer questions rather than multiple choice.

Link to live app: https://realityexpander.github.io/MAT140-Quiz-App-Integration-Derivatives-Logarithms-Exponents/

## Getting started

1. Download [`index.html`](index.html) from this repository.
2. Open the HTML file in a modern web browser (Safari, Chrome, Firefox, or Edge).
3. Select a topic and question mode, write your answer, and click **Check answer** or press **Enter**.

No installation, build process, account, or server is required. An internet connection enables the MathLive visual equation editor; a built-in plain-text editor, math preview, and keypad are available offline.

## Features

- 68 question templates with randomized coefficients, exponents, bases, functions, and integration limits.
- Free-response mathematical input with the [MathLive](https://mathlive.io/) equation editor.
- Mathematical equivalence checking, including implicit and explicit multiplication.
- Mnemonic hints, correct-answer feedback, unlimited retries, and skip/show-answer controls.
- First-attempt percentage score, correct-answer count, streak, and rule coverage tracking.
- Optional extra practice for missed rules and optional enforcement of `+C` for indefinite integrals.
- Expandable study sheet with formulas, memory phrases, and an illustrated logarithm-to-exponential mnemonic.
- Light and dark themes with blue and yellow feedback colors.
- ChatGPT chat that generated the app: https://chatgpt.com/share/6b22e774-d594-83ea-b410-2f77ed8efdcf
- Dev link for conversation: https://chatgpt.com/g/g-p-6aa6dd2188ec8191871204bd636ff63f-mat-140-calculus-i-stuff/c/6b08d07c-e5b0-83ea-8670-ab54127fb55c

## Topics covered

| Topic | Templates | Material |
| --- | ---: | --- |
| Basic integration | 6 | Constants, powers, reciprocals, linearity, radicals |
| Exponential and logarithmic integrals | 3 | Natural and other exponential bases, logarithmic pattern |
| Key trigonometric integrals | 6 | Sine, cosine, tangent, cotangent, secant, cosecant |
| Trig derivative reversals | 4 | Secant/cosecant squares and products |
| Inverse trig integrals | 3 | Arcsine, arctangent, arcsecant |
| U-substitution | 6 | Power, logarithm, exponential, trig, and constant-factor patterns |
| Definite integrals and symmetry | 7 | Fundamental Theorem of Calculus, odd/even functions, integration limits |
| Exponential and logarithmic derivatives | 7 | Natural and arbitrary bases, common logarithms, absolute values, chain rule |
| Exponent laws | 7 | Zero, one, product, quotient, power of a power, negative and fractional powers |
| Logarithm laws | 11 | Expanding, condensing, inverse relationships, change of base |
| Logarithmic/exponential conversions | 8 | Find a missing base, argument, or exponent, including natural-base equations |
| **Total** | **68** | |

## Practice modes

| Mode | Description |
| --- | --- |
| Formula recall | Practice fixed examples to memorize the rules. |
| Randomized problems | Apply the rules to varying expressions and values. |
| Mixed | Combine formula recall and randomized problems. |

## Mnemonics

| Rule | Memory phrase |
| --- | --- |
| Power integration | Raise and divide. |
| Reciprocal integration | One over becomes log. |
| Natural exponential derivative | Copy and multiply by the inner derivative. |
| Other-base exponential | Differentiate UP, integrate DOWN (multiply or divide by ln(base)). |
| Logarithmic derivative | Derivative over original; for other bases, ln(base) goes below. |
| Trig integration | Integrate clockwise; log of the denominator; square gives the partner. |
| U-substitution | Inside, derivative, replace, integrate, restore. |
| Definite integrals | Upper minus lower. |
| Symmetric limits | Odd cancels; even doubles. |
| Exponent laws | Multiply → add; divide → subtract; power of a power → multiply. |
| Logarithm laws | Multiply inside → add outside; divide inside → subtract outside; power comes down. |
| Logarithmic/exponential conversion | Follow a → c → b: log base a of b equals c if and only if a raised to c equals b. |

## Answer notation and grading

For example, the antiderivative of `6x^2` can be entered as `2x^3+C`, `2*x^3+C`, or `6x^3/3+C`.

- Use `ln(x)` for natural logarithms, `log(x)` for base 10, and `log_2(x)` for a specified base.
- Use `sqrt(x)`, `cbrt(x)`, `abs(x)`, and `arctan(x)` in plain-text mode.
- Include `+C` for indefinite integrals when the corresponding option is enabled.
- Algebraic simplification questions may require the requested answer form, not merely an equivalent copy of the question.

Answers are graded locally using a custom expression parser, automatic differentiation, and numerical sampling. This accepts many equivalent expressions, but is not a full symbolic computer algebra system (CAS); unusual equivalent expressions may be rejected. Only the first graded attempt determines the score, and hints do not deduct points.

## Keyboard shortcuts

| Mac shortcut | Action |
| --- | --- |
| `Enter` | Check answer / next question |
| `Option + H` | Toggle mnemonic hint |
| `Option + R` | Reveal answer |
| `Option + N` | Next question after grading |

## Technical details

- HTML5, CSS, and vanilla JavaScript in one file.
- Native MathML rendering and MathLive 0.108.1 loaded from jsDelivr when available.
- Embedded mnemonic graphic; no separate image files required.
- Responsive layout for desktop and smaller screens.
- Local session statistics; answers are not submitted to a server.
- Can be hosted as a static HTML page using GitHub Pages.

## Version history

| Version | Changes |
| --- | --- |
| v1 | Initial integration quiz with randomized written-answer questions and mnemonics. |
| v2 | Added exponential/logarithmic derivatives, algebraic laws, and missing-value conversion problems. |
| v3 | Added the revised curved-arrow logarithmic/exponential mnemonic. |
| v4 | Updated title, course subtitle, version footer, copyright, and GitHub link; quiz functionality unchanged. |

**Current version:** `V4.12.51.21.11.27.2026`

## Author

©2026 Chris Athanas

Source code on [GitHub](https://github.com/realityexpander/MAT140-Quiz-App-Integration-Derivatives-Logarithms-Exponents).

Independent educational study aid; not an official Midlands Technical College or Cengage product.
