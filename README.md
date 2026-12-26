# DockerFIle

<!-- github-actions-workflows -->
## GitHub Actions Workflows

本仓库 `.github/workflows/` 下共有 **2** 个 workflow：

| Workflow | 名称 | 触发 | Runner | 主要步骤 | 用到的 secrets / vars |
|---|---|---|---|---|---|
| `build.yml` | build | push(paths=**/Dockerfile/**/*.py/**/*.sh) | ubuntu-latest | build: Checkout code → Set up Docker Buildx → Log in to Aliyun ACR → Get current date → Detect changed services → Build and push Docker images to ACR | secrets: ALIYUN_NAMESPACE, ALIYUN_PASSWORD, ALIYUN_USERNAME |
| `simple.yml` | CI | workflow_dispatch | ubuntu-latest | build: Checkout code → Set up Docker Buildx → Log in to Aliyun ACR → Get current date → Build and push Docker images to ACR | secrets: ALIYUN_NAMESPACE, ALIYUN_PASSWORD, ALIYUN_USERNAME |
