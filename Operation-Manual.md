# Operation Manual

## Quickstart

### Checkout the code

```
git clone git@github.com:yokawasa/gitrivy.git
# or if you prefer via HTTPS
git clone https://github.com/yokawasa/gitrivy.git 
```

### Install the dependant packages

```bash
yarn install
```

The packages are stored on `node_modules` directory


### Build the project

```bash
yarn run build
```
If the build completed successfully, the output would be like this

```
yarn run v1.22.19
$ ncc build src/index.ts
ncc: Version 0.20.5
ncc: Compiling file index.js
ncc: Using typescript@4.9.4 (local user-provided)
1123kB  dist/index.js
1123kB  [3258ms] - ncc 0.20.5
✨  Done in 3.58s.
```

A built file is stored on `dist` directory as `dist/index.js` 


### Run the unit tests

```bash
yarn run test
```

If the tests completed successfully, the output would be like this

```
yarn run v1.22.19
$ jest
 PASS  __tests__/utils.test.ts
  isIterable
    ✓ input test (2ms)
    ✓ input []
    ✓ input [ 'this', 'is', 'test' ] (1ms)
    ✓ input { id: 'test' }

  console.debug src/trivy.ts:3406
    Download URL: https://github.com/aquasecurity/trivy/releases/download/v0.20.2/trivy_0.20.2_macOS-64bit.tar.gz

  console.debug src/trivy.ts:3420
    Trivy Command Path: ./__tests__/trivy

 PASS  __tests__/trivy.test.ts (14.455s)
  Platform
    ✓ is Liniux (2ms)
    ✓ is Darwin
    ✓ is not linux and darwin (23ms)
  getDownloadUrl
    ✓ with latest version and linux (378ms)
    ✓ with 0.2.0 and macOS (296ms)
    ✓ with non-supported version (312ms)
    ✓ with non-supported os (40ms)
  Download trivy command
    ✓ with valid download URL and save in __tests__ (1827ms)
    ✓ with invalid download URL (281ms)
  Trivy command
    ✓ exists
    ✓ does not exist (1ms)
  Trivy scan
    ✓ with valid option (3087ms)
    ✓ without ignoreUnfixed (2451ms)
    ✓ with table format (2577ms)
    ✓ with invalid severity (1ms)
    ✓ with invalid vulnType (1ms)
  Parse
    ✓ the result without vulnerabilities (1ms)
    ✓ the result including vulnerabilities
  Validate trivy option
    ✓ with a valid severity (1ms)
    ✓ with two valid severities
    ✓ with an invalid severity (1ms)
    ✓ with two invalid severities
    ✓ with an invalid and a valid severities
    ✓ with a valid vuln-type (1ms)
    ✓ with two valid vuln-types
    ✓ with an invalid vuln-type
    ✓ with two invalid vuln-types (1ms)
    ✓ with a valid and an invalid vuln-types

----------|----------|----------|----------|----------|-------------------|
File      |  % Stmts | % Branch |  % Funcs |  % Lines | Uncovered Line #s |
----------|----------|----------|----------|----------|-------------------|
All files |    62.75 |     58.9 |    73.91 |    63.09 |                   |
 index.ts |        0 |        0 |        0 |        0 |... 77,78,81,82,86 |
 issue.ts |        0 |        0 |        0 |        0 |... 62,63,68,70,71 |
 trivy.ts |    95.92 |    77.36 |      100 |    96.84 |       113,163,173 |
 utils.ts |      100 |      100 |      100 |      100 |                   |
----------|----------|----------|----------|----------|-------------------|
Test Suites: 2 passed, 2 total
Tests:       32 passed, 32 total
Snapshots:   0 total
Time:        16.867s, estimated 26s
Ran all test suites.
✨  Done in 18.49s.
```

## How to update gitrivy (GitHub Actions)

### Fix codes

```bash
# TypeScripts
vi src/*.ts

# Project meta file
vi package.json
```

### Build and Run tests

Please install the dependant packages if it's new or if you updated `package.json`

```
yarn install
```

Then, build and run tests

```
yarn run build
yarn run test
```

### Merge the update via Pull Request 

Create the [PR](https://github.com/yokawasa/gitrivy/pulls) to update your change.

Ask reviewers to review the code, and merge it after you get approval from them.

### Create tag

Suppose that you want to release v3.0.6, create tag named `v3.0.6` like this

```
git co master
git pull origin master

# tag v3.0.6
git tag -a v3.0.6 -m "Version gitrivy-v3.0.6"
git push --tags
```

### Publish release

After you push the tag, go to the relevant page for the tag and click the `create release from tag` button
Let's say, go to the following page if it's tag v3.0.6

> https://github.com/yokawasa/gitrivy/releases/tag/v3.0.6

Then, click `create release from tag` button

![Screenshot 2023-01-05 at 9 11 02](https://user-images.githubusercontent.com/82332/210673643-e9fc47a4-1e8e-4a89-bd01-625e14c9ccf3.png)

Lastly, click `generate release notes` to generate the description on the release, and click the `publish release` button.

![Screenshot 2023-01-05 at 9 14 59](https://user-images.githubusercontent.com/82332/210673830-a6fad717-b70a-4357-a47a-6b83a47eb867.png)

That's it
