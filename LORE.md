# Cloudbreak Pipeline — a CTF series

A standalone fictional universe, unrelated to The Halcyon Protocol, Domain
Zero Directory, or The Forgotten Administrator / Synnefo Academy. Eight
independent boxes, each its own public repo, unified only by shared lore.
Playing them in order tells one story; playing any one alone still works as
a self-contained box.

## Premise

**Nimbus Freight** is a fictional logistics startup that scaled its
cloud-native platform faster than it scaled anyone whose job was securing it.
Every box here is a real piece of that platform, the same way a fast-moving
startup's infrastructure actually tends to accumulate: a storage bucket
nobody locked down before the next sprint, a `.git` directory nobody scrubbed
before the migration, a fetch proxy nobody audited before it shipped.

There's no single investigator this time — no one internal auditor filed a
report the way Meridian's did. Nimbus never had the headcount for that kind
of review in the first place, which is exactly the point: **players are the
first real security assessment this platform has ever had**, working through
its stack bottom-up, from the storage layer a new hire could stumble into on
day one, up through the orchestration layer running everything else. No box
requires having played another; each stands alone.

## Case files (tier → box)

1. **Noob — "Bucket"**: object-storage enumeration turns up a second,
   unlisted-but-still-public bucket, and a leaked storage credential nobody
   rotated.
2. **Beginner — "Gitleak"**: a real exposed `.git` directory on a live
   deploy — a genuine `git clone` against it recovers a secret removed from
   HEAD but still sitting in history.
3. **Intermediate — "Metadata"**: a vendor-invoice preview feature's SSRF
   reaches the platform's own fake cloud instance metadata service, stealing
   a role's temporary credentials.
4. **Veteran — "Layers"**: not a live system — a CI build-artifact tarball,
   and the real Docker/OCI layer-diff archaeology needed to recover a secret
   a later build step only *thought* it deleted.
5. **Master — "Front Door"**: a real HTTP request-smuggling desync against
   the platform's own front proxy reaches an internal admin API the proxy
   was supposed to wall off.
6. **Expert — "K8s Edge"**: a real Java deserialization bug in the
   platform's own application code, not a library gadget chain, escalating
   into a narrowly-scoped but real Kubernetes RBAC read.
7. **Legendary — "Fullstack"**: a decommissioned legacy site's own exposed
   `.git` directory leaks a key that unlocks an internal vault — this game's
   own earlier mechanics, synthesized into one chain.
8. **God — "Clusterbreak"**: the hardest, most novel finale in either new
   game — a real YAML deserialization RCE into a genuine Kubernetes RBAC
   self-escalation all the way to cluster-admin.

## Tone and constraints

- Entirely fictional: no real company, person, or product is depicted.
- No box depicts real-world violence; stakes stay corporate/economic
  (data exposure, operational disruption of fictional systems).
- Every technical flaw in every box is deliberately placed for teaching —
  nothing is there "for realism" alone, and nothing is weakened past the
  point of being a faithful example of its real bug class.
- Honeypots are narrative dead ends (an empty bucket, a dead-end commit) —
  never a flag-shaped string, so a player is never tricked into submitting a
  wrong answer, only into spending time.

## House style carried into every box's README

> "Nobody here numbered anything before you showed up. We're numbering the
> flags in the order a real assessment would actually find them — recon
> first, the thing recon points at second. Nimbus never had anyone whose job
> was to do this sooner."
