# Evidence and further reading

The principles in the skill combine empirical research, established
software-writing practice, and editorial judgment. The studies below do **not**
prove that one particular formatting style maximizes reading pleasure. They help
identify measurable aspects of readability, comprehension, and comment quality;
subjective enjoyment still needs direct evaluation with real readers.

1. **Buse & Weimer (2010), _Learning a Metric for Code Readability_.** Empirical
   model of perceived code readability. Useful for understanding measurable
   visual features, with the limitation that perceived readability is not the
   same as comprehension or enjoyment. https://doi.org/10.1109/TSE.2009.70
2. **Miara et al. (1983), _Program Indentation and Comprehensibility_.** Classic
   study of indentation and comprehension; context-dependent evidence rather
   than a universal indentation prescription. https://doi.org/10.1145/182.358437
3. **Knuth (1984), _Literate Programming_.** Foundational argument for treating
   programs as explanations addressed to humans; inspiration, not a requirement
   to use WEB-style literate programming. https://doi.org/10.1093/comjnl/27.2.97
4. **Hu et al. (2022), _Practitioners' Expectations on Automated Code Comment
   Generation_ (ICSE).** Interviews, survey, and literature review showing
   practitioners care about additional information, concision, usage, and design
   rationale. https://doi.org/10.1145/3510003.3510152
5. **Katzy et al. (2025), _A Qualitative Investigation into LLM-Generated
   Multilingual Code Comments and Automatic Evaluation Metrics_ (PROMISE).**
   Taxonomy of errors in generated comments and limitations of automatic quality
   metrics. https://doi.org/10.1145/3727582.3728683
6. **Rust API Guidelines.** Practical conventions for predictable public Rust
   APIs and documentation. https://rust-lang.github.io/api-guidelines/
7. **Diátaxis.** A framework distinguishing tutorials, how-to guides, reference,
   and explanation by reader need. https://diataxis.fr/
8. **The Documentation System (NixOS).** Nix/NixOS documentation ecosystem and
   module-option references for domain-specific calibration.
   https://nixos.org/learn/

## How to improve this skill

Maintain a small corpus of before/after examples with explicit reasons. Prefer
paired examples that preserve behavior and differ in structure or prose. Ask
experienced readers to compare _ease of understanding_, _reading pleasure_, and
_confidence in making a change_ separately. Record disagreements and exceptions.
Update the principles when repeated evidence contradicts them; do not add new
rules merely because they sound elegant.
