# David M. Kreps: Sequential Equilibrium, the KMRW Reputation Model, and Corporate Culture

- Date: 2026-12-12 11:12 (Asia/Shanghai)
- Field: Economics
- Status: Open — formal statement, NOT proved

## Background

David Marc Kreps (born 1950) is an American game theorist and economic theorist. He earned an A.B. in mathematics from Dartmouth College in 1972 and a Ph.D. in operations research from Stanford in 1975 (supervised by Evan Porteus), then joined the Stanford Graduate School of Business in 1975, becoming a full professor in 1980 and later the Adams Distinguished Professor of Management, Emeritus; he served as Senior Associate Dean from 2000 to 2009.

His canonical contributions sit at the intersection of non-cooperative game theory, dynamic choice, asset pricing, and organizational economics:

1. Kreps and Wilson (1982), "Sequential Equilibria," Econometrica 50(4):863-894, define sequential equilibrium: a strategy profile together with a consistent system of beliefs that satisfies sequential rationality at every information set, refining sub-game perfection for imperfect-information dynamic games.
2. Kreps and Wilson (1982), "Reputation and Imperfect Information," Journal of Economic Theory 27(2):253-279, model an incumbent monopolist who fights entry to build a fighting reputation when there is a positive prior probability that he is the strong type.
3. Kreps, Milgrom, Roberts, and Wilson (1982), "Rational Cooperation in the Finitely Repeated Prisoners' Dilemma," Journal of Economic Theory 27(2):245-252, the KMRW reputation model: with a positive prior probability of a committed cooperative type, reputation can support rational cooperation through most of a finitely repeated horizon.
4. Harrison and Kreps (1979), "Martingales and Arbitrage in Multiperiod Securities Markets," Journal of Economic Theory 20(3):381-408, link absence of arbitrage to the existence of a risk-neutral probability measure under which prices are martingales.
5. Kreps (1990), "Corporate Culture and Economic Theory," models corporate culture as a set of focal principles that handle unforeseen contingencies and as a credible employer reputation that mitigates hold-up and short-run opportunism.

Recognition (non-Nobel): the 1989 John Bates Clark Medal (AEA); the 2007 CME Group/MSRI Prize in Innovative Quantitative Applications; 2010 Distinguished Fellow of the AEA; the 2018 NAS John J. Carty Award for the Advancement of Science (shared with Milgrom and Wilson); the 2018 Erwin Plein Nemmers Prize in Economics (Northwestern); member of the NAS and Fellow of the AAAS and the Econometric Society; Guggenheim Fellow (1989-90) and Sloan Fellow (1983-85). His 1990 Clarendon Lectures, Game Theory and Economic Modelling, has been translated into at least eight languages.

## Proposition

The open formal statement tracks the KMRW mechanism: in a finitely repeated prisoners' dilemma with two possible types of player (a committed cooperative type with positive prior probability and a rational strategic type), characterize the sequential-equilibrium strategy profile under which rational cooperation is sustained until a bounded number of final rounds, given a sufficiently high discount factor. The companion idea from Kreps-Wilson is that an incumbent with a positive prior probability of the strong type fights early entry in every sequential equilibrium with plausible beliefs, so that any acquiescence reveals weakness.

## Expected Contribution

A clean formal treatment would connect sequential rationality, consistent beliefs, and reputation building, clarifying when repeated interaction and private types substitute for external enforcement of cooperation. It underpins modern analysis of long-run relationships, firm reputation, industrial entry deterrence, and the relational-contract view of the firm.

## Limits and Risks

- This is a tracking repository for a high-impact candidate direction, not an asserted prize prediction. Kreps has not received the Nobel Memorial Prize in Economic Sciences.
- Paul Milgrom and Robert Wilson received the 2020 prize for auction design; Kreps is a co-author of the KMRW paper but was not part of that award, and this repository focuses on sequential equilibrium, reputation, and corporate culture rather than auctions.
- Equilibrium multiplicity and the dependence on off-equilibrium beliefs remain open modeling choices; the formal statement here is a stub and is not proved.
- The cloud runtime has no Lean toolchain or Mathlib cache, so lake build success is not guaranteed and `sorry` does not denote a completed proof.

## References

1. Stanford GSB faculty page, David M. Kreps (bio, awards, publications): https://www.gsb.stanford.edu/faculty-research/faculty/david-m-kreps
2. Stanford GSB, "David Kreps: Master of Economic Modeling" (2017 symposium profile): https://www.gsb.stanford.edu/experience/news-history/david-kreps-master-economic-modeling
3. American Economic Association, Journal of Economic Perspectives, "In Honor of David Kreps, Winner of the John Bates Clark Medal" (1990, DOI 10.1257/jep.4.3.149): https://pubs.aeaweb.org/doi/pdf/10.1257/jep.4.3.149
4. Kreps and Wilson, "Reputation and Imperfect Information" (1982, JET 27(2):253-279), course mirror PDF: https://pages.ucsd.edu/~bslantchev/courses/pdf/kreps-jet1982v27n2.pdf
5. NobelPrize.org, all prizes in economic sciences (used to verify Kreps has not been awarded): https://www.nobelprize.org/prizes/lists/all-prizes-in-economic-sciences/all/

## Repository Structure

- README.md: Chinese abstract (this file's aligned counterpart).
- README.en.md: this English abstract.
- Topic.lean: `namespace NobelDaily` open-problem stub.
- lakefile.toml: Lake build file; lean_lib and defaultTargets are named NobelDaily.
- lean-toolchain: leanprover/lean4:v4.37.0-rc1.
- .gitignore: ignores /.lake, *.olean, *.ilean, lake-manifest.json.
- CHANGELOG.md: bilingual 0.1.0 initial entry.

## License

Apache-2.0.

## Honesty Boundary

"Worthy of a prize" here is a selection judgment based on public visibility and influence; it is not a prize prediction and does not represent original research results. The cloud has no Lean toolchain or Mathlib cache, lake build success is not guaranteed, and `sorry` marks an open goal rather than a completed proof.
