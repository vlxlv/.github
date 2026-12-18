# vlxlv

A

## 核心仓

`agy-pool-rust`（canonical）、`Antigravity-Manager`、`my-agy-plugin`、`pi-agy-pool`（A）；其余多为参考 fork（B）。

## Canonical 表（跨组织）

| 领域 | Canonical 落点 |
|---|---|
| 代理核心（honk-box / atpd / shoes） | `atpd-project` |
| 规则 | `debiansid/Rules` |
| sing-box 维护线 | `debiansid/sing-box`（+ `sing-ebpf` / `sing-box-build`） |
| Alpine / 路由 / 固件 | `homerouter` |
| Android 内核 / KernelSU+SuSFS 构建 | `yapixel` |
| KernelSU 上游 rebase | `RexxSU/KernelSU` |
| AI 工具（agy 主线） | `vlxlv`（canonical: `vlxlv/agy-pool-rust`） |
| 历史 fork 镜像 | `ruaue`（只进不出，见下） |

## 新 fork / 新仓落点规则

- 按上表 canonical 落点建仓；同名重复只保留一个 canonical，其余标注 `superseded by <owner/repo>` 并分批归档（只 archive，不 delete）。
- **`ruaue` 只进不出**：不再新增同类 fork；已有仓只收口维护 / 分批归档，新增需求改投对应 canonical 组织。
- 新仓规范：全小写连字符命名、默认分支 `main`（存量仓默认分支不强改）；建仓即写一句话 description + topics 分级（`tier:s/a/b/c`）。
- 归档只 archive 不 delete；带 GitHub Pages 的仓禁止归档 / 转私有 / 改名 / 关 Pages。
