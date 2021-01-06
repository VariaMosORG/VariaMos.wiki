# VariaMos development workflow

The next figure shows the VariaMos development workflow strategy. This strategy is based on a [forking workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow).

![CI](https://i.ibb.co/fNTzJCL/Architecture-CI-1.png)

## Branches

The branches presented in the previous figure are explained next.
* **variamos/main:** it is the main branch. This branch is used to contain the VariaMos stable versions and generate the new releases.
* **variamos/development:** it is the development branch. This branch is used to receive the new features or functionalities. These features are tested in order to provide more stable versions.
* **developer/variamos/development:** it represents the developer own repo, in which each developer develops the new functionalities or [internal plugins](https://github.com/danielgara/VariaMos/wiki/Plugin-Documentation).

As you can see in the previous figure, developers has to fork the variamos/development branch, in order to develop her/his own functionalities. We suggest you to read the [forking workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow) documentation in order to understand how this approach works.

Finally, you can see that there are three main processes in the 