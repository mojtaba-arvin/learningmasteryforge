# Capability discovery questions

These questions identify evidence needed to validate LearningMasteryForge. They are intentionally open and do not prescribe a package, schema, API, runtime, architecture, or implementation.

## Ownership and consumers

1. Who is the accountable maintainer for the shared learning and assessment capability?
2. Which concrete products or repositories need these primitives today?
3. Which consumers have explicitly confirmed that they would adopt a shared contract?
4. Which learner and assessment workflows are genuinely common across those consumers?
5. What maintenance commitment can the canonical owner make?

## Learner models and skill graphs

6. Which learner context and progress concepts are shared by confirmed consumers?
7. How do consumers define skills, learning objectives, and prerequisite relationships?
8. Which skill graph relationships are reusable and which are curriculum-specific?
9. How are learner-model changes and skill-definition versions handled?
10. What information is needed to distinguish observed activity from inferred progress?

## Rubrics, assessment, and mastery

11. Which assessment and rubric concepts are common across consumers?
12. How are rubric criteria, scoring rules, and assessment context defined?
13. What does mastery mean for each consumer and how is it evidenced?
14. How should the capability avoid imposing a universal mastery threshold?
15. Which assessment interoperability standards, including QTI, are required?
16. How should assessment versions and content links remain traceable?

## Adaptive review and content links

17. Which review workflows are common across consumers?
18. Who owns pedagogical policy and review priorities?
19. How should the basis for a review recommendation be explained?
20. How are learning content, skills, objectives, and assessments linked?
21. How should missing, outdated, or incompatible content links be handled?

## Contracts, compatibility, and distribution

22. What stable versioned contract is shared by confirmed consumers?
23. Which supported runtimes and dependency policies are required?
24. What compatibility and deprecation expectations do consumers require?
25. What consumer-facing acceptance tests and conformance fixtures are needed?
26. Is a package, SDK, adapter, or another form the smallest suitable distribution?
27. What evidence would justify a separately deployed service rather than reusable primitives?

## Pedagogical ownership and learning outcomes

28. Which curriculum, pedagogy, learner policy, and learning outcomes must remain consumer-owned?
29. How should a consumer express its own mastery criteria without changing shared primitives?
30. What evidence is needed before making claims about assessment accuracy or learning gains?
31. How should the product distinguish activity, assessment evidence, and demonstrated mastery?

## Privacy, security, and data governance

32. What learner and assessment data is necessary for the shared capability?
33. Which student, parent/guardian, educator, institution, and tenant boundaries must be preserved?
34. What access, retention, deletion, correction, export, and audit requirements apply?
35. How should unauthorized, stale, malformed, or conflicting inputs fail explicitly?
36. Which educational records or assessment responses are sensitive?

## Evidence needed before stronger claims

Before documenting a stable shared contract or adoption claim, obtain:
- Explicit maintainer and consumer confirmation.
- Representative learner and assessment workflows from at least two consumers.
- A stable versioned contract and compatibility policy.
- Consumer-facing acceptance tests and conformance fixtures.
- Documented curriculum, pedagogy, learner-policy, and mastery ownership boundaries.
- Standards alignment evidence where required.
- Privacy, data rights, retention, and security review.

Until then, ownership, consumers, stable contracts, compatibility, conformance, and distribution remain unresolved.
