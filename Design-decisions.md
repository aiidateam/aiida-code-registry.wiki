This document collects decisions and open questions concerning the design of the code registry.


## Templating mechanism vs duplication

There are certainly aspects of the computer setup that users of the AiiDA code registry will want to customize.
We can vaguely differentiate two types of customization:

 1. Popular "variants", for example corresponding to different scheduler partitions using `#SBATCH --partition=...`. Other aspects of the configuration may depend on the variant (e.g. `mpiprocs_per_machine`).
 2. User-specific customizations, e.g. setting `#SBATCH --account=...` on the computer level in order to avoid having to specify the account for every calculation.

One could imagine solving this by introducing variables using a templating language, such as [jinja](https://jinja.palletsprojects.com/en/2.11.x/), e.g. `#SBATCH --account={{account}}`.
`verdi computer setup` and its colleagues would then need to detect these template variables and prompt the user for them.
It may be possible and worthwhile to investigate this route, but it is also clear that it adds complexity by introducing another level of prompting & logic.

For the time being, a simpler solution is to address 1. by providing separate yaml files for the different variants (resulting in some duplication), and to address 2. by leaving user-specific customizations outside the yaml file and letting users overwrite the default values with the ones they desire.

For example, the following overwrites the computer `label` and lets the user enter their own `prepend-text` (confirmed by Ctrl+D).
```
verdi computer setup --config https://.../computers/daint-mc/daint-mc.yml --label my-daint-mc --prepend-text "$(cat)"
```