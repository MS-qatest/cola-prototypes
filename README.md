# Cola prototypes

User-facing flow diagrams, published with GitHub Pages.

- `cloud-sync/`: Onboarding, local data ownership and cloud sync, for build 2.0.0.529.
- `cloud-sync/cases.html`: Manual QA execution handbook, linked to the flow diagrams.

Open `index.html` locally, or serve this directory with any static HTTP server. No build step or external dependencies are required.

To update the QA handbook, edit `cloud-sync/case-catalog.json`, then run:

```sh
node cloud-sync/build-cases.mjs
```

The builder validates stable IDs and required fields, derives counts from the case list, and generates a standalone HTML page. Keep existing IDs when editing or extending coverage. Historical results are macOS evidence from build 529, not results of a new execution or of Windows. New cases stay unexecuted until supported by actual evidence.

The page exports the currently filtered cases as a UTF-8 CSV: one row per branch, with blank execution fields and a fresh `未执行` result (explicitly excluded cases remain skipped). The platform selector labels that run; cross-device and platform-specific branches still require their documented fixture conditions. All account credentials and machine-specific setup remain outside this public site.

### 删除后恢复回归

H01–H19 对应 #7137、#7140 与 #7141（参考提交 `1a210d557`）。A–G 保持 529 基线；源文件支持逐用例 `applicability`、`sourceRef` 和已知限制依据。实际客户端、后端版本在 CSV 中分别填写，不从参考构建自动复制。
