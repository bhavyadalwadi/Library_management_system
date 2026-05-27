# Graph Report - Library_management_system  (2026-05-26)

## Corpus Check
- 34 files · ~23,867 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 124 nodes · 90 edges · 34 communities (25 shown, 9 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `23dfa045`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- [[_COMMUNITY_Community 0|Community 0]]
- [[_COMMUNITY_Community 17|Community 17]]
- [[_COMMUNITY_Community 18|Community 18]]
- [[_COMMUNITY_Community 19|Community 19]]
- [[_COMMUNITY_Community 20|Community 20]]
- [[_COMMUNITY_Community 21|Community 21]]
- [[_COMMUNITY_Community 22|Community 22]]
- [[_COMMUNITY_Community 23|Community 23]]
- [[_COMMUNITY_Community 24|Community 24]]
- [[_COMMUNITY_Community 25|Community 25]]
- [[_COMMUNITY_Community 26|Community 26]]
- [[_COMMUNITY_Community 27|Community 27]]
- [[_COMMUNITY_Community 28|Community 28]]
- [[_COMMUNITY_Community 29|Community 29]]
- [[_COMMUNITY_Community 30|Community 30]]
- [[_COMMUNITY_Community 31|Community 31]]
- [[_COMMUNITY_Community 32|Community 32]]
- [[_COMMUNITY_Community 33|Community 33]]

## God Nodes (most connected - your core abstractions)
1. `Library_management_system Project Context` - 16 edges
2. `Primary App` - 15 edges
3. `Library_management_system Architecture` - 14 edges
4. `Library_management_system Workflows` - 10 edges
5. `Library_management_system Coding Rules` - 9 edges
6. `Library_management_system Onboarding` - 6 edges
7. `Library_management_system` - 5 edges
8. `Library_management_system Decision Log` - 3 edges
9. `What this repo does` - 1 edges
10. `Main files` - 1 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities (34 total, 9 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.33
Nodes (5): Library_management_system, Main files, Start here, Status, What this repo does

### Community 17 - "Community 17"
Cohesion: 0.12
Nodes (16): Business Purpose, Critical Dependencies, Current Architecture Themes, Deployment Model, Environments, Important APIs, Important Databases, Important Queues / Events (+8 more)

### Community 18 - "Community 18"
Cohesion: 0.12
Nodes (15): Critical Workflows, Dangerous Code Paths, Databases Used, Dependencies, Failure Modes, Important Source Files, Inbound APIs, Known Technical Debt (+7 more)

### Community 19 - "Community 19"
Cohesion: 0.13
Nodes (14): Auth Flow, Caching Layers, Deployment Topology, End-to-End Request Flows, Event-Driven Architecture, Failover Behavior, Frontend / Backend Interaction, Library_management_system Architecture (+6 more)

### Community 20 - "Community 20"
Cohesion: 0.18
Nodes (10): Debugging, Deployment, Feature Rollout, Incident Response, Library_management_system Workflows, Local Development, Migrations, Observability Investigation (+2 more)

### Community 21 - "Community 21"
Cohesion: 0.2
Nodes (9): API Conventions, Architecture Patterns, Database / Migration Patterns, Error Handling / Logging, Library_management_system Coding Rules, Naming / Structure, State Management, Testing Conventions (+1 more)

### Community 22 - "Community 22"
Cohesion: 0.29
Nodes (6): Critical Entrypoints, First Read, How To Start Reasoning, Library_management_system Onboarding, Local Run Baseline, Module Map

### Community 23 - "Community 23"
Cohesion: 0.5
Nodes (3): Graphify-first repo discovery, Library_management_system Decision Log, Preserve repo separation

### Community 24 - "Community 24"
Cohesion: 0.5
Nodes (3): Critical Entrypoints, Read First, Top-Level Modules

## Knowledge Gaps
- **82 isolated node(s):** `What this repo does`, `Main files`, `Status`, `Start here`, `Business Purpose` (+77 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **9 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **What connects `What this repo does`, `Main files`, `Status` to the rest of the system?**
  _82 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Community 17` be split into smaller, more focused modules?**
  _Cohesion score 0.12 - nodes in this community are weakly interconnected._
- **Should `Community 18` be split into smaller, more focused modules?**
  _Cohesion score 0.12 - nodes in this community are weakly interconnected._
- **Should `Community 19` be split into smaller, more focused modules?**
  _Cohesion score 0.13 - nodes in this community are weakly interconnected._