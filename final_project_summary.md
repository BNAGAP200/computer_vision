# Final Project Evaluation Summary

## Corpus
- Research papers: 100
- Indexed passages: 9,356
- Benchmark questions: 25

## Measured Results
- Completed evaluations: 25/25
- Vector paper Recall@5: 0.680
- Multi-hop paper Recall@5: 0.780
- Citation-ID validity: Not measured
- Average multi-hop latency (seconds): 106.924

## Not Yet Established
- Human-verified answer correctness
- Claim-level faithfulness
- Full generated-answer baseline comparison
- Additional ablations

## Interpretation
Paper Recall@5 measures whether the candidate research
papers appear in the five retrieved passages.
It does not establish full evidence relevance.

Citation-ID validity checks whether cited chunk identifiers
exist in the collection, not whether they support the claims.

Draft reference answers need human review before they can
serve as gold-standard evaluation references.
