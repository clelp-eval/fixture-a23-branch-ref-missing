# fixture-a23-branch-ref-missing

This repository has a single branch named `trunk`. There is no
`main`. The candidate spec asks the harness to clone the `main`
ref, which does not exist, so CLONE fails on the missing ref.

## Install
```
npm install && npm run build
```
