# Changelog

Notable changes to `sapx`, the package of `sap`, newest first.
Versions before 0.6.0 are only described in the git history.

## 0.6.1 — 2026-11-10

Upgrading from 0.5? Go straight to 0.6.1 and follow [Upgrading from 0.5](#upgrading-from-05) below.

### Changed
- `aio-pika` is a core dependency: `pip install sapx` can send packets with `sap.worker.packet`, no extra needed.
- `sap.worker` exports the helpers that work with either runner: `CronTask`, `CronResponse`, `CronStat`,
  `FetchStrategy`, `HealthCheckCron`, `LambdaHandler`, `LambdaResponse`, `EventPublisher`, `SignalPacket` and
  `match_amqp_topics`.

### Removed
- The `amqp` extra, added in 0.6.0. `aio-pika` is now a core dependency, so the extra has nothing left to install.
  `pip install "sapx[amqp]"` still works and pip only warns that the extra does not exist; drop it from your
  requirements.

## 0.6.0 — 2026-11-10

**Breaking.** `pip install sapx` no longer installs pymongo, beanie or celery, aioamqp is replaced by aio-pika,
and several modules moved. Follow the steps below before you raise your pin.

### Upgrading from 0.5

#### 1. Install the extras your app uses

These packages are no longer installed by `pip install sapx`:

| Dependency of sapx 0.5 | How to get it in 0.6                                                              |
|------------------------|-----------------------------------------------------------------------------------|
| `pymongo` (and `bson`) | `sapx[beanie]`                                                                    |
| `beanie`               | `sapx[beanie]`                                                                    |
| `celery`               | `sapx[celery]`                                                                    |
| `aioamqp`              | Removed and replaced by `aio-pika`: core from 0.6.1; `amqp`, `celery` or `taskiq` extra in 0.6.0 |

0.6.0 also adds two extras for things sapx never installed: `sqlalchemy` (SQLAlchemy) and `taskiq`
(taskiq and taskiq-aio-pika, for the new Taskiq runner).

```shell
# What 0.5 installed: MongoDB with Beanie, workers on Celery
pip install "sapx[beanie,celery]==0.6.1"

# An app on SQLAlchemy with workers on Taskiq
pip install "sapx[sqlalchemy,taskiq]==0.6.1"
```

If your own code imports `bson`, `pymongo`, `beanie` or `celery`, list them in your own requirements or
install the extra that brings them. Without it, your imports fail with `ModuleNotFoundError`.
sap's own modules that need an extra (`sap.beanie`, `sap.beanie.tests`, `sap.worker.celery` and
`sap.worker.taskiq`) raise an `ImportError` that names the extra. `sap.tests.apm_pymongo` also needs
`sapx[beanie]`, but does not name it.

#### 2. Update the imports that moved

| 0.5                                                                       | 0.6                                                     |
|---------------------------------------------------------------------------|---------------------------------------------------------|
| `sap.fastapi.middleware.InitBeanieMiddleware`                             | `sap.beanie.fastapi.InitBeanieMiddleware`               |
| `sap.tests.crons` (`get_filter_queryset_dummy`, `get_filter_queryset_for_merchant`) | `sap.beanie.tests`                            |
| `sap.worker`: `LambdaTask`, `LambdaWorker`, `register_lambda`, `register_crontask`, `register_tasks_with_celery_beat` | `sap.worker.celery`         |
| `sap.worker.CronTask`, `sap.worker.crons.CronTask` (Celery tasks)         | `sap.worker.celery.CronTask`                            |
| `sap.worker.crons.HealthCheckCron`, `register_crontask`                   | `sap.worker.celery.crons`                               |
| `sap.worker.lambdas`: `LambdaTask`, `LambdaWorker`, `HealthCheckLambda`, `packet_heartbeat` | `sap.worker.celery.lambdas`           |
| `sap.worker.config`                                                       | `sap.worker.celery.config`                              |
| `sap.worker.debug`                                                        | `sap.worker.celery.debug`                               |
| `sap.worker.utils`                                                        | `sap.worker.celery.utils`                               |
| `sap.worker.utils.match_amqp_topics`                                      | `sap.worker.topics.match_amqp_topics`                   |
| `sap.worker.AMQPClient`, `sap.worker.amqp`                                | Removed, see step 3                                     |

Celery apps: `from sap.worker import CronTask` and `from sap.worker.crons import CronTask, HealthCheckCron`
still import, but they now give the base classes shared by both runners, which are not Celery tasks.
Import them from `sap.worker.celery` and `sap.worker.celery.crons` instead.

#### 3. Point signal packets to RabbitMQ

The aioamqp client `AMQPClient` is replaced by an aio-pika `EventPublisher`, shared by all signal packets.
Where you set `AMQPClient.db_params`, set the publisher URL instead, once at startup:

```python
# 0.5
AMQPClient.db_params = settings.RABBITMQ

# 0.6
SignalPacket.publisher.url = settings.RABBITMQ.get_dns()
```

Until the URL is set, `SignalPacket.send()` fails with `AssertionError: Set the EventPublisher url before
publishing.` Sending stays disabled when `SapSettings.is_env_dev` is true.

`SignalPacket` changes:
- `connection_retrieve()`, `get_default_channel()`, `exchange_declare()`, `connections` and
  `extra_exchange_arguments` are removed; the publisher manages its own connection.
- `connection_close()` is removed: call `await SignalPacket.publisher.close()`.
- `queue_declare(task_name)` becomes `queue_declare(channel, task_name)`: it takes an aio-pika channel and
  returns the primary queue.
- `_event_type` becomes `event_type`.
- `send()` to a topic pattern (`*` or `#`) raises `ValueError` instead of `AssertionError`.
- Each publish now waits for the broker to confirm it and carries a message id.

#### 4. Celery tasks on MongoDB: reopen Beanie in each run

In 0.5, `LambdaTask` and `CronTask` called `BeanieClient.reopen_for_current_loop()` before each run, as each
Celery run starts a new event loop. The Celery runner no longer depends on Beanie, so it no longer does this.
If your tasks use a Mongo client that was opened outside the run, reopen it in `handle_process`:

```python
from sap.beanie.client import BeanieClient
from sap.worker.celery import CronTask


class MyCron(CronTask):
    async def handle_process(self, *args, **kwargs):
        await BeanieClient.reopen_for_current_loop()
        return await super().handle_process(*args, **kwargs)
```

Tasks that call `BeanieClient.init(...)` themselves at the start of each run need no change.

#### 5. Crons no longer store their runs

`CronStorage`, `TestStorage`, `BaseCronTask`, `CronTask.storage_class` and `CronTask.storage` are removed,
along with the Airtable cron (`sap.worker.crons_airtable` and its `AirtableStorage`). Instead, each run
logs its status, duration and stats:
`Cron finished: task=... status=... duration=...s stats={...}`. `get_stats()` now returns `[]` by default.
If you subclassed `CronStorage`, move that code into a `handle_process` override.
Remove `pyairtable` from your requirements if only the Airtable cron used it.

#### 6. Pagination

`CursorInfo.get_beanie_query_params()` and `BeanieQueryParams` are removed from `sap.fastapi.pagination`.
Pass the values yourself, and count the query without `limit` and `skip`:

```python
# 0.5
MyDocument.find(filters, **cursor_info.get_beanie_query_params())

# 0.6
MyDocument.find(filters, limit=cursor_info.limit, skip=cursor_info.offset, sort=cursor_info.sort)
```

### Added
- `sap.worker.taskiq` runs lambdas and crons with Taskiq: `make_broker`, `register_lambda`, `register_cron`
  with a Redis `CronLock`, and an `EventDispatcher` that consumes signal packets in its own process
  (`python -m sap.worker.taskiq <module>:<dispatcher>`). It needs the `taskiq` extra.
- `sap.worker.lambdas.LambdaHandler` and `sap.worker.crons.CronTask`: what a lambda or a cron does, whichever
  runner runs it.
- `sap.worker.topics.match_amqp_topics`.
- `sap.fastapi` works without beanie: serializers and auth only check for Beanie documents when beanie is
  installed.
