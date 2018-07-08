Custom commands can be done using this template in your init file.

``` javascript
atom.packages.onDidActivateInitialPackages(() => {
  const gitPlus = atom.packages.getActivePackage('git-plus')
  if (gitPlus) {
    const gp = gitPlus.mainModule.provideService()
    // commands go here, see below
  }
})
```

## Commands
Please feel free to add commands you use

**Unstage The Last Commit**
``` javascript
gp.registerCommand('atom-text-editor', 'akonwi:unstage-last-commit', () => {
  gp.getRepo().then(repo => gp.run(repo, 'reset HEAD~1'))
})
```