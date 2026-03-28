# Operational Semantics

VibeAround is built around long-lived sessions and multiple entry points.

In practice, that means:

- sessions can outlive a single UI view
- web, desktop, and channel surfaces can reach the same underlying runtime
- onboarding and configuration decide which agents and channels are active
- channel behavior depends on the capabilities declared by each plugin
