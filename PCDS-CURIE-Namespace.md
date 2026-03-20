**Author:** Rhiannon Cameron [[0000-0002-9578-0788](http://orcid.org/0000-0002-9578-0788)]

---

# Overview

**The PCDS prefix represents the Pathogen Contextual Data Specifications (PCDS), a set of interoperable data specifications developed to support FAIR, machine‑readable pathogen and One Health omics data.** A Bioregistry application for the PCDS prefix is currently being prepared, and the namespace should be considered under active development.
PCDS is developed by the Ontology team at the Centre for Infectious Disease Genomics and One Health (CIDGOH) and integrates ontologies with LinkML schemas to enable consistent, harmonized data modeling across pathogen genomics specifications.

**Prefix:** PCDS

**Namespace authority:** Pathogen Contextual Data Specifications

**Homepage:** https://spec.cidgoh.ca/ _[under development]_

**Source repository:** https://github.com/cidgoh/pathogen-genomics-package

# Purpose of the PCDS Namespace

**PCDS identifiers complement, rather than replace, ontology terms by providing durable schema‑level identifiers for concepts and controlled slot names.** This separation allows schemas to be reviewed and aligned with the latest ontology versions during major releases, while avoiding frequent or premature ontology ID changes that could disrupt downstream users and production databases, which require adequate notice, coordination, and migration planning to ensure continuity and data integrity.

**The PCDS CURIE namespace exists to:**

* Provide a neutral, specification‑agnostic identifier space for contextual data elements used across PCDS schemas.
* Standardize values used in the [`Slot:name`](https://linkml.io/linkml-model/latest/docs/name/) across LinkML models, ensuring
  * predictable, machine‑actionable naming across schemas;
  * consistency across data packages and versions when underlying ontologies differ or evolve;
  * and improved interoperability in downstream tooling and validation.
* Serve as a stable fallback identifier when:
  * ontology terms diverge between specifications,
  * ontology CURIEs change over time,
  * or no suitable ontology term exists at the time of schema development.
* Enable cross‑specification reuse of data element identifiers without tightly coupling schemas to a single ontology release.

# Who Should Use PCDS?

**The PCDS namespace is intended for:**
* Pathogen genomics and One Health data modelers
* Ontology engineers and schema developers
* Data stewards working with LinkML‑based specifications
* Infrastructure developers building FAIR pathogen data pipelines

# Development Status

✅ **Active development**

📝 **Bioregistry application in preparation**

🔄 **Identifiers may evolve as schemas mature, though backward compatibility and stability are guiding principles.**

**Users should expect incremental refinement as:**

* specifications expand,
* ontologies are better aligned,
* and community feedback is incorporated.

# License

The associated repository content is distributed under a Creative Commons license (see: https://creativecommons.org/chooser/). Specific license identifiers will be finalized as part of the Bioregistry submission process.

# Identifier Structure

**PCDS CURIES consist of:**
* One or more **alphanumeric words or acronyms**.
* Separated by **single underscores**.
* Optionally ending with a **wildcard (*)** to represent identifier sets or patterns; the wildcard is replaced with a alphanumeric value when instantiated within a schema.

**Regex Pattern:**

The following is the regex pattern that follows the CURIE (e.g. `PCDS:<regex>`)
```
^[A-Za-z0-9]+(?:_[A-Za-z0-9]+)*\*?$
```

* `^[A-Za-z0-9]+` → starts with a word/acronym (letters or digits).
* `(?:_[A-Za-z0-9]+)*` → zero or more additional segments, each preceded by a single underscore.
* `\*?$` → optional trailing wildcard `*`; only at the end of the identifier (if present).
* Anchored with `^` and `$` so it matches only the identifier and not any other parts of the string.
* No leading/trailing underscore, no repeated underscores.

# Examples

**Fully Qualified CURIEs**
* `PCDS:diagnostic_measurement_value_*`
* `PCDS:data_steward_contact_name`
* `PCDS:attribute_package`

**Corresponding Local Identifiers**
* `diagnostic_measurement_value_1`
* `data_steward_contact_name`
* `attribute_package`