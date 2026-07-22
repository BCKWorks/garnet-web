# Garnet Web — Bounty Bounters Parking Page

`bountybounters.com`용 정적 Parking Page입니다. Framework·서버·DB 없이 `web/` 안의 HTML/CSS만 사용합니다.

## Local Preview

저장소 루트에서:

```bash
# Python 3
python -m http.server 8080 --directory web

# 또는 Node.js
npx --yes serve web
```

브라우저에서 `http://localhost:8080` 을 엽니다.

파일만 직접 열어도 핵심 문구는 확인할 수 있습니다 (`web/index.html`).

## Deploy

Private `garnet`의 `web/`을 public [`BCKWorks/garnet-web`](https://github.com/BCKWorks/garnet-web)으로 동기화한 뒤, 그쪽 GitHub Pages로 배포합니다.

| 항목 | 값 |
|---|---|
| Source (private) | `garnet` → `web/` |
| Trigger | `web` 브랜치 push, 또는 `workflow_dispatch` |
| Workflow | `.github/workflows/deploy-web.yml` |
| Target (public) | `BCKWorks/garnet-web` `main` |
| Pages | `garnet-web` Settings → Pages → Deploy from a branch → `main` / `(root)` |
| Custom Domain | `bountybounters.com` (`CNAME` 포함) |

### Secret (한 번만)

`garnet` Repository Secrets에 `GARNET_WEB_TOKEN`을 추가합니다.

1. GitHub → Settings → Developer settings → Personal access tokens
2. Fine-grained token 권장: `BCKWorks/garnet-web`에 **Contents: Read and write**
3. `garnet` → Settings → Secrets and variables → Actions → New secret
   - Name: `GARNET_WEB_TOKEN`
   - Value: 발급한 token

### DNS (GitHub Pages)

| Host | Type | Value |
|---|---|---|
| `@` | A | `185.199.108.153` / `185.199.109.153` / `185.199.110.153` / `185.199.111.153` |
| `@` | AAAA | `2606:50c0:8000::153` / `2606:50c0:8001::153` / `2606:50c0:8002::153` / `2606:50c0:8003::153` |
| `www` | CNAME | `bckworks.github.io` |

`garnet-web` Settings → Pages에서:

1. Source: **Deploy from a branch** → `main` / `(root)`
2. Custom domain: `bountybounters.com`
3. **Enforce HTTPS** 활성화

## Scope

Issue [#14](https://github.com/BCKWorks/garnet/issues/14) (WEB-0000) 기준. 정식 홈페이지·Devlog·Analytics는 포함하지 않습니다.
