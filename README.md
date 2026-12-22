# Erdős problem 1060: how often is k σ(k) = n?

The problem asks for a uniform little-o estimate for the number of solutions k of `k σ(k) = n`, where σ is the sum of divisors. This work **does not prove** that estimate. It gives partial bounds and exact certificates for collisions.

## Results

- Partial general coefficient `C1 = (1/2) log(1 + 1/sqrt(2)) = 0.267399998369785...`, from the supplied manuscript and its audit.
- Cubefree coefficient `(1/2) log(phi)`.
- A classification of exchanges with three changed prime bases, which reduces cubefree exchanges to `12 <-> 14` after cancellation.

Both coefficients are positive constants, so they are far from little-o. See the [proof audit](reports/Erdos_1060_Proof_Audit.pdf) and the [claim and source ledger](research/research_artifacts/claim-source-ledger.md).

## What is here

| Path | Contents |
|---|---|
| [research/report-source.md](research/report-source.md) | Full research note |
| [research/](research) | Notes, C++ and Python programs, review reports |
| [reports/](reports) | PDF reports |
| [evidence/](evidence) | Exact datasets and outputs as ZIP archives |
| [verification/](verification) | Output of the checks |
| [claude-original/](claude-original) | The original scratch note |

## How to check

Python 3.10 or newer, without `-O`:

```sh
python3 tools/unpack_evidence.py
cd research/erdos1060_audit_20260907
python3 -B verify_audit.py
python3 -B agent_reviews/verify_selected_certificates.py
python3 -B agent_reviews/verify_three_base_exchanges.py
```

All three passed on 7 October 2026, including every cap-two three-base exchange pattern on the 669 primes below 5000. The historical census through 10^16 was not rerun.

## Credits

Prepared with AI assistance. Internal reviews are not external validation or a priority proof. Problem source: [Thomas Bloom's page](https://www.erdosproblems.com/1060). Other problems: [index](https://github.com/cubres/erdos-research-index).

## Licence

Our own programs are under the [MIT licence](LICENSE). Manuscripts and third-party material are not covered by it.

Working log: [docs/LOG.md](docs/LOG.md).
