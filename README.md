# cf-commerce-pic

Cloudflare R2 电商站图片自动补齐任务：为缺失的列表缩略图（WebP, 500px）和详情图集（WebP）定时生成回写。

配套主站部署在 Cloudflare Pages（Nuxt/Nitro），CF 隔离环境内无 sharp 原生二进制，无法服务端转码，故由 GitHub Actions 在外部定时执行。

## 工作流

- `.github/workflows/refresh-images.yml`
- 触发：定时每 30 分钟（UTC）+ Actions 页手动 Run workflow。
- 两个脚本幂等：已存在的派生图自动跳过，只补缺口。

## 仓库 Secrets（Settings → Secrets and variables → Actions）

| Secret | 说明 |
|---|---|
| `CLOUDFLARE_EMAIL` | CF 注册邮箱 |
| `CLOUDFLARE_API_KEY` | Global API Key（非 Bearer User Token） |
| `CLOUDFLARE_ACCOUNT_ID` | CF 账号 ID |

桶名固定为 `commerce-images-apac`（脚本内 `R2_BUCKET` 默认值）。

## 脚本

- `scripts/gen-thumbs.mjs`：原图 `products/<base>.<ext>` → `products/thumbs/<base>.webp`，宽 500，WebP q72。
- `scripts/gen-detail.mjs`：原图 → `products/detail/<base>.webp`，宽不放大，WebP q75。
