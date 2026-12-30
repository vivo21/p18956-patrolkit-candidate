# SOURCES — 数据来源、依赖与许可证

## 数据来源

本任务的数据集全部为合成数据，由 `patrol/management/commands/seed_patrol.py` 生成，
不含真实生产数据、真实设备、真实人员、个人隐私、有效凭证或无权交付的第三方内容。

- 固定种子：`SEED=20261227`。
- 规模：12 个站点、5000 台设备、200 名巡检人、800,000 条工单、1,200,000 条照片记录。
- 时间范围：2025-01-01 00:00:00 UTC 至 2025-12-31 23:59:59 UTC。
- 照片记录只含合成路径（`https://photos.invalid/...`）与合成时间，不含真实图片。
- 站点、设备、巡检人与工单内容均为虚构。

## 原创内容与授权

本初始工程的题面、业务代码、种子命令与 verifier 为原创内容，随本仓库 MIT 许可证
（见 `LICENSE`）提供，覆盖 AI 模型训练、评测与改写加工。初始 workspace 不包含参考解、
答案补丁、答案分支或证据。

## 第三方依赖与许可证

| 组件 | 版本 | 许可证 |
|---|---|---|
| Python | 3.13.18 | PSF License |
| PostgreSQL | 17.6 | PostgreSQL License |
| Django | 5.1.15 | BSD-3-Clause |
| psycopg / psycopg-binary | 3.3.11 | LGPL-3.0-only |
| pytest | 8.4.2 | MIT |
| pytest-django | 4.11.1 | BSD-3-Clause |
| sqlparse | 0.6.1 | BSD-3-Clause |
| tzdata | 2026.6 | Apache-2.0 |
| pluggy | 1.7.0 | MIT |
| packaging | 26.4 | Apache-2.0 OR BSD-2-Clause |
| iniconfig | 2.3.1 | MIT |
| pygments | 2.21.1 | BSD-2-Clause |
| colorama | 0.4.6 | BSD-3-Clause |

可选开发工具 `django-debug-toolbar`（`requirements-optional.txt`）为 BSD-3-Clause；
verifier 不依赖它。

psycopg 的实际许可证为 `LGPL-3.0-only`（不是 BSD/MIT），以未修改的依赖形式使用；
许可证与版权声明随依赖分发。其余组件均按上表许可证提供。

## 离线 wheelhouse

`wheelhouse/` 包含 18 个未修改的上游 wheel，覆盖 CPython 3.13 的 Windows x86_64 与
Linux x86_64 运行/测试依赖（Django 5.1.15、psycopg[binary] 3.3.11、pytest 8.4.2、
pytest-django 4.11.1 及传递依赖）；许可证见上表；`wheelhouse/SHA256SUMS.txt` 记录 SHA-256；
`scripts/build_wheelhouse.py` 可重建。可选 django-debug-toolbar 不在 wheelhouse 中。

## 凭证与隐私

本仓库不包含 ClawHunt API key、GitHub token、数据库口令或任何有效凭证；
数据库口令只通过环境变量提供给测试进程。合成数据不含真实个人或生产信息。
