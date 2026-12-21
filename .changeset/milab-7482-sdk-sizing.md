---
"@platforma-open/milaboratories.compositional-analysis": patch
"@platforma-open/milaboratories.compositional-analysis.workflow": patch
"@platforma-open/milaboratories.compositional-analysis.model": patch
"@platforma-open/milaboratories.compositional-analysis.ui": patch
"@platforma-open/milaboratories.compositional-analysis.kind": patch
---

- The scCODA analysis asks for 8 GiB of memory instead of 32 GiB, and the replicates check asks for 1 GiB, so runs start sooner on busy or smaller machines
- On supported queues, the analysis and replicates check each retry up to twice after running out of memory, doubling the request each time
- Small bug fixes and improvements
