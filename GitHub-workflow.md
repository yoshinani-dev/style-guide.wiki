<!--
type: page
draft: false
-->

## 定期的なパッケージのバージョンアップ方法

`.github/dependabot.yml`を準備します。


```yml
version: 2
updates:
  # ルートのpackage.jsonの更新設定
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
      day: "monday"
      timezone: "Asia/Tokyo"
    versioning-strategy: "auto"
    labels:
      - "dependencies"
    commit-message:
      prefix: "chore"
      include: "scope"
    groups:
      dependencies:
        patterns:
          - "*"
    ignore:
      - dependency-name: "*"
        update-types: ["version-update:semver-major"]
```