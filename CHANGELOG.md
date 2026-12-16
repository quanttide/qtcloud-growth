# Changelog

## [Unreleased]

- 站点资源（OSS 桶 / CDN 域名 / CDN 规则 / DNS 记录）补 `manifests/terraform/` 并 import 进 terraform 状态；`deploy` 工作流先 `terraform apply` 再上传
- 收 qtgrowth 的 site：`src/site` 改组为本应用的 `src/lite`（包名 `qtcloud-growth-lite`），补 `deploy-lite.yml`（tag `lite/**` → 桶 `qtcloud-growth-lite` → CDN `lite.growth.cloud.quanttide.com`）

