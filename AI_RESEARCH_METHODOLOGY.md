# AI research methodology and contributions — GMC v0.53.0

**Gravitating radiation without rest mass: conditional obstructions to dynamical and optical cosmic acceleration**  
Pietro Risi — Independent research — 8 December 2026  
Preprint candidate, not peer reviewed. This statement concerns the methods and provenance of the investigation, not a certification of scientific novelty or repository eligibility.

## 1. Origin and human direction

The starting question was the author's: how can radiation with zero invariant mass exert or experience gravity? The inquiry subsequently distinguished ordinary relativistic gravitational coupling from hypothetical mechanisms of actual or apparent cosmological acceleration. The author set the general objectives, directed or authorized successive research stages, requested documentation of excluded mechanisms and their domains of validity, and chose to consolidate the results instead of pursuing every speculative branch. He supplied earlier project materials and the separate AI-review reports and artifacts; he requested the compact preprint format and the inclusion of the historical master, and approved CC BY 4.0 for original text/data and MIT for original code.

These are documented forms of research direction and editorial oversight. They are not evidence that the author personally derived the equations, independently verified each source, or manually reproduced the calculations. The current record does not establish that level of human technical validation. The author must review this account and take responsibility for the actual content before release. Human involvement should not be inferred simply from a large number of checkpoints or approval messages.

## 2. Division of contributions

| Research activity | Recorded contribution |
|---|---|
| Original question and overall objectives | Human author; developed through interaction with ChatGPT |
| Candidate models, investigative alternatives and mathematical methods | Interactive process with substantial suggestions and development by ChatGPT |
| Central mathematical arguments, reductions, estimates and proof drafting | Substantial ChatGPT contribution; not represented as unaided human derivation |
| Scientific literature searches and attribution checks | AI-assisted searches and examination of available sources; source access limitations recorded in the historical master and supplement. Independent human verification of all claims is not established |
| Scientific code, symbolic/numerical analysis, figures | ChatGPT-generated or assisted programs executed in computational environments; results are the outputs of the specified model computations |
| Selection, continuation or closure of stages | Human direction or approval of AI-proposed stages; failed checks and exclusions preserved |
| Independent-style analytical checks and critical assessment | Claude (Anthropic), in a separate AI review process; author supplied reports and later code/logs |
| Drafting, typesetting and revision | Substantially AI-assisted; human author chooses the release and accepts responsibility for it |

AI tools were ChatGPT (OpenAI) and Claude (Anthropic). Exact versions/configurations are not reliably recorded for every historical interaction; they are not reconstructed or guessed. Neither tool is an author, creator or contributor in repository metadata. Their roles are described here as tools, not accountable authors.

## 3. Investigative and verification workflow

1. Specify an action, field ansatz or optical protocol, and the mathematical and physical hypotheses under which a result could hold. Distinguish the question from a conjecture and the conjecture from a theorem.
2. Develop analytic arguments and candidate counterexamples. Use symbolic and rational arithmetic where appropriate; compare alternative algebraic reductions and keep the range of validity explicit.
3. Where numerical work is needed, execute documented code, retain input parameters, diagnostics, output files and environment information. Distinguish convergence comparisons and finite samples from interval certificates or general existence/stability theorems.
4. Review the literature to attribute known results and delimit the model-specific contributions. Record unavailable primary sources and partial checks rather than inventing reference details. Do not equate absence of a match in a targeted search with proof of priority.
5. Keep negative outcomes and failed formulations. For example, the conformal-gauge hyperbolicity obstruction was recorded as a failure in its specified planar setting; the alternative modified-harmonic formulation was pursued conditionally; the finite dynamical candidate was frozen after the sign reversal in the relative deceleration. These are not universal exclusions of all nonminimal theories.
6. Consolidate the results into a bounded theoretical paper and subject the mathematical claims to critical scrutiny. Separate the AI-based re-review from a human/editorial review and preserve the original frozen paper and artifacts.

The general master is a chronological research archive, not a log of verified human proofs. It includes obsolete intermediate conclusions, exploratory paths, and subsequent restrictions, and must be read with its later corrections. The current compact paper is the authoritative synthesis. Private conversation transcripts, reviewer-written scripts/reports and external unpublished project masters are not part of this public candidate.

## 4. What the computational evidence does and does not show

The supplement provides the research programs, synthetic model outputs, rational certificates, archived numerical runs, parameters, logs, provenance and dependency information. Its historical source and bibliography are retained for the historical checks; the current preprint and current LaTeX source are distributed separately. SymPy, NumPy, SciPy and Matplotlib perform symbolic algebra, array operations, integration and visualization. The pinned versions and replay commands are in the supplement.

- The optical obstruction in the constant-coefficient dust–radiation FLRW probe model is an analytic conditional statement. Its 200-bin rational certificate is available for inspection and replay. The bound is z < 0.344; it is not a measured redshift threshold in the actual universe.
- The small-correction and phase-contrast conditions apply to the finite independent-band reduced system, not automatically to a single Maxwell field or a quantum photon gas.
- The disformal-ray energy-condition result uses a positive kinetic measure and the stated metric and foliation assumptions. It is not a new general theory of gravity.
- The four K12 integrations use the specified planar ansatz, two grid sizes and a finite time window. They were repeated with the same solver, including in the separate AI review, not with a separately implemented PDE solver. The finite diagnostics are not an error-certified continuum solution. The data are synthetic calculations, not astronomical observations or experimental measurements. No data fit or dark-energy explanation is established.

The numerical files are not treated as evidence merely because an AI described them. Replay checks compare actual generated outputs with archived outputs and hashes. An identical output verifies reproducibility of the implementation in the tested environment; it does not prove that the implementation is correct or the physical model is viable.

## 5. Separate AI assessment and its limits

The author supplied the Claude reports on the early and revised manuscripts. The report of 7 December 2026 described alternative mathematical derivations, a separate rational certificate and four successful PDE reruns. The 8 December targeted report accepted all sixteen previous correction items, and the author supplied `GMC_v049_AI_review_artifacts.zip`. The archived outputs matched the four K12 outputs. The targeted check and six other reviewer scripts were replayed; a further historical optical script was interrupted, with its exact block reproduced through a modified replay. Remote executions are not independently authenticated. The artifacts and reports are retained internally with hashes, not redistributed in this public candidate. See the historical master for the scope of those checks.

The reports are model-generated, not authenticated human peer review, not an editorial decision, and not a substitute for human expertise. In particular, they do not establish priority, independent PDE implementation, general physical viability, or correctness of every historical calculation. The mathematical body of this edition is unchanged from the compact v0.51.0 manuscript; the v0.49.0 scientific paper was the target of the last AI review. This updated disclosure has not been separately reviewed by a human specialist.

## 6. Human validation and publication gate

Independent human verification of all derivations, literature claims and research code has not been established. A human technical reading of the central proofs, inspection of the solver and source checks, and final confirmation of third-party rights are recommended before public deposition. No claim is made that the human author personally executed or independently checked every computation. The author retains responsibility for assessing the scientific content, confirming this description of contributions, and deciding whether and where to publish.

Zenodo's policy on generative AI asks that work be grounded in research carried out by the authors and that substantive use of AI be disclosed in the record description. Our explicit disclosure and reproducibility package do not by themselves establish that the human research-basis requirement is met. Given the substantial AI role in the core arguments, clarification from Zenodo support is recommended before any submission. The author supplied the reserved DOI https://doi.org/10.5281/zenodo.24981166; public registration was not verified at preparation. The identifier does not establish platform approval or completed publication.

Operational references (consulted 8 December 2026; these are repository policies, not scientific evidence):

- Zenodo, *What is your usage policy for generative AI for depositors?* https://support.zenodo.org/help/en-gb/13-policies/227
- Zenodo, *What content is not suitable for Zenodo?* https://support.zenodo.org/help/en-gb/2-safelisting-spam/141-what-content-do-you-consider-spam

License: CC BY 4.0 for original text and data, MIT for original research software, subject to the scope in LICENSES.md. No third-party material is relicensed by this statement.
