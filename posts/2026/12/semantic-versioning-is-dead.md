---
title: "Semantic Versioning is Dead"
short: |
  It's time for you to either invest in your upgrade capabilities or turn your apps off. If you can't upgrade dependencies quickly, you're going to be out of business quickly. It doesn't make sense to use a versioning scheme that enables slow updates.
date: 2026-12-18
---

# Semantic Versioning is Dead

2026-12-18
{: .text-sm .italic .opacity-75 }

[Semantic Versioning ("SemVer")](https://semver.org/) has been pretty good to us. As practiced over the past decade or so, SemVer is a set of practices to communicate to end users "what's in the box" and enable them to manage the dependency upgrade process. As a Maintainer, the judicious bucketing of changes into patch, minor, and major categories empowers an application owner to choose *when* to incur the pain associated with various rates of upgrade.

But in the age of AI, everyone should be upgrading all the time. What's the value of supporting multiple upgrade paths when everyone needs to update as soon as possible? And why do we value backwards compatibility so much? Maybe this should have been titled "Backwards Compatibility is Dead."

## The Simple Calculus

Semantic Versioning depends on a few assumptions about associated costs. My mental model is that SemVer has dominated because:

1. The cost to end users of deferring a dependency upgrade has always been low. "If I don't update Nokogiri immediately to get the latest libxml2 fixes, it's probably fine."
2. The opportunity cost to end users of updating a dependency and amending the application has always been medium-to-high. "We can't afford to slow down product development to tackle upgrades; it takes too long to determine what will break and to update and test the app code."
3. The cost to Maintainers of managing the inventory of changes has generally been low. Maintainers have been willing to bear the burden of deprecation cycles and scheduling breaking changes in order to accommodate their end users.

Items (1) and (2) above naturally lead to most applications falling behind on dependency upgrades, reinforcing the value proposition of (3) and further entrenching SemVer as the dominant practice.

However, in the Age of AI, all three of those associated costs have completely inverted:

1. With new zero-day security exploits being announced every day in our toolchains, it is suddenly an existential threat to delay upgrading.
2. Effective use of AI agents to manage dependency upgrades suddenly makes it incredibly cheap to upgrade everything.
3. For Maintainers, the sudden influx of bug fixes and security reports has exploded the complexity of release management and patch inventory.

## You Want a Specific Example?

Two years ago, I rewrote Nokogiri's CSS query parser to be spec-compliant, fast, and easy to maintain. It fixed more than a few bugs in CSS queries, but, unfortunately, due to the widespread usage of Nokogiri, I'm forced to categorize those bug fixes as "breaking changes." As a result, I've not yet shipped the new parser in a Nokogiri release.

Another example: libxml2 v2.15 contains A LOT of small security fixes. But Nokogiri v1.19 still ships with a version of libxml2 that's two minors out of date (v2.13) because v2.14 and v2.15 also introduced parser behavior changes that will break some HTML4 use cases.

Does it make sense to delay shipping a parser that improves performance and compliance because I haven't scheduled a major release yet? Does it make any sense to delay security updates because they're coupled with breaking changes?

I have reevaluated SemVer, and my answer is "No, that makes no goddamn sense anymore."

What if I just ... ship everything when it is ready, and explain in the changelog what an agent needs to know to update the application?

## Long Live "Monotonic Versioning"

The only conclusion I can draw from all of this is: Semantic Versioning of libraries is unsustainable. So I'm simply going to stop using it.

After the upcoming v1.19 security release, Nokogiri will use a monotonically increasing version number, probably just [DateVer](https://date-ver.com/), like `v2026.12.31`. I'm not going to backport fixes or maintain old branches. Features, bug fixes, dependency updates, and security patches are all going to get committed to `main` and released as they get merged. And I'm going to move towards this policy with the other libraries I help maintain like sqlite3, loofah, and mechanize.

I commit to shipping artifacts (release notes, changelog entries, per-commit explanations) to help users upgrade safely and confidently.[^agent-release-notes] But I'm no longer going to put in the effort to categorize changes, manage release branches, or delay shipping improvements simply because some folks can't be bothered to invest in their upgrade capabilities.

## Winter is Coming

**It's time for you to either invest in your upgrade capabilities or turn your apps off.**

If you can't upgrade dependencies quickly, you're going to be out of business quickly. It doesn't make sense to use a versioning scheme that enables slow updates.

As an industry, we must lower the cost of upgrades to survive. The era of end users externalizing upgrade costs to open source maintainers is over.[^mit-says]

Semantic Versioning is dead. Long live Monotonic Versioning.

[^agent-release-notes]: Putting agent-facing instructions into release notes is The Future™. When I fixed Rails [CVE-2026-66066](https://nvd.nist.gov/vuln/detail/cve-2026-66066), I made sure the Rails release came with a companion set of skills to help an agent go further than just the upgrade. [rails-forensics-CVE-2026-66066](https://github.com/rails/rails-forensics-CVE-2026-66066) helps an agent determine if the app was vulnerable, and helps discover forensic evidence about any active exploits. Feedback on this from AI-using Rails developers was uniformly (and extremely) positive.

[^mit-says]: The MIT license says my users signed up for "as is," without warranty of any kind. Before you complain about this change, please think about the nature of the value exchange in open source, and the nature of the threats being addressed in your dependency updates today.
