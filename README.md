# non4566-source

**Small Python tools for engineering work that has to be reproducible.**

I build command-line tools that turn hand-waved numbers and files into something
you can re-run and check: backtests that charge real fees, quantity take-offs
that show their wastage rates, and `.env` files that are validated against a
schema before they reach a server. One command to start, tests included, no
service to sign up for.

## What I work on

- **Algorithmic trading, honestly measured** — backtesting Upbit KRW spot
  strategies with fees, slippage, an out-of-sample split and a BTC regime filter,
  so a strategy that only works in an uptrend stops pretending otherwise.
- **Construction engineering automation** — quantity take-off, wastage and
  per-part reporting for Korean building sites (concrete, formwork, rebar,
  finishes), as a library and a CLI.
- **Environment safety** — `.env` files checked against the schema written in
  `.env.example`, so missing keys, mistyped ports and undocumented variables fail
  in CI instead of on deploy day.
- **Python CLI tools** — standard library first, predictable output formats
  (Markdown / CSV / JSON), tests from day one.

## Projects

### [upbit-oos-backtester](https://github.com/non4566-source/upbit-oos-backtester)

Cost-aware out-of-sample backtester for Upbit KRW spot strategies.
0.05% fee per side + configurable slippage, risk-equal position sizing,
stop/target/time-stop, BTC EMA regime gate with per-regime reporting, and
acceptance gates (profit factor, expectancy, trade count) before paper trading.
No API keys needed for the demo.

```bash
python -m upbit_oos.cli --demo
```

`Python` · `pytest` · `GitHub Actions` · no runtime dependencies

### [k-const-qty](https://github.com/non4566-source/k-const-qty)

Quantity take-off and wastage calculator for Korean building construction.
Concrete volume, formwork contact area, rebar weight (`d²/162.2` kg/m), tile and
block counts, mortar volume — per part, with field-typical wastage rates and
Markdown/CSV/JSON export.

```bash
python -m k_const_qty demo
```

`Python` · `pytest` · `GitHub Actions` · no runtime dependencies

### [envguard](https://github.com/non4566-source/envguard)

Zero-dependency CLI that validates `.env` against the rules written into
`.env.example`. Inline annotations (`@required`, `@optional`,
`@type:int|float|bool|url|email`, `@regex:<pattern>`) catch missing keys, empty
required values, duplicate keys and type mismatches; `--strict` also flags
variables nobody documented. `envguard sync` writes a redacted `.env.example`
from a real `.env`, so secrets stay out of the template. Predictable exit codes
(`0` pass, `1` validation error, `2` file/usage error) and `--format json` for CI.

```bash
pip install -e .
envguard check --strict --format json
```

`Python` · `unittest` · `GitHub Actions` · standard library only · pre-commit hook

## How I build

1. **Costs and assumptions first.** A strategy or a quantity is only as good as
   the fees, wastage and edge cases it accounts for. Those are explicit inputs,
   never hidden defaults.
2. **Tests before features.** Every formula and every exit rule has a test that
   pins the number, including the ugly cases (gap through a stop, float noise
   adding a whole tile, a port typed as `abc`).
3. **Boring dependencies.** Standard library unless something really earns its
   place. If it needs a network call to demo, it is not finished.
4. **Readable output.** A table you can paste into a report, and a JSON file you
   can diff.

## Currently

Maintaining the three projects above and using them on real work. Bug reports and
small, tested pull requests are welcome as issues on any of the repositories.

## Contact

Open an issue on any repository — that is the fastest way to reach me.

All projects are MIT licensed.

---

간단히: 실제 비용을 반영한 백테스트, 건축 물량산출, `.env` 스키마 검사를 설치 후
바로 실행되는 작은 Python CLI로 만듭니다. 각 저장소의 `README`에 사용법과 계산
기준을 정리해 두었습니다.
