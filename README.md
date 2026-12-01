About openhands-sdk-feedstock
=============================

Feedstock license: [BSD-3-Clause](https://github.com/conda-forge/openhands-sdk-feedstock/blob/main/LICENSE.txt)

Home: https://docs.openhands.dev/sdk

Package license: MIT

Summary: A clean, modular SDK for building AI agents with OpenHands V1.

Development: https://github.com/OpenHands/software-agent-sdk

Documentation: https://docs.openhands.dev/sdk/getting-started

The OpenHands Software Agent SDK provides Python, TypeScript, and REST APIs for **building agents that work with code**.

You can use the OpenHands Software Agent SDK for:
* One-off tasks, like building a README for your repo
* Routine maintenance tasks, like updating dependencies
* Major tasks that involve multiple agents, like refactors and rewrites

Importantly, agents can either use the local machine as their workspace, or run inside ephemeral workspaces
(e.g. in Docker or Kubernetes) using the Agent Server.

You can even use the SDK to build new developer experiences: it’s the engine behind the
[OpenHands CLI](https://github.com/OpenHands/OpenHands-CLI) and [OpenHands Cloud](https://github.com/OpenHands/OpenHands).

Get started with some [examples](https://docs.openhands.dev/sdk/guides/hello-world) or [check out the docs](https://docs.openhands.dev/sdk) to learn more.

Current build status
====================


<table><tr>
    <td>All platforms:</td>
    <td>
      <a href="https://github.com/conda-forge/openhands-sdk-feedstock/actions/workflows/conda-build.yml">
        <img src="https://github.com/conda-forge/openhands-sdk-feedstock/actions/workflows/conda-build.yml/badge.svg?event=push&branch=main">
      </a>
    </td>
  </tr>
</table>

Current release info
====================

| Name | Downloads | Version | Platforms |
| --- | --- | --- | --- |
| [![Conda Recipe](https://img.shields.io/badge/recipe-openhands--sdk-green.svg)](https://anaconda.org/conda-forge/openhands-sdk) | [![Conda Downloads](https://img.shields.io/conda/dn/conda-forge/openhands-sdk.svg)](https://anaconda.org/conda-forge/openhands-sdk) | [![Conda Version](https://img.shields.io/conda/vn/conda-forge/openhands-sdk.svg)](https://anaconda.org/conda-forge/openhands-sdk) | [![Conda Platforms](https://img.shields.io/conda/pn/conda-forge/openhands-sdk.svg)](https://anaconda.org/conda-forge/openhands-sdk) |

Installing openhands-sdk
========================

Installing `openhands-sdk` from the `conda-forge` channel can be achieved by adding `conda-forge` to your channels with:

```
conda config --add channels conda-forge
conda config --set channel_priority strict
```

How to use
----------

<details>
<summary>With conda</summary>

```
conda install openhands-sdk
```

</details>

<details>
<summary>With mamba</summary>

```
mamba install openhands-sdk
```

</details>

<details>
<summary>With pixi</summary>

```
# for adding to your local project
pixi add openhands-sdk
# for installing globally
pixi global install openhands-sdk
```

</details>

Search package versions
-----------------------

It is possible to list all of the versions of `openhands-sdk` available on your platform:

<details>
<summary>With conda</summary>

```
conda search openhands-sdk --channel conda-forge
```

</details>

<details>
<summary>With mamba</summary>

```
mamba search openhands-sdk --channel conda-forge
```

</details>

<details>
<summary>With pixi</summary>

```
pixi search openhands-sdk --channel conda-forge
```

</details>

<details>
<summary>With mamba repoquery, which may provide more information</summary>

```
# Search all versions available on your platform:
mamba repoquery search openhands-sdk --channel conda-forge

# List packages depending on `openhands-sdk`:
mamba repoquery whoneeds openhands-sdk --channel conda-forge

# List dependencies of `openhands-sdk`:
mamba repoquery depends openhands-sdk --channel conda-forge
```

</details>



About conda-forge
=================

[![Powered by
NumFOCUS](https://img.shields.io/badge/powered%20by-NumFOCUS-orange.svg?style=flat&colorA=E1523D&colorB=007D8A)](https://numfocus.org)

conda-forge is a community-led conda channel of installable packages.
In order to provide high-quality builds, the process has been automated into the
conda-forge GitHub organization. The conda-forge organization contains one repository
for each of the installable packages. Such a repository is known as a *feedstock*.

A feedstock is made up of a conda recipe (the instructions on what and how to build
the package) and the necessary configurations for automatic building using freely
available continuous integration services. Thanks to the awesome service provided by
[Azure](https://azure.microsoft.com/en-us/services/devops/) and [GitHub](https://github.com/)
it is possible to build and upload installable packages to the
[conda-forge](https://anaconda.org/conda-forge) [anaconda.org](https://anaconda.org/)
channel for Linux, Windows and OSX respectively.

To manage the continuous integration and simplify feedstock maintenance,
[conda-smithy](https://github.com/conda-forge/conda-smithy) has been developed.
Using the ``conda-forge.yml`` within this repository, it is possible to re-render all of
this feedstock's supporting files (e.g. the CI configuration files) with ``conda smithy rerender``.

For more information, please check the [conda-forge documentation](https://conda-forge.org/docs/).

Terminology
===========

**feedstock** - the conda recipe (raw material), supporting scripts and CI configuration.

**conda-smithy** - the tool which helps orchestrate the feedstock.
                   Its primary use is in the construction of the CI ``.yml`` files
                   and simplify the management of *many* feedstocks.

**conda-forge** - the place where the feedstock and smithy live and work to
                  produce the finished article (built conda distributions)


Updating openhands-sdk-feedstock
================================

If you would like to improve the openhands-sdk recipe or build a new
package version, please fork this repository and submit a PR. Upon submission,
your changes will be run on the appropriate platforms to give the reviewer an
opportunity to confirm that the changes result in a successful build. Once
merged, the recipe will be re-built and uploaded automatically to the
`conda-forge` channel, whereupon the built conda packages will be available for
everybody to install and use from the `conda-forge` channel.
Note that all branches in the conda-forge/openhands-sdk-feedstock are
immediately built and any created packages are uploaded, so PRs should be based
on branches in forks, and branches in the main repository should only be used to
build distinct package versions.

In order to produce a uniquely identifiable distribution:
 * If the version of a package **is not** being increased, please add or increase
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string).
 * If the version of a package **is** being increased, please remember to return
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string)
   back to 0.

Feedstock Maintainers
=====================

* [@eunos-1128](https://github.com/eunos-1128/)

