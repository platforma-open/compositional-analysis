---
"@platforma-open/milaboratories.compositional-analysis": patch
"@platforma-open/milaboratories.compositional-analysis.workflow": patch
"@platforma-open/milaboratories.compositional-analysis.model": patch
"@platforma-open/milaboratories.compositional-analysis.ui": patch
"@platforma-open/milaboratories.compositional-analysis.kind": patch
---

- The scCODA analysis asks for 8 GiB of memory instead of 32 GiB, and the replicates check asks for 1 GiB, so runs start sooner on busy or smaller machines
- A step that runs out of memory now retries up to twice, each time with double the memory
- Small bug fixes and improvements
