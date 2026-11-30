---
title: "YANG deVELopment PrOCEss and maintenance (VELOCE)"
abbrev: "VELOCE"
category: exp

docname: draft-ietf-opsawg-veloce-yang-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
area: "Operations and Management"
workgroup: "Operations and Management Area Working Group"
keyword:
 - yang
 - development process
 - maintenance
venue:
  group: "Operations and Management Area Working Group"
  type: "Working Group"
  mail: "opsawg@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/opsawg/"
  github: "ietf-opsawg-wg/veloce"
  latest: "https://ietf-opsawg-wg.github.io/veloce/draft-ietf-opsawg-veloce-yang.html"

author:

 -
   fullname: "Qin Wu"
   organization: Huawei
   email: "bill.wu@huawei.com"

 -
  fullname: "Michael Richardson"
  organization: Sandelman Software Works
  email: "mcr+ietf@sandelman.ca"

 -
  fullname: "Dhruv Dhody"
  organization: Huawei
  email: "dd@dhruvdhody.com"

contributor:

 -
   fullname: "Mahesh Jethanandani"
   organization: Arrcus
   email: "mjethanandani@gmail.com"

 -
  fullname: Italo Busi
  organization: Huawei
  email: Italo.Busi@huawei.com

 -
   fullname: "Reshad Rahman"
   organization: Equinix
   email: "reshad@yahoo.com"

normative:

informative:
  FundamentalTheoremOfComputerScience:
    title: "Fundamental theorem of software engineering"
    target: "https://en.wikipedia.org/wiki/Fundamental_theorem_of_software_engineering"
    author:
      org: "Wikpedia"
    date: 2026-11-28

--- abstract

This document describes a YANG deVELopment PrOCEss and
maintenance (VELOCE) that is more suitable for the development
of YANG modules or YANG modules update within the IETF.

Discussion Venues

   This note is to be removed before publishing as an RFC.

   Source for this draft and an issue tracker can be found at
   https://github.com/ietf-opsawg-wg/veloce/tree/main.

--- middle

# Introduction

IETF has used RFCs to publish its documents. However, RFCs,
which are text documents, are not well-suited for iterative
development of YANG modules that come in the form of source
code.

This document proposes a new approach for documenting and
publishing IETF YANG modules.  While this document mainly
focuses on the IETF modules, IANA modules that are included in
drafts, and removed ultimately on publication, can follow a
similar process during the development of the IANA module.

This document proposes that the publishing of a YANG module
should be split into two parts: the text portion, hereby
referred to as the prose, and the YANG module. The prose
SHOULD continue to be used for describing the model, defining
IANA Considerations, defining the Security Considerations,
describing any Operational Considerations, capturing the
Normative and the Informative References, etc. The YANG module,
along with any related files such as YANG SID files,
should be developed and maintained in a separate Source Code
Mechanism (SCM) repository such as GitHub. The SCM SHOULD
provide a stable link to the YANG module, which should then be
included as a reference in the document.

There are several reasons to develop the YANG module in an
SCM. SCM provides version control and improves traceability of
changes. Modern SCM provides the ability for Continuous
Integration/Continuous Development (CI/CD). YANG modules can
be fully validated before they are published. Changes to the
module can be submitted by providing changes to the affected
portions of the source code instead of the entire
module. Reviews and comments can be gathered on the changes
being proposed. This iterative approach lends itself to faster
development and fixing of issues in YANG modules.

Guidance for writing YANG modules is discussed in {{!RFC9907}}.
Guidelines related to code components (Section3.2 of {{!RFC9907}})
or citations to references listed in the YANG module do not apply to VELOCE.

## Conventions and Definitions

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and
"OPTIONAL" in this document are to be interpreted as described in
BCP 14 {{!RFC2119}} {{!RFC8174}} when, and only when, they appear in all
capitals, as shown here.

# VELOCE Procedure {#sec-procedure}

The following practices should provide the necessary guidance
on how a WG develops a new YANG module or updates an existing
YANG module:

## New YANG Module Draft Development

It is RECOMMENDED that IETF-controlled repositories
be used. See Section 1.3 of Working Group GitHub Usage
Guidance {{!RFC8874}}. Integration using third-party hosted
repositories MAY be used for experimentation purposes.

An IETF-controlled repository MUST be created by the WG Chairs following
the procedure in Section 3.2 of Working Group GitHub Usage Guidance {{!RFC8874}} to develop or
maintain a YANG Module. For a new module, this SHOULD happen when
the module is adopted as a WG item. It MAY happen for
individual drafts, and that is left to the discretion of the
chairs. However, once the document is adopted as a WG item,
the repository SHOULD reside under the auspecies
of IETF-controlled repository and managed by the WG. The
name of the repository SHOULD reflect the name
of the draft.

In addition, the chairs MAY make sure that an appropriate CI/CD YANG validation is
in place.  It is RECOMMENDED that a real time collaborative working environment
be provided in the repository to enable online validation of YANG
modules (e.g., via yanglint) using the YANG template with the CI/CD
pipeline (e.g., https://github.com/IETF-OPS-AD/I-D-with-yang-template),
and to ensure a consistent development environment across all
contributors. In addition, a containerized build environment for local
validation of YANG modules MAY also be provided in the repository as
a backup.

The procedure for managing WG documents (e.g., assign editors)
applies for managing YANG modules (Section 6.1 of IETF Working
Group Guidelines and Procedures {{!RFC2418}}). For considerations
related to granting editors write and administrators' right refer to
Section 3.3 of Working Group GitHub Usage Guidance {{!RFC8874}}.

Other administrative policies such as ones relate to migration,
personnel changes or the WG closing are defined in the Working
Group GitHub Administration {{!RFC8875}}.

A release tagging mechanism should be defined to track the
intermediate versions referenced by WG I-Ds and by the RFC,
once published. This can come in the form of a 'git tag' or by
having a branch that corresponds to the version of the draft.

Contribution methods for the YANG module are similar to those
defined in Section 4 of Working Group GitHub Usage
Guidance {{!RFC8874}}. This includes the use of Issues to track open
issues regarding the module, email notifications of activity on working group repositories,
 Editor's reporting or change log about the changes to the document (refer to
to Section 4.3 of {{!RFC8874}} for monitoring activity). They, along with corresponding
links to the Pull Request (PR), are a useful way to record decisions made by the WG.

PRs allow for a user to request a change to the repository. A
user does not need to have write access to the repository. A
fork of the repository allows the user to make changes,
validate them, and post the changes as a PR against the WG
repository. The editor team for regular contributors can be
set up by the working group. Editors or editor team of the YANG module are encouraged not to
accept changes into the "main" branch of the
repository. Instead, they should be directed to a branch
that is used for development. This allows the editors or editor team to review
the changes and make sure that they are in line with the WG
consensus before they are merged into the main branch.
This also allows the editors to make sure that the changes are properly
validated before they are merged into the main branch,e.g., one editor
creates a pull request and another editor merges it (refer to Section 4.2 of {{!RFC8874}}.

A procedure for assessing consensus is discussed in Section 7 of Working
Group GitHub Usage Guidance {{!RFC8874}} and SHOULD be
followed when accepting changes to the module in the ongoing
working group document. This include approving and merging
changes by document editors appointed by the Working group
at the discretion of the editor team, making decision on
consensus regarding changes to document, recording details of
decisions in issue comments, closing issues by document editor
or user that open those issues. Working group chairs should be involved to
make sure the consensus has been reached when Editors summarize the issues
to the WG to prepare for a new release.

The YANG module MUST NOT be inserted in the
document; instead, a link to the above repository
MUST be included in the document.  The link
MUST point to a specific tagged version of the
YANG module (e.g., a git tag or commit hash), not to the HEAD of
a branch, so that the module's contents at RFC publication time
are permanently retrievable and verifiable.

VELOCE does not mandate which version of a YANG module
implementations must support. The link in the published RFC
identifies the module version current at the time of
publication in the IANA section, but implementations MAY track a
later version at their discretion.
Conformance to the module SHOULD be indicated by
citing the specific module version (e.g., its revision-date or
YANG Semver {{?I-D.ietf-netmod-yang-semver}}) rather than the RFC
number alone, since the module may evolve independently of the RFC text.

YANG SID files {{!RFC9595}}, when applicable (e.g.,
for YANG/CBOR encoding), SHOULD reside in the
SCM repository rather than in the document.  The use of RFC 8792
folding for SID files in Internet-Drafts is discouraged, as it
is not compatible with current YANG Doctor tooling.

A release tagging mechanism should be defined to track the intermediate
versions referenced by WG I-Ds and by the RFC, once published. This can
come in the form of a 'git tag' or by having a branch that corresponds
to the version of the draft.

## The Existing YANG Module Update/Maintenance

When updating an existing module, it is RECOMMENDED to use the
same WG repository of the initial version of YANG module for the
updated module maintenance, so previous history is preserved as much as possible.
If no existing repository exists, then a new one MUST
be created, initialized with the last published YANG module.
If there is an existing repository but the responsible WG was concluded,
then such repository MUST be moved to the new responsible working group's GitHub,
initialized with the last published YANG module and associated git history.
In the latter case, a new repository should be created under the new WG, a new remote
should be added to a checkout of the existing repository, and then pushed to the new
repository. Then, the existing/old repository should be archived with a message added
to the README pointing to the new repository.

When updating an existing, published module with bug fix changes, IETF
errata reports can be used to keep track of changes to the YANG module.
In the case the errata only pertains to the YANG module, once the Area Director (AD)
verifies the errata using the existing IETF process, a Pull Request
(PR) is opened to merge the changes into the WG repository. In the case
the errata only pertains to RFC text associated with YANG module,
when an RFC Errata is verified, the datatracker allow building a
version of the RFC with the applied errata, which is independent from
VELOCE process. In the case the errata pertains to both RFC text and
YANG module, when an RFC Errata is verified, the YANG module change needs
to be submitted as a PR and verified by the Area Director and incorporated
into WG repository while the RFC Narrative text also needs to be verified by
Area Director and building a version of the RFC with the applied errata.

A bis version of the initial RFC MAY be considered if a major change needs
to be added (e.g., add a new function ) in the document. Such a decision is
left to the WG.

In the case of narrative text update only, an updating RFC MUST be published
following normal Working Group Last Call (WG LC), IETF Last Call (IETF LC),
and IESG review. There is no change to this process under VELOCE.

In the case of YANG module update only,
the WG may decide to update a published YANG module in the IETF
WG repository and only update the IANA to change the reference to the YANG module
, i.e., the link MUST point to a specific tagged version of the YANG module.
In such case, YANG module update should be submited as a PR and incorporated into WG repository
with AD's approval. The IANA should be updated with corresponding version of the YANG module
without republishing a new RFC.

In the case of combined narrative and YANG module updates, YANG module needs to be updated
in the WG repository with a PR approved by AD and make sure the updating RFC references the updated YANG module.
an updating RFC MUST be published following normal Working Group Last Call (WG LC),
IETF Last Call (IETF LC), and IESG review.

# Experimental Plan {#sec-experiment}

Much like other experimental documents, this document tries to
answer the following four questions as they relate to
experimental documents.

At a high-level the plan is to include YANG module files (and related SID files) referenced externally rather than included in their entirety.
Following the {{FundamentalTheoremOfComputerScience}},  this problem can be solved by adding a layer of indirection.
To do this an IANA registry is created to maintain and control this indirection, as explained in {{filereferences}}.

## What is the goal {#sec-goal}

The goal of the experiment is to determine how YANG modules
can be developed outside of an RFC, while making sure that
all IETF processes are followed, including WG involvement in
the development of the module, and rough consensus of the WG
and the IETF as a whole, before it is "published".

A key objective is to balance speed, quality, and community
contribution.  The experiment should demonstrate a faster
path to delivering well-formed YANG modules, while not
sacrificing the quality and the community involvement that
the IETF process requires.  In particular, the experiment
aims to address the pain point of the -bis revision process,
where re-publishing a large document just to update a small
portion of the YANG module creates unnecessary delays due to
review comments on otherwise unchanged sections.

## How will the experiment be conducted {#sec-how}

YANG modules developed in the IETF fall broadly into two
categories. They can be new modules, or they can be a "bis"
version of the module. The experiment will consist of two or
more YANG module work, such that at least one of them is a new
YANG module, and the other is a "bis" version of the YANG
module work. This is being done to make sure that the experiment
covers all the IETF processes related to the development of
YANG modules.

Participants in the experiment are encouraged to document
their overall experience, including whether the SCM-based
approach genuinely improved participation and velocity, or
whether observed speed gains were attributable to other
factors such as low contention on a specific module.  This
qualitative feedback is as important to the experiment as
the publication outcome itself.

## How will success be determined {#sec-determine}

The primary "exit criteria" for the experiment will be
successful publication of the YANG modules identified as
part of the experiment, within the timelines defined in
{{sec-timeline}}.

For an updated module, if IETF YANG model can be updated using an
IETF WG consensus process (probably including an errata report) and
WG github without republishing as a new RFC, the experiment should
also be deemed as success.

Beyond publication, success will also be evaluated based on
whether the process improved community participation in YANG
module development, and whether participants found the SCM-
based workflow reduced friction compared to the traditional
RFC-embedded approach.  A report documenting the overall
experience and outcomes of the experiment SHOULD be produced
at the conclusion of the experiment.

## What is the anticipated timeline {#sec-timeline}

YANG modules have traditionally taken a long time to develop,
sometimes taking over four years. However, for the purpose
of this experiment, and since the idea is to demonstrate a
faster way for a new YANG module to be developed, the
timelines for the experiment are as follows:

- A new YANG module should be published within two years
of the start of the experiment.

- A "bis" version of an existing YANG module, where the
primary motivation is incremental updates rather than a
ground-up redesign, should be published within one year.

If the experiment takes longer than these timelines, the
experiment should be deemed to have failed.  At that time,
an analysis can be done as to why it failed and determine
if the experiment should be repeated.

If the experiment succeeds, then this document can be
classified as a BCP, and the process be followed for all
YANG modules developed in IETF.

# Operational Considerations {#sec-operational}

The separation of YANG modules from their companion documents has
implications for the YANG review process.  YANG Doctors
SHOULD review the YANG module at the specific
tagged version referenced by the document, using tooling that
can retrieve and validate modules directly from the SCM
repository.

Working Groups adopting VELOCE are encouraged to define
milestone-based development targets for YANG modules.  A phased
approach, where an initial version covering core functionality is
published within a defined timeframe, with subsequent updates
published as needed, is preferable to indefinitely delaying
publication while pursuing completeness.

## Operation and Use of the File Indirection Registry

In place of including a YANG module or SID file into an Internet-Draft or RFC entirely
(via CDATA INSERT_TEXT_FROM_FILE in the XML or Include-fold in the Markdown, for instance),
an indirection is added that indirects through the IANA maintained table {{refer-reg}}.

YANG Tree diagrams are not managed through this indirection. They remain
included in their entirety directly in the document, marked non-normative, since
they are quite instructive and give a compact, useful overview of the
structure of a module at the time the RFC was published. They are expected to be have
been generated to match whichever module revision the document currently describes.

The Lifecycle of the references is detailed below.
In order to provide the best introduction to the life cycle, the process will be started from the
state of a published RFC with a published module, and then follow the update process through a life
cycle of updates. Following that, the process for a new module is explained.

### Revision of a Module

An individual (or an individual given an action by a WG) goes to the repository given by the "latest" entry for the module revision.
A new branch created for the revisions.  (This may be in a new related repository, forked, depending upon permissions)
The files are edited as desired and then an annotated (possibly signed) git tag is created, creating a new stable reference.

### Registration the new proposed module

IANA will be contacted, and the following template is filled out by the proposer to add a new entry:

~~~
   entrytype:             PROPOSED
   File Tag:              <same filetag as the entry being updated,
                            or a new tag for a net-new module>
   File Type:             <YANG | SID >
   Proposed File Version: <the new fileversion value being requested>
   Related Document:      <RFC number, or a revision-specific URL
                            for a non-RFC document>
   URL:                   <stable reference to the tagged file,
                            from the revision step above>
   SHA-256 Hash:          <OPTIONAL -- IANA will retrieve the file
                            and calculate this if omitted>
   Requester:             <name and contact of the individual or
                            WG making this request>
~~~

The filetag and filetype will be the same as in the module that is being updated.

The entrytype is set to PROPOSED.
The URL is the new stable reference from above.
The controllingcontact is set by IANA to the proposer.
The sha256hash SHOULD be included by the proposer, but IANA is expected to retrieve the document and recalculate the hash.

### Official Revision of the module

When a YANG module is related to an RFC, then updates to it are controlled by a WG Consensus Call.
The rationale for the changes to the YANG module are to be described in a regular internet-draft
(e.g., RFCbis or RFC update), and the WG SHOULD adopt that internet-draft like any other I-D.

The I-D SHOULD reference the YANG module and SID file using the proposed syntax below, as a
normative reference. The tree diagram continues to be included in their entirety, as described above,
and is not referenced through this syntax.

The WG process continues as for any I-D: reviews, WGLC, AD evaluation.
Reviewers need to understand that they are reviewing the YANG modules (and SID files),
not the contents of the I-D itself.

When it reaches the IESG, the I-D serves as the request to update the module entry,
in the same way that a Proposed Standard may be advanced to Internet Standard without
publishing a new RFC.  (See, for example: {{?I-D.palet-v6ops-nat64-std}} )


## Referencing Files

Files should be referenced in a document via the syntax:

    yangfile/_filetag_/_filetype_/_fileversion_

for instance,

    yangfile/ietf-voucher/module/latest
    yangfile/ietf-voucher/sid/1.2.0

or for a work-in-progress:

    yangfile/I-D.anima-voucher/sid/1.2.1

Informative references to this document and to the IANA Registry SHOULD be included for readers new to this process.


# Security Considerations

The security considerations discussed in Section 10 of
{{!RFC8874}} apply here.


# IANA Considerations

## File Indirection Registry {#filereferences}

IANA is asked to create a new, standalone registry rather than extending the
existing YANG Parameters registry
(https://www.iana.org/assignments/yang-parameters), for two reasons. First,
that registry's "YANG Module Names" table operates under an RFC-Required
registration policy ({{!RFC6020}}, {{!RFC9907}}, {{!RFC9890}}); reusing it
would mean every module revision under this experiment still needs a
published RFC to register, which reimposes the exact overhead this
experiment exists to remove. Second, that table's "Maintained by IANA?"
flag specifically denotes modules IANA staff themselves author and publish
(e.g. ietf-if-type); under this proposal the controlling party is always
the WG or document authors, never IANA, and marking entries that way would
misrepresent who actually maintains them.

This new Registry is to updated according to details of each entry, explained below.

This new registry is to be called the _YANG File/Module References_ registry.
The primary key for this registry is the composite key (filetag,fileversion,filetype).
(Should a composite key be a problem for IANA, then a new, arbitrary index for each line would need to be added, maintained by IANA)

The field is named fileversion rather than filerevision, matching the
YANG Semantic Versioning terminology established by
{{?I-D.ietf-netmod-yang-semver}}, which this registry uses exclusively
for the fileversion field rather than YANG's YYYY-MM-DD revision-date
format.

It shall include the following columns:

| Field | Purpose |
|---|---|
| filetag | Unique slug allocated per YANG module file. Usually related to the YANG module name, but not exclusively -- the use of an Internet-Draft file name is also appropriate. |
| fileversion | A Semantic Version string X.Y.Z (e.g. "1.4.2"). |
| filetype | One of "YANG" or "SID". |
| url | An HTTP, HTTPS, or git URL that uniquely identifies the file. MUST return the raw file, with no HTML or other markup around it. |
| sha256hash | A SHA2-256 hash of the file's contents. |
| entrytype | `PERMANENT` once approved by the appropriate change controller; `PROPOSED` otherwise. The date an entry became `PROPOSED` is retained, to determine when it should be sunset. |
| relateddocument | The document this module is attached to. RFCs list just the RFC number; all other documents specify a full, revision-specific URL, whose page should indicate document status and currency. |
| controllingcontact | The entity with the right to update the entry: the IESG (standards-track, BCP, or Informational RFC); WG chairs (Internet-Draft being processed by a WG); the original submitters, with the ISE also able to update (Independent Stream RFC); or the original requester (individual I-D submission or vendor-proprietary module). |
{: #refer-reg title="YANG File/Module References Registry Fields"}

### File Indirection Registry Update Policy

Entries with entrytype PERMANENT may be made only by IESG Approval {{?RFC8126, Section 4.10}} when the relateddocument is an IETF Stream document.  For ISE stream documents, then it is the ISE editor.
For all other PERMANENT submissions it would be up to the controllingcontact,
in consultation with Designated Experts.

For new modules processed as part an IETF Stream RFC, then there is already an RFC associated with this process.
As the point of the VELOCE experiment is to free YANG module update from having to have a new RFC, it will most often be motivated by a WG Consensus document.

Entries with entrytype PROPOSED are made according to the {{?BCP100}} an Early Allocation-like process.
They are to be performed according to the Expert Review policy, with the
WG chairs involved in that review when appropriate. This is an
explicit, structured process; it is deliberately not a first-come,
first-served allocation.
As such, these are not really Early Allocations.
Like Early Allocations, they come with a limited time, in this case 3 years.
Unlike actual Early Allocations, they do not require AD approval.

Once made, PROPOSED entries may update the URL (and sha256hash) of the entries without further approval.   Each such update resets the 3yr timer.
Once a PROPOSED entry of one filetype has been approved, entries with additional filetypes are also implicitly approved.
When a WG adopts a proposed entry, then the file name of the internet-draft will change, and it is appropriate to update the entry's filetag: no history is needed in this case, as these are works-in-progress.


--- back

# Acknowledgments
{:numbered="false"}

This draft is triggered by the discussion in NEMOPS IAB workshop.

Thanks to the participants of OPSAWG for their comments that
have helped shape this draft.  In particular, thanks to
Jeffrey Haas, Joe Clarke, Per Andersson, Italo Busi, and
Mohamed Boucadair for their feedback during IETF 125.
