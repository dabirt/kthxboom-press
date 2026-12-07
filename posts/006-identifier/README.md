# OmniFaces: The Identifier That Was Trusted

**KTHXBOOM! Press · Tales from the Trust Boundary · Issue #006**  
Research and editorial: [Dan Birtwhistle (@dabirt)](https://github.com/dabirt)

![Cover: OmniFaces: The Identifier That Was Trusted. A small ticket unfolds across the counter; distinct tickets fill permanent filing cabinets; the clerk hands out backstage plans.](cover-1200.png)

The ticket looked official. The printing press was right behind him.

## The illustrated story

**Data in this story:** OmniFaces combined-resource IDs / web assets

![Three-panel fictional comic. Panel 1: Recorded: 20,754 compressed bytes became 16 million characters, with about 49 MB additional heap use in that test. Memory pressure can disrupt service; no crash is claimed here. Panel 2: Recorded: 200 distinct forged IDs grew a static cache from 1 to 201 entries. Retained entries can accumulate after requests finish. Fix: stop request-driven cache insertion. Panel 3: Recorded: an excluded XHTML resource was returned. Template details could be exposed; arbitrary file access is not established. Fix: permit only eligible CSS and JavaScript resources.](comic-1200.webp)

### Panel 1: One ticket. The entire counter.

> It was pocket-sized when you handed it over.

Recorded: 20,754 compressed bytes became 16 million characters, with about 49 MB additional heap use in that test. Memory pressure can disrupt service; no crash is claimed here.

### Panel 2: A drawer for every counterfeit

> We kept a record. Of absolutely everything.

Recorded: 200 distinct forged IDs grew a static cache from 1 to 201 entries. Retained entries can accumulate after requests finish. Fix: stop request-driven cache insertion.

### Panel 3: That is the backstage plan

> Theater Programs only, sir. Anyway, here are the backstage plans.

Recorded: an excluded XHTML resource was returned. Template details could be exposed; arbitrary file access is not established. Fix: permit only eligible CSS and JavaScript resources.

*Original AI-generated artwork; dialogue and scenes are fictional metaphors, not discovery transcripts or exact technical reconstructions.*

## The research file

**Project:** OmniFaces  
**Identifiers:** CVE-2026-102695 · GHSA-fp43-vj7g-pg92  
**Severity, as sourced:** High (8.2) · CVSS 3.1 · OmniFaces project advisory  
**Remediation reference:** 1.14.3 / 2.7.33 / 3.14.23 / 4.7.12 / 5.4.2  
**Sources last reviewed:** 2026-11-30

**CVE-2026-102695 · High (8.2 on CVSS 3.1)** — [OmniFaces project advisory](https://github.com/omnifaces/omnifaces/security/advisories/GHSA-fp43-vj7g-pg92)

## What this software does

[OmniFaces](https://omnifaces.org/) is a utility library for JSF/Jakarta Faces web applications. It supplies helpers, converters, validators, and extensions for recurring server-side web-development tasks. This finding concerns its combined-resource handler, which works with browser-facing assets. It is a specialist dependency in the Faces ecosystem; the reviewed project material does not establish a reliable installed-base count. For exposure, whether the application uses the affected handler matters more than whether a visitor recognizes the library’s name.

## What can fail

An affected web application can spend excessive memory or processing on forged combined-resource IDs, retain unwanted cache entries, and expose certain resources resolved through the Faces pipeline. The overflowing ticket desk illustrates resource pressure; the resource-selection consequence has separate conditions. Arbitrary filesystem access and unrestricted server-side fetching are not established.

## The assumption

The doorman recognizes a rectangle with the right proportions. He does not ask who printed it. The visitor helpfully brought a printing press, but nobody put that on the checklist.

## What the public record establishes

OmniFaces’ advisory describes combined-resource IDs accepted because their encoded structure is valid, without distinguishing IDs issued by the server. The consequences include **decompression amplification, persistent cache growth, and disclosure of certain resources resolved by the Faces pipeline**. It credits **Dan Birtwhistle** as reporter.

The disclosure is **not arbitrary file read**. The described server-side-fetch behavior is blind and deployment-dependent; arbitrary-scheme or arbitrary-destination SSRF is not established.

The project lists fixes in **1.14.3, 2.7.33, 3.14.23, 4.7.12, and 5.4.2**. Its correction caps decoded output, restricts cache population, and allows only appropriate inner resource types. Separate output and push-channel advisories have their own conditions and fixes; this case does not collapse them into one claim.

## How a browser-resource URL becomes a server instruction

A combined-resource handler bundles assets such as CSS and JavaScript so a browser can retrieve them together. Here, the URL carries a deflated, base64-encoded list of resource identifiers. At request time, the server decodes the list and resolves the resources it names. Encoding makes the list transportable; it does not make the list trustworthy.

The vulnerable path treated a structurally valid reconstructed ID as an acceptable instruction. That exposed three different boundaries: how much decoding could allocate, what a request could leave in a long-lived cache, and which resources the response could contain. A forged ticket could ask the desk to do more than admit its holder.

## Outcome 1: The tiny ticket that occupied the whole counter

**Recorded observation:** a supplied research input expanded 20,754 compressed bytes into 16 million characters, with an approximately 49 MB heap delta in that test environment. The public advisory has its own smaller amplification example; these are separate measurements, not interchangeable benchmarks.

**What could happen in an application:** each decoding request can require much more memory than its compact input suggests. With sufficient request volume and reachable vulnerable handling, that pressure could slow a web application, trigger allocation failures, or interrupt service. The exact outcome depends on heap limits, concurrency, and surrounding controls. Our record supports amplification and measured memory use; it does not establish a production outage or a measured crash threshold.

**Comic:** one tiny folded ticket unfolds until it occupies the counter. The line is obstructed, without depicting a demonstrated process crash.

## Outcome 2: Every counterfeit ticket gets a permanent drawer

**Recorded observation:** 200 unique forged IDs grew a static cache from 1 to 201 entries in the supplied OmniFaces 5.4.1 / tested 5.x research record. Unlike temporary decoding work, these entries remained in the process-lifetime cache.

**What could happen in an application:** repeated distinct requests could leave retained metadata behind, gradually consuming memory even after each response finishes. Affected applications sharing that process could have less memory for legitimate work and, under sufficient pressure, lose availability. The measurement demonstrates retained entry growth; it is not a time-to-exhaustion estimate for every deployment.

**Comic:** the clerk faithfully files every distinct ticket until cabinets crowd the lobby. A limit on the size of one ticket does not bound the number of drawers.

## Outcome 3: A public ticket retrieves backstage paperwork

**Recorded observation:** the application returned a raw excluded XHTML resource. The handler resolved inner names through the Faces resource pipeline, without the normal resource-type restriction expected at that serving boundary.

**What could happen in an application:** if such a template contains internal layout, component references, or application details, returning its source could reveal information intended to remain server-side. The specific content available determines the confidentiality impact. The recorded result is an excluded XHTML response, not a demonstrated secret theft or access to arbitrary operating-system files.

**Comic:** the desk hands over backstage plans instead of a public program. Those plans represent a resource the handler should not have served; they do not stand for unrestricted access to the whole server. Blind, configuration-dependent fetch behavior remains a separate bounded concern, not a claim of general SSRF.

## Research notebook: One cap was not the whole repair

A local inflate cap blocked the amplification input without fully repairing forged-ID trust. A size limit can stop the oversized ticket while leaving the filing cabinet and resource-selection questions unanswered. A full final 5.4.2 replay is not recorded.

*Evidence: original research records supplied for editorial review. These observations have not been independently rerun for this publication. The downstream application scenarios above are conditional reasoning, not additional attacks performed. Public upstream fixes and tests are linked separately below.*

## The assumption that broke

**Editorial interpretation:** successful decoding establishes that an input has a shape the software understands. It does not establish that the software should honor the request represented by that shape.

Compression, encoding, and serialization can make a value look like an implementation detail. Once the value crosses into a request, it has crossed a trust boundary too. The server’s next action still needs a policy.

## A question to carry into your next review

Choose a URL token, composite resource identifier, or client-returned state value. Ask what an external party can select by changing its contents. Then separately inspect the size of the decoded result, the lifetime of any stored metadata, and the kinds of resources that can be reached.

Those are related questions with different enforcement points. A limit on one does not automatically answer the others.

## A good ending has several parts

The engineering lesson is broader than “sign every ticket.” The essential property is that client-controlled input cannot make the server perform an operation outside the intended policy. Authenticity, bounded processing, and explicit resource eligibility all deserve their own place in that explanation.

## Fixes, mitigations, and reproduction references

The [project advisory](https://github.com/omnifaces/omnifaces/security/advisories/GHSA-fp43-vj7g-pg92) lists the corrected branches: **1.14.3, 2.7.33, 3.14.23, 4.7.12, and 5.4.2**. It also gives a workaround: **disable `CombinedResourceHandler`**, accepting the loss of that handler’s functionality.

The advisory contains an example and reported results. They are public reference material, not a claim that this publication build ran a script or independently replayed every fixed release. A bounded original demonstration remains a separate editorial choice.

## What the public patch adds

The [public patch](https://github.com/omnifaces/omnifaces/commit/aa42da361821ddfbb85b126564e71587347d2786) acts at three boundaries: it limits inflated output, removes persistent-cache insertion from the serve path, and accepts reconstructed resource names only for CSS and JavaScript. It does not sign every resource ID. A [separate regression-test commit](https://github.com/omnifaces/omnifaces/commit/59d6c5188c39418546fe500d05036645987a77d1) is available for inspection. The original fixed versions address this advisory; they must not be treated as resolving every later resource-cache advisory.

## Primary sources and credit

- [OmniFaces project advisory](https://github.com/omnifaces/omnifaces/security/advisories/GHSA-fp43-vj7g-pg92) — advisory
- [OmniFaces 5.4.2 release](https://github.com/omnifaces/omnifaces/releases/tag/5.4.2) — release
- [OmniFaces project purpose and ecosystem](https://omnifaces.org/) — background
- [OmniFaces combined-resource hardening patch](https://github.com/omnifaces/omnifaces/commit/aa42da361821ddfbb85b126564e71587347d2786) — patch
- [OmniFaces regression tests](https://github.com/omnifaces/omnifaces/commit/59d6c5188c39418546fe500d05036645987a77d1) — patch

Maintainers own the remediation work. See the evidence above for finder, reporter, and co-discovery distinctions. No vendor endorsement implied.

## Read and share

[Illustrated PDF](issue.pdf) · [Comic 1](social-comic-1.png) · [Comic 2](social-comic-2.png) · [Comic 3](social-comic-3.png)
