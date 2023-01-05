# How to update gitrivy (GitHub Actions)

## Fix codes

```bash
# TypeScripts
vi src/*.ts

# Project meta file
vi package.json
```

## Build and Run tests

Please install the dependant packages if it's new or if you updated `package.json`

```
yarn install
```

Then, build and run tests

```
yarn run build
yarn run test
```

## Merge the update via Pull Request 

Create the [PR](https://github.com/yokawasa/gitrivy/pulls) to update your change.

Ask reviewers to review the code, and merge it after you get approval from them.

## Create tag

Suppose that you want to release v3.0.6, create tag named `v3.0.6` like this

```
git co master
git pull origin master

# tag v3.0.6
git tag -a v3.0.6 -m "Version gitrivy-v3.0.6"
git push --tags
```

## Publish release

After you push the tag, go to the relevant page for the tag and click the `create release from tag` button
Let's say, go to the following page if it's tag v3.0.6

> https://github.com/yokawasa/gitrivy/releases/tag/v3.0.6

Then, click `create release from tag` button

![Screenshot 2023-01-05 at 9 11 02](https://user-images.githubusercontent.com/82332/210673643-e9fc47a4-1e8e-4a89-bd01-625e14c9ccf3.png)

Lastly, click `generate release notes` to generate the description on the release, and click the `publish release` button.

![Screenshot 2023-01-05 at 9 14 59](https://user-images.githubusercontent.com/82332/210673830-a6fad717-b70a-4357-a47a-6b83a47eb867.png)

