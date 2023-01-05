Suppose you want to use gitrivy [v3.0.6](https://github.com/yokawasa/gitrivy/releases/tag/v3.0.6), here is the sample GitHub Actions workflow:

```yaml
name: Vulnerability Scan

on:
  schedule:
    - cron: '0 9 * * *'

jobs:
  scan:
    name: Daily Vulnerability Scan
    runs-on: ubuntu-18.04
    steps:
      - name: Pull docker image
        run: docker pull sample

      - uses: yokawasa/gitrivy@v3.0.6
        with:
          trivy_version: 0.20.2
          token: ${{ secrets.GITHUB_TOKEN }}
          image: python:3.4-alpine
          ignore_unfixed: true
          issue: true
```

For more info, please refer to the project [README](https://github.com/yokawasa/gitrivy) 
 