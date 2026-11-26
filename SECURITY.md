# Security policy — polymorph

## Reporting

E-mail **renato@gamatrade.ba** with the subject `[polymorph-security]`. Please include the
version or commit, a minimal reproduction, and what an attacker gains. Do not open a
public issue for something exploitable before it is fixed.

There is no bug bounty and no guaranteed response time. Expect an acknowledgement if the
report is actionable.

## Scope

The lease is the security boundary: a plan must not gain scope by changing shape. A
semantic-preserving rewrite that widens the capability envelope, a `safe_exec` that
follows a symlink, or a bundle that replays is a security report.

## What this project does and does not promise

It is open-source software provided as-is. There is no warranty, no service-level
agreement and no claim that it is free of defects. Reports are read on a best-effort
basis; a fix is not guaranteed.
