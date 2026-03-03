
# Android Legacy Java Stabilisation Demo

This repository demonstrates a pragmatic execution approach for working inside a mature Android Java codebase using:

- 100% Java (no Kotlin migration)
- Legacy MVC structure
- Imperative UI (Views + ViewBinding)
- Heavy Dagger 2 dependency injection
- Retrofit 2 + OkHttp 3
- Google Maps SDK integration

This is not a rewrite proposal.  
This is a controlled evolution and stabilisation approach.

---

## Purpose

Modernising legacy Android apps does not always mean rewriting them.

This project outlines how to:

- Safely trace and stabilise Dagger 2 dependency graphs
- Identify and prevent lifecycle leaks (especially MapView / GoogleMap)
- Reduce race conditions in deeply nested async callbacks
- Improve network cancellation and error handling
- Introduce observability without restructuring architecture

The goal is production stability and predictable behaviour under load.

---

## Architecture Focus Areas

### 1. Dependency Graph Mapping

- Component and subcomponent tracing
- Scope validation
- Singleton misuse detection
- Injection entry point auditing

This prevents hidden coupling and lifecycle memory leaks.

### 2. Async Flow Stabilisation

- Retrofit + OkHttp request lifecycle management
- Defensive cancellation handling
- Eliminating callback chains that outlive UI lifecycle
- Structured error propagation

### 3. Google Maps Lifecycle Safety

- Safe MapView binding
- Lifecycle-aware GoogleMap interaction
- Preventing memory leaks on configuration changes
- Controlled listener registration and cleanup

### 4. Observability Layer

- Deterministic logging around:
  - GPS streaming
  - Map state changes
  - Network state transitions
- Production debugging clarity

---

## Execution Model

Week 1  
Architecture tracing and risk mapping. Dependency graph visualisation and async audit.

Week 2–3  
Stabilisation of lifecycle, cancellation, and callback flow.

Ongoing  
Incremental improvements without rewrite. Feature-safe extensions.

---

## Engineering Principles

- No forced rewrites
- No premature migrations
- Stability before modernisation
- Improve without breaking velocity
- Make async predictable
- Keep dependency injection understandable

---

## Intended Audience

Teams maintaining legacy Android Java apps who need:

- Stability
- Safe feature extension
- Controlled technical improvement
- Senior-level risk awareness

---

## Notes

This repository demonstrates approach and architectural thinking.  
It is intentionally focused on stabilisation inside existing systems rather than greenfield development.

