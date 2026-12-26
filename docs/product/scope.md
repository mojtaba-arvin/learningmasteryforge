# Capability scope and boundaries

## Scope statement

LearningMasteryForge explores reusable learning and assessment primitives for learner models, skill graphs, rubrics, mastery tracking, adaptive review, and content links, with curriculum and pedagogical policy retained by consumers.

This document defines capability themes and boundaries to validate. It is not a curriculum, pedagogy, assessment standard, schema, or implementation specification.

## Included capability themes to validate

### Learner models

- Provide reusable concepts for representing learner progress and relevant learning context.
- Preserve the consumer's definitions of skills, assessments, and learning objectives.
- Distinguish observed activity from inferred progress or mastery.
- Make missing, stale, or incomplete learner information visible.
- Keep learner interpretation and policy with the consuming product.

### Skill graphs

- Represent relationships among skills and learning objectives where defined by a consumer.
- Support consumer-specific relationships and prerequisites.
- Preserve the context and version of the relevant skill definitions.
- Avoid imposing one universal skill taxonomy across unrelated curricula.

### Rubrics and assessment

- Provide reusable concepts for assessment criteria and rubrics.
- Preserve the consumer's rubric definitions, scoring policy, and assessment context.
- Make criteria and evaluation context traceable.
- Explore assessment interoperability standards where confirmed consumers require them.
- Avoid presenting a rubric or score as universally valid across educational contexts.

### Mastery tracking

- Track learner progress against consumer-defined mastery criteria.
- Preserve the relevant skill, assessment, and time context.
- Distinguish practice activity, assessment evidence, and a consumer's mastery determination.
- Avoid implying a universal mastery threshold or guaranteed learning outcome.

### Adaptive review

- Explore review priorities informed by learner progress.
- Keep pedagogical policy and review decisions consumer-owned.
- Make the basis for a review priority understandable.
- Avoid selecting a universal review algorithm or schedule in this document.

### Content links

- Relate learning content to skills, objectives, rubrics, and assessment context.
- Preserve content identity and relevant version context.
- Make missing or outdated content links visible.
- Avoid becoming a content marketplace or curriculum publisher.

## Explicit exclusions and unresolved boundaries

- **Full LMS:** the concept is not a learning-management system.
- **Course platform:** it does not manage complete courses, classes, enrollment, or school administration.
- **Content marketplace:** it does not provide a general content catalog or marketplace.
- **Curriculum ownership:** curriculum and learning objectives remain consumer-owned.
- **Pedagogical policy:** pedagogy, review policy, and learner policy remain consumer-owned.
- **Universal mastery:** no universal mastery definition or threshold is imposed.
- **Learning efficacy claims:** no learning gain, mastery validity, or educational outcome is guaranteed.
- **Distribution commitment:** package ownership, supported runtimes, compatibility, and distribution details remain unresolved.
- **Architecture commitment:** no schema/API, storage, provider, runtime, or deployment choice is selected.

## Student privacy, data rights, and security requirements to validate

- Confirm lawful purpose and authorization for learner and assessment data.
- Minimize collection of personal information and learner-performance data.
- Define learner, parent/guardian, educator, institution, customer, and tenant boundaries.
- Validate access, retention, deletion, correction, export, and audit requirements.
- Protect assessment responses, rubrics, learner progress, and educational records.
- Preserve traceability for changes to learner context and assessment criteria.
- Handle missing, malformed, unauthorized, stale, or conflicting inputs explicitly.

These are requirements to investigate, not claims that a particular compliance posture or control has been implemented.

## Contracts, compatibility, and conformance questions

- Canonical maintainer and concrete consumers.
- Stable versioned learner and assessment contracts.
- Supported runtimes and dependency policy.
- Compatibility and deprecation expectations.
- Consumer-facing acceptance tests and conformance fixtures.
- Assessment/content interoperability needs and applicable standards.

## Open ownership and distribution questions

The canonical owner, actual consumers, stable contract, supported runtimes, compatibility policy, conformance fixtures, and smallest suitable distribution form remain unresolved. Validate these with consumer maintainers before recording decisions.
