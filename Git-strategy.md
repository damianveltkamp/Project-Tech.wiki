## Git strategy

For my git strategy I will be using feature branches prefixed with "feature/PT-" after this will come the number of the issue that is made for this feature plus the name of the feature.

Example:

```
feature/PT-1__login-component
```

New branches will be created from the main branch, before creating a new branch I will make sure that my local main branch is up to date with my remote by fetching the remote data.
When im done developing a feature I will be making a pull request to master and add a reviewer to this pull request, when the pull request is checked it will be merged into main.

### Git tools

I will be using some git tooling and integrate that into my neovim environment.
The main tool I use is:

[Vim fugitive](https://github.com/tpope/vim-fugitive)

This tool allows me to quickly commit and push from within neovim.
