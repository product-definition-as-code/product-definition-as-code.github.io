---
title: PDaC with proof-driven development
description: A non-normative integration guide and executable reference connecting product intent, formal contracts, checked code and Product Changes.
---

A valid proof can establish the wrong contract, or a contract that no longer matches the product. Product Definition as Code (PDaC) can supply reviewed product context; an established verifier checks the selected formal properties. The interpretation between them still needs human review.

## Accepted findings

The owner [accepted the final research recommendation](https://github.com/product-definition-as-code/spec/issues/140#issuecomment-7252131862) and concluded the initiative. **PDaC v0.3.0, serialization v1alpha2, remains unchanged.** Current evidence justifies no normative extension, formal profile or v0.4.0 release. It does not rule out future value.

The [independent synthesis](https://github.com/product-definition-as-code/spec/blob/main/docs/research/v0.4.0/reports/16-final-synthesis.md) preserves the failed comparative benefit threshold, governance friction, negative and inconclusive results. Scale and further incremental-verification research were deferred; the larger benchmark/adopter study was omitted. Neither is a successful experiment. Comparative superiority, complete intent fidelity, net governance savings and production readiness were not established. Fresh agent review is not independent human expert validation.

## Follow the booking example

The [executable reference](https://github.com/product-definition-as-code/spec/blob/049df50ecd35052e9e4027a8ebd291ece3fe8b05/docs/research/v0.4.0/experiments/13-implementation-bridge/README.md) connects a capacity/lead-time rule and lifecycle to Dafny contracts, verified code, compiled Python execution and traceable evidence. ProductShape applies subsequent lead-time and footprint changes. Old verified wrappers remain archived and fail checks against the new intent; a weakened owner contract verifies but allows an unwanted change.

This is a selected atomic booking component under supplied assumptions. It does not verify identity services, concurrency, storage or deployment, and is not a replication of PDD Kit. Equivalent conventional formal tooling supplies the demonstrated proof power.

## Use the pattern

1. Select a small property and review its source-to-formula mapping, assumptions, units and preconditions. Keep unformalised intent visible. AI may propose an interpretation; a person approves product decisions.
2. Express contracts in an established language. Add nonempty witnesses and adversarial checks for missing guards, weak postconditions and vacuity. A proof cannot establish that every intended obligation was specified.
3. Verify and compile the actual path, then confirm the application calls it. Enforce the caller's input/precondition boundary and record compiler/runtime trust.
4. Retain source, contract, generated-code and tool pins, raw results and counterexamples. Use the existing closed Verification Evidence envelope; keep proof scope and semantic dependencies in an external manifest.
5. After a Product Change, review affected interpretations and assumptions, re-verify and emit new evidence. Keep the old result. Direct citation freshness, mathematical validity and applicability to current intent are separate observations.

The [practical engineering guide](https://github.com/product-definition-as-code/spec/blob/main/docs/guides/formal-verification.md) supplies copyable commands with an immutable source revision, pinned tools, resource limits and offline auditing. Once the interpretation has been supplied, the executable workflow needs no LLM. Research fixture approvals are synthetic test inputs; real adoption requires the product's human approval and review process. This guidance adds no mandatory acceptance or delivery gate.

Start with the [guide](https://github.com/product-definition-as-code/spec/blob/main/docs/guides/formal-verification.md), inspect the [raw evidence](https://github.com/product-definition-as-code/spec/tree/049df50ecd35052e9e4027a8ebd291ece3fe8b05/docs/research/v0.4.0/experiments/13-implementation-bridge/results), and keep the [known limits](/known-limits/) attached to any claim.
