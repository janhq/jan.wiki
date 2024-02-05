### [Definition of Done (DoD) and Definition of Ready (DoR)](https://github.com/janhq/jan/wiki/DoD-and-DoR)
### Git flow: 
1. The default branch is `dev`.
2. Feature branches are created from `dev`.
3. When a feature is complete it is merged into the `dev` branch (rebase & squash merge)
4. Release cut: merge from `dev` into `main` (merge commits).
5. If an issue in main arises during regression testing, a `regression/fix` branch is created from `main`.
6. After the regression fix is completed, it's merged back into `main`.
7. Following a release, merge the `main` branch back into `dev` (merge commits).

Note: Nightly Build will be based on the dev branch. Only during cut release phase, nightlyBuild will be based on Pre-release branch.

For more infomation, please [visit](https://github.com/janhq/jan/wiki/DoD-and-DoR#phase-4-release-dor)

![image](https://github.com/janhq/jan/assets/64197333/ed33c818-fd0a-4d78-9820-4c886e7fb60f)


