# Cloud installation (TERRA)

If you don't have an account on [Terra](https://terra.bio), you must first set up a Google Cloud and Terra account. You can find more information [here](https://support.terra.bio/hc/en-us/categories/360005881492-Getting-Started).

If you are already a Terra user, you can find C-BIRD in this [Dockstore link](https://dockstore.org/workflows/github.com/Kincekara/C-BIRD/cbird-workflow:main?tab=info). You can add C-BIRD to your workflows by clicking the Terra button on the top right. Please follow the dependencies page after installation for the necessary files and databases.

# Local Installation
## WDL requirements
WDL workflows need a workflow engine and a containerization solution to run. You must install one of the workflow engines and container runtimes below into a Unix-based operating system. Please note that C-BIRD tested with Cromwell and uDocker in our local HPC, and running instructions will be given for Cromwell. 

Workflow engines:
* [Cromwell](https://cromwell.readthedocs.io/en/stable/) 84 or higher
* [miniwdl](https://miniwdl.readthedocs.io/en/latest/index.html) 1.8.0 or higher

Container runtimes:
* [Docker](https://www.docker.com/) 20.10.0 or higher
* [uDocker](https://indigo-dc.github.io/udocker/) 1.3.5 or higher

_**Notes**: Cromwell requires Java 11 runtime environment. Miniwdl requires Python 3.6. uDocker is an alternate container runtime that can execute docker containers without root privileges._

## Getting C-BIRD
You can get C-BIRD via git.

`git clone https://github.com/Kincekara/C-BIRD.git`
