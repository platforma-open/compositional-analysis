---
"@platforma-open/milaboratories.compositional-analysis": patch
"@platforma-open/milaboratories.compositional-analysis.workflow": patch
"@platforma-open/milaboratories.compositional-analysis.model": patch
"@platforma-open/milaboratories.compositional-analysis.ui": patch
"@platforma-open/milaboratories.compositional-analysis.kind": patch
---

- The replicates check requests 1 GiB of memory and one CPU. The scCODA analysis requests 48 GiB to accommodate more samples and cell types.
- On supported queues, the analysis and replicates check each retry up to twice after running out of memory, doubling the request each time
- Small bug fixes and improvements
