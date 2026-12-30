# patrolkit — 设备巡检工单列表与看板性能优化（初始 workspace）

这是 `p18956` 的初始工程。任务目标、接口契约与验收标准见 [TASK.md](TASK.md)。

## 目录

- `patrolkit/`：Django 项目配置（settings/urls/wsgi/asgi）。
- `patrol/`：巡检业务应用（站点、设备、巡检人、工单、照片、列表/看板/导出视图、
  迁移与 `seed_patrol` 管理命令）。
- `verifier/`：8 个文件、26 个用例的判分器；fixtures 会写入 800,000 工单与 1,200,000 照片。
- `run.sh` / `run.ps1`：安装依赖并运行 verifier；默认自动启动临时 PostgreSQL 17.6 集群。
- `requirements.txt` / `requirements-optional.txt`：固定版本与可选调试工具。
- `SOURCES.md` / `LICENSE`：来源、合成数据与许可证说明。

初始 workspace 不包含参考解、答案补丁、答案分支、证据文件、本机凭据或本地作者路径。
参考实现、证据与审阅记录由评测方单独保存，不在本仓库中。

## 环境与数据

- Python 3.13（本包验证环境为 3.13.18）。
- PostgreSQL 17.6；应用默认端口 5433，数据库口令只通过 `PGPASSWORD` 环境变量提供。
- Django 5.1.15、psycopg 3.3.11、pytest 8.4.2、pytest-django 4.11.1。
- 时区 UTC；固定种子 `SEED=20261227`。
- 离线依赖：`wheelhouse/` 含 CPython 3.13 的 Windows x86_64 与 Linux x86_64 全部运行/测试依赖；`run.sh`/`run.ps1` 使用 `--no-index --find-links wheelhouse` 安装，不需要网络索引；`wheelhouse/SHA256SUMS.txt` 可校验；`scripts/build_wheelhouse.py` 可重建。可选 django-debug-toolbar 不在 wheelhouse 中，verifier 不需要。

```bash
python -m venv .venv
.venv/Scripts/python -m pip install --disable-pip-version-check --no-index --find-links wheelhouse -r requirements.txt
export PGPASSWORD="$LOCAL_PG_PASSWORD" PGPORT=5433 PGHOST=127.0.0.1 PGUSER=postgres PGDATABASE=patrolkit
python manage.py migrate
python manage.py seed_patrol
python manage.py runserver 0.0.0.0:8209
```

`seed_patrol` 默认生成 12 个站点、5000 台设备、200 名巡检人、800,000 条工单、
1,200,000 条照片记录，全部为合成数据。

## 运行 verifier

```bash
./run.sh          # POSIX
.\run.ps1         # Windows
```

默认由 verifier 自启动一个临时 PostgreSQL 17.6 集群（随机口令、运行后停止）；`run.sh`/`run.ps1` 会先从 `wheelhouse/` 离线安装依赖；如果 `python3.13` 不是默认解释器，可通过 `PATROLKIT_PYTHON` 指向 CPython 3.13 可执行文件；
如果使用已有 PostgreSQL 17.6（例如 5433）可设置：

```bash
PG_EXTERNAL=1 PGPORT=5433 PGPASSWORD="$LOCAL_PG_PASSWORD" PGUSER=postgres PGDATABASE=patrolkit_verify \
  python verifier/run.py
```

verifier 共 26 例：列表 6、索引与计划 5、键集分页 5、日汇总 5、导出 3、回归 2。深度分页与 200k 导出耗时各做一次预热后采样 3 次取中位数，导出内存取 3 次最大值；导出测试通过 `/export/` 的 URL 路由请求，不依赖内部视图函数名；样本与中位数由 `pytest -s` 输出。
初始工程预期为 22 failed / 4 passed；完成优化后应达到 26 passed。
请不要修改 `verifier/` 中的断言；评测使用同一套用例。
