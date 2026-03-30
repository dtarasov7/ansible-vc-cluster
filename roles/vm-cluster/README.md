# Роль `vm-cluster`

Роль устанавливает и настраивает кластер VictoriaMetrics из компонентов `vminsert`, `vmselect` и `vmstorage`. Все компоненты запускаются как отдельные сервисы под управлением `systemd`, ведут логирование в файлы и обслуживаются через `logrotate`.

## Особенности роли

- Поддерживается Ansible `2.11` и `2.12`.
- Все переменные роли начинаются с префикса `vm_cluster_`.
- Для каждого логического этапа есть отдельный файл в каталоге `tasks` и отдельный тег.
- Есть файл `clean.yaml` с тегом `never`, который удаляет все установленные ролью артефакты и завершает play через `meta: end_play`.
- Для логов настроена ротация: ежедневно, хранение `7` архивов, порог `1G`, сжатие `xz`, архивы складываются в подкаталог `archive`.
- В состав роли входит `molecule`-сценарий на `3` узла с проверкой штатной работы и отказа одного узла.

## Переменные роли

| Переменная | Значение по умолчанию | Описание |
| --- | --- | --- |
| `vm_cluster_version` | `v1.102.1` | Версия VictoriaMetrics cluster. |
| `vm_cluster_arch` | `amd64` | Архитектура загружаемого архива. |
| `vm_cluster_user` | `vm_cluster` | Системный пользователь сервисов. |
| `vm_cluster_group` | `vm_cluster` | Системная группа сервисов. |
| `vm_cluster_binary_dir` | `/usr/local/bin` | Каталог установки бинарных файлов. |
| `vm_cluster_install_dir` | `/opt/vm-cluster` | Каталог хранения скачанного архива и распакованной версии. |
| `vm_cluster_data_dir` | `/var/lib/vm-cluster` | Корневой каталог данных. |
| `vm_cluster_config_dir` | `/etc/vm-cluster` | Каталог environment-файлов сервисов. |
| `vm_cluster_log_dir` | `/var/log/vm-cluster` | Каталог логов. |
| `vm_cluster_log_archive_dir` | `{{ vm_cluster_log_dir }}/archive` | Каталог архивов после ротации. |
| `vm_cluster_download_url` | GitHub release URL | URL архива VictoriaMetrics cluster. |
| `vm_cluster_validate_certs` | `true` | Проверять TLS-сертификат при скачивании архива. |
| `vm_cluster_retention_period` | `1` | Значение `-retentionPeriod` для `vmstorage`. |
| `vm_cluster_replication_factor` | `2` | Фактор репликации для `vminsert`. |
| `vm_cluster_http_listen_address_vminsert` | `:8480` | HTTP-адрес `vminsert`. |
| `vm_cluster_http_listen_address_vmselect` | `:8481` | HTTP-адрес `vmselect`. |
| `vm_cluster_http_listen_address_vmstorage` | `:8482` | HTTP-адрес `vmstorage`. |
| `vm_cluster_vminsert_listen_address` | `:8400` | Порт приема данных `vmstorage` от `vminsert`. |
| `vm_cluster_vmselect_listen_address` | `:8401` | Порт запросов `vmstorage` от `vmselect`. |
| `vm_cluster_cache_data_path` | `{{ vm_cluster_data_dir }}/vmselect-cache` | Каталог кэша `vmselect`. |
| `vm_cluster_storage_data_path` | `{{ vm_cluster_data_dir }}/vmstorage-data` | Каталог данных `vmstorage`. |
| `vm_cluster_cluster_hosts` | `{{ ansible_play_hosts_all }}` | Список узлов кластера для генерации `-storageNode`. |
| `vm_cluster_enable_tls` | `false` | Включить TLS-флаги для сервисов. |
| `vm_cluster_tls_cert_file` | `""` | Путь к TLS-сертификату. |
| `vm_cluster_tls_key_file` | `""` | Путь к TLS-ключу. |
| `vm_cluster_extra_flags_common` | `[]` | Дополнительные флаги для всех компонентов. |
| `vm_cluster_extra_flags_vminsert` | `[]` | Дополнительные флаги только для `vminsert`. |
| `vm_cluster_extra_flags_vmselect` | `[]` | Дополнительные флаги только для `vmselect`. |
| `vm_cluster_extra_flags_vmstorage` | `[]` | Дополнительные флаги только для `vmstorage`. |
| `vm_cluster_systemd_limit_nofile` | `262144` | Значение `LimitNOFILE` для unit-файлов. |
| `vm_cluster_service_restart_sec` | `5` | Задержка перезапуска сервиса после сбоя. |

## Теги

- `pre-req` - предварительные проверки и базовые пакеты.
- `user` - пользователь, группа и каталоги.
- `install` - загрузка и установка бинарных файлов.
- `ssl` - проверки и параметры TLS.
- `config` - environment-файлы, `systemd`, `logrotate`, запуск сервисов.
- `clean` - удаление роли и всех ее артефактов, тег работает только вместе с `never`.

Пример запуска только этапа установки:

```bash
ansible-playbook playbook.yml --tags install
```

Пример очистки:

```bash
ansible-playbook playbook.yml --tags clean
```

## Пример inventory

```ini
[vm_cluster]
vm-node-1 ansible_host=192.168.10.11
vm-node-2 ansible_host=192.168.10.12
vm-node-3 ansible_host=192.168.10.13

[vm_cluster:vars]
ansible_user=ansible
vm_cluster_cluster_hosts=['vm-node-1','vm-node-2','vm-node-3']
vm_cluster_version=v1.102.1
vm_cluster_replication_factor=2
vm_cluster_retention_period=7
```

## Пример playbook

```yaml
---
- name: Установить кластер VictoriaMetrics
  hosts: vm_cluster
  become: true
  roles:
    - role: vm-cluster
```

## Molecule

Сценарий `molecule/default` использует готовый Docker-образ `redos:7.3.6` напрямую, без локальной сборки, устанавливает роль и проверяет:

- что все три сервиса запущены на всех узлах;
- что метрики успешно записываются через `vminsert`;
- что метрики читаются через `vmselect`;
- что после остановки всех сервисов на одном узле кластер на оставшихся двух узлах продолжает принимать и отдавать данные.
