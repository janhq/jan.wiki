### [Definition of Done (DoD) and Definition of Ready (DoR)](https://github.com/janhq/jan/wiki/DoD-and-DoR)
### Git flow: 
- Default branch: dev
- main -> release tag
- Every new feature/ bug fix has to checkout from the default branch as dev. Then merge to dev with rebase and squash?
- Patch fix during regression -> main
- Merge dev into main after released
- Nightly Build will be based on the dev branch. Only during cut release phase, nightlyBuild will be based on Pre-release branch.
For more infomation, please [visit](https://github.com/janhq/jan/wiki/DoD-and-DoR#phase-4-release-dor)

![image](https://github.com/janhq/jan/assets/64197333/ed33c818-fd0a-4d78-9820-4c886e7fb60f)


