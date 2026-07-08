# NeuroSme PrivateHub — GX10 (arm64 / GB10) 部署 Audit + Checklist

> 產出 2026-07-08 · audit by Claude（Paul 要求）
> 對象：把現有 on-prem 部署搬上 **ASUS GX10 / NVIDIA GB10（DGX OS = Ubuntu 24.04, aarch64, Blackwell）**
> 結論先講：**架構已分層正確，不需大改**。GX10 port = 4 件具體事，核心硬斷點只有 1 個（arm64 的 `.so`）。

---

## 0. 破題：GX10 不是「不支援的 OS」

- GX10 出廠 = **DGX OS（Ubuntu 24.04 LTS, aarch64）**，原生 Linux、CUDA + NVIDIA Container Runtime 原廠預裝。`.sh` 跑得動。
- 真正的兩條斷線：**① 架構 x86_64 → arm64（aarch64）② GB10 Blackwell CUDA**。
- 好消息：本專案已用 docker-compose + 多架構 base image + host-Ollama 縫，**大半自動可攜**。

## 1. 可攜性分層現況（audit）

| 層 | 檔案 | 狀態 | 說明 |
|---|---|---|---|
| L2 App 編排 | `docker-compose.onprem.yml` | ✅ | 本地 image + `docker load`、免 registry、`${HOME}/neurosme-data` 資料碟、Mac/Linux 皆適用 |
| L2 backend image | `backend/Dockerfile`（`python:3.12-slim`）| ✅ 多架構 | arm64 重 build 即可 |
| L2 frontend image | `frontend/Dockerfile`（`node:20-slim`）| ✅ 多架構 | 同上 |
| L2 localauth image | `LocalAuth/Dockerfile`（`node:20-alpine`）| ✅ 多架構 | prisma 於 build 時 generate arm64 engine，OK |
| L2 postgres(localauth) | `postgres:16` 官方 | ✅ 多架構 | — |
| **L2 postgres(neurosme)** | `docker/postgres/Dockerfile` | ⛔ **硬斷點** | 見 §2 |
| L4 推論 | `scripts/deploy_ollama_gb10.sh` | 🟡 | host 原生 Ollama，2 處要改（§3）|
| — dev 腳本 | `LocalAuth/start-all-services.sh`、`test-*.sh` | ⛔ 不用 | mac 專用 dev（§4）|
| — 打包 | `build-onprem.sh` / `start.sh`（compose 註解提到）| ⚠️ 缺 | repo 未 commit；要確保在 arm64 build（§3）|

## 2. ⛔ 硬斷點：`pg_cjk_parser.so` 是 amd64 預編譯

`docker/postgres/Dockerfile`：
```dockerfile
FROM pgvector/pgvector:pg16
# 註解：「預編譯於 postgres:16/amd64」
COPY pg_cjk_parser.so /usr/lib/postgresql/16/lib/
```
- `pg_cjk_parser`（繁中全文搜尋 2-gram 切詞）是 **C extension，`.so` 為 x86_64 原生機器碼**。
- 在 GX10（aarch64）載入 → **失敗（wrong ELF class / cannot load）**。multi-arch 重 build **救不了**（它是 binary blob 不是原始碼）。
- **修法**：在 arm64 環境（GX10 本機最省事，或任一 arm64 Linux）**對 `pgvector/pgvector:pg16` 的 arm64 base 重新編譯 `pg_cjk_parser`**，產出 aarch64 的 `.so` 換掉。
  - [ ] 取得 pg_cjk_parser 原始碼（開源）
  - [ ] 於 arm64 postgres:16 dev headers 下 `make` → 得 aarch64 `pg_cjk_parser.so`
  - [ ] 建議把 Dockerfile 改成**多階段編譯**（build stage 內 `make`），而非 COPY 預編 blob → 以後 x86/arm64 都自己編、不再綁架構
  - [ ] rebuild `neurosme2-postgres:latest`（arm64）

## 3. arm64 image 打包 + GB10 Ollama

### 3a. 影像用 arm64 build
- [ ] 確認 `build-onprem.sh`（產 image + `docker save`）**在 arm64 執行**；缺檔就補：核心是
  ```bash
  docker buildx build --platform linux/arm64 -t neurosme-backend:$VER ./backend
  docker buildx build --platform linux/arm64 -t neurosme-frontend:$VER ./frontend
  docker buildx build --platform linux/arm64 -t neurosme2-postgres:$VER ./docker/postgres  # 含 §2 修正
  docker buildx build --platform linux/arm64 -t localauth:$VER ../LocalAuth
  docker save neurosme-backend:$VER neurosme-frontend:$VER neurosme2-postgres:$VER localauth:$VER -o neurosme-onprem-arm64.tar
  ```
- [ ] GX10 上 `docker load -i neurosme-onprem-arm64.tar` → `bash start.sh`（既有 onprem 流程不變）

### 3b. `deploy_ollama_gb10.sh` 要改 2 處 + 補 1 步
- [ ] **補**：先裝**原生 arm64 Ollama**（DGX OS）：`curl -fsSL https://ollama.com/install.sh | sh`（腳本目前假設已裝、只設 override）
- [ ] **改①**：`OLLAMA_LLM_LIBRARY=cuda_v13` → 對照 GB10 實裝 Ollama 的 CUDA 版確認（Blackwell）；不確定就先拿掉讓 Ollama 自偵測，驗證後再鎖版
- [ ] **改②**：`ollama pull gemma4:26b` → **上機當天查真實最新 tag**（知識截止，別照抄；embedder 另裝、若 app 用 bge-m3 一律不換）
- [ ] 驗 host：`curl 127.0.0.1:11434/api/version`、`ollama list`
- [ ] app 連線已對：compose 內 backend 走 `host.docker.internal:11434`（`extra_hosts: host-gateway`）✅ 不用改

## 4. ⛔ 不要用的 mac dev 腳本
- `LocalAuth/start-all-services.sh`：`cd /Users/fweng/localauth`（寫死 mac 家目錄）、`lsof`/`killall`、host 跑 `npm run start:dev` → **純 mac dev**，GX10 不適用。
- `LocalAuth/test-*.sh`、`dev-test.sh`、`quick-test.sh`：dev/API 測試，非部署。
- **GX10 部署路徑 = `docker-compose.onprem.yml`**，LocalAuth 已是正規容器，別回頭用 host 腳本。

## 5. 落地順序（照 nucleus A→B→C）
- [ ] **A. 驗地基**：GX10 `cat /etc/os-release`（DGX OS）/ `uname -m`（`aarch64`）/ `nvidia-smi`（看到 GB10）/ 容器內看得到 GPU：
      `docker run --rm --gpus all nvcr.io/nvidia/cuda:12.6.2-base-ubuntu24.04 nvidia-smi`
- [ ] **B. 修 §2**（arm64 pg_cjk_parser）→ **build §3a**（arm64 images）→ 傳 GX10 `docker load`
- [ ] **C. host Ollama §3b** → `bash start.sh`（onprem compose 起全棧）
- [ ] **D. 驗收**：Caddy 443 進得去 → 登入（LocalAuth）→ KB 檢索（neurosme-db + pgvector + **中文分詞 pg_cjk_parser 要能載**）→ LLM 對話（host Ollama GB10）

## 6. ⚠️ 順帶抓到的安全問題（非 GX10 但要處理）
- `docker-compose.onprem.yml` 內 **JWT_SECRET / DB 密碼 / API key / LLM_ENCRYPTION_KEY 全部明碼寫死並 commit 進 git**（L54-102）。
- 每個客戶用同一組 = 一處外洩全客戶通用。建議：改 `.env`（不進 git）或部署時每客戶自動產秘鑰（`start.sh` 產）。此與 arm64 無關但同樣阻礙「安全出貨」，建議一併處理。

---
## 一句話總結
**GX10 port 不是重寫，是 4 件事**：① 重編 arm64 的 `pg_cjk_parser.so`（唯一硬事）② image 用 arm64 build ③ 修 GB10 Ollama 腳本 2 處 ④ 別用 mac dev 腳本。架構（compose + host-Ollama 縫）已經對了。
