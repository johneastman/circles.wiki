# Development Notes

## Errors

### GitHub Actions: Cannot read property '@testing-library/jest-dom' of undefined
```
Run npm ci
  npm ci
  shell: /usr/bin/bash -e {0}
npm ERR! Cannot read property '@testing-library/jest-dom' of undefined

npm ERR! A complete log of this run can be found in:
npm ERR!     /home/runner/.npm/_logs/2023-09-26T17_14_38_611Z-debug.log
```

Due to a npm/node version upgrade, the code was not supported on `node@14.x`. Removing that version from the version matrix fixed the issue.
* https://docs.npmjs.com/cli/v9/configuring-npm/package-lock-json#lockfileversion
* https://stackoverflow.com/questions/76253884/npm-ci-command-failing-with-cannot-read-property-angular-animations-of-undef/76255847#76255847

### Website Does Not Update
Try clearing the browser cache and reloading the page.