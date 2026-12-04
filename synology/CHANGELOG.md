# Changelog

## 3.5.1-0002

- en: Fix the shared-folder list failing to load in the installation and upgrade wizards on DSM versions earlier than 7.2.2
- zh-TW: 修正 DSM 7.2.2 之前版本的安裝與升級精靈無法載入共用資料夾清單的問題
- zh-CN: 修复 DSM 7.2.2 之前版本的安装和升级向导无法加载共享文件夹列表的问题
- ja: DSM 7.2.2 より前のバージョンで、インストールおよびアップグレードウィザードに共有フォルダー一覧が読み込まれない問題を修正
- ko: DSM 7.2.2 이전 버전의 설치 및 업그레이드 마법사에서 공유 폴더 목록을 불러오지 못하는 문제 수정
- de: Fehler behoben, durch den die Liste der freigegebenen Ordner im Installations- und Upgrade-Assistenten unter DSM-Versionen vor 7.2.2 nicht geladen wurde
- fr: Corrige le chargement de la liste des dossiers partagés dans les assistants d’installation et de mise à niveau sur les versions de DSM antérieures à 7.2.2
- es: Corrige un fallo al cargar la lista de carpetas compartidas en los asistentes de instalación y actualización en versiones de DSM anteriores a la 7.2.2
- it: Corregge il mancato caricamento dell’elenco delle cartelle condivise nelle procedure guidate di installazione e aggiornamento nelle versioni di DSM precedenti alla 7.2.2

Rebuilt with CLI 0.54.20 for Paperless-ngx 3.5.1. On DSM before 7.2.2,
Package Center could skip loading the legacy shared-folder list when another
wizard step followed the folder picker. The picker now uses the activation
hook that Package Center runs and distinguishes loading and failed requests
from a successfully loaded empty list.

## 3.5.1-0001

- en: Fix the empty shared-folder list in the install wizard on DSM 7.2.1 and update Paperless-ngx to 3.5.1
- zh-TW: 修正 DSM 7.2.1 安裝精靈中共用資料夾清單空白的問題，並將 Paperless-ngx 更新至 3.5.1
- zh-CN: 修复 DSM 7.2.1 安装向导中共享文件夹列表为空的问题，并将 Paperless-ngx 更新至 3.5.1
- ja: DSM 7.2.1 のインストールウィザードで共有フォルダー一覧が空になる問題を修正し、Paperless-ngx を 3.5.1 に更新
- ko: DSM 7.2.1 설치 마법사에서 공유 폴더 목록이 비어 있는 문제를 수정하고 Paperless-ngx를 3.5.1로 업데이트
- de: Leere Liste der freigegebenen Ordner im Installationsassistenten unter DSM 7.2.1 beheben und Paperless-ngx auf 3.5.1 aktualisieren
- fr: Corriger la liste vide des dossiers partagés dans l’assistant d’installation sous DSM 7.2.1 et mettre à jour Paperless-ngx vers 3.5.1
- es: Corregir la lista vacía de carpetas compartidas en el asistente de instalación en DSM 7.2.1 y actualizar Paperless-ngx a 3.5.1
- it: Correggere l’elenco vuoto delle cartelle condivise nella procedura guidata di installazione su DSM 7.2.1 e aggiornare Paperless-ngx alla 3.5.1

Rebuilt with CLI 0.54.17 and upstream Paperless-ngx 3.5.1 (official image
pinned by multi-platform index digest). On DSM before 7.2.2 the install wizard
uses a legacy shared-folder list; with CLI 0.53.16 its rows were blank, so no
shared folder could be selected and the wizard could not finish. CLI 0.54.17
shows the folder names, and explains an empty or failed list. DSM 7.2.2 and
later use the native folder chooser and were not affected.

Upstream 3.5.1 fixes AI chat streaming under ASGI, keeps the bulk-edit selection
after queuing, and skips audit actors when the audit log is disabled. Routes and
URLs are unchanged, so the 25 selected ctl operations and their coverage
decisions are unchanged. PostgreSQL, Redis, SDK/App 0.53.25 and the DSM sign-in,
storage and privilege policy are unchanged.

## 3.5.0-0001

- en: Update Paperless-ngx to 3.5.0 with manual workflow triggers, Markdown notes and background bulk edits
- zh-TW: Paperless-ngx 更新至 3.5.0，新增手動觸發工作流程、Markdown 備註與背景批次編輯
- zh-CN: Paperless-ngx 更新至 3.5.0，新增手动触发工作流、Markdown 备注与后台批量编辑
- ja: Paperless-ngx を 3.5.0 に更新し、ワークフローの手動実行、Markdown メモ、バックグラウンド一括編集に対応
- ko: Paperless-ngx 3.5.0으로 업데이트하여 워크플로 수동 실행, Markdown 메모, 백그라운드 일괄 편집 지원
- de: Paperless-ngx auf 3.5.0 aktualisieren mit manuell auslösbaren Workflows, Markdown-Notizen und Massenbearbeitung im Hintergrund
- fr: Mettre à jour Paperless-ngx vers 3.5.0 avec déclenchement manuel des workflows, notes Markdown et modifications groupées en arrière-plan
- es: Actualizar Paperless-ngx a 3.5.0 con activación manual de flujos de trabajo, notas en Markdown y ediciones masivas en segundo plano
- it: Aggiornare Paperless-ngx alla 3.5.0 con attivazione manuale dei flussi di lavoro, note in Markdown e modifiche di massa in background

Upgrades the official Paperless-ngx image from 3.4.0 to 3.5.0 (pinned by
multi-platform index digest). Upstream 3.5.0 adds manual workflow triggers,
Markdown rendering for document notes, background (async) bulk edits and
automatic session cleanup, plus many fixes. PostgreSQL, Redis, CLI 0.53.16,
SDK/App 0.53.25 and the DSM sign-in, storage and privilege policy are unchanged.
The package does not set `PAPERLESS_URL` or `PAPERLESS_ALLOWED_HOSTS`, so the
upstream 3.5.0 allowed-hosts change keeps its previous default.

The personal-token ctl inventory was re-reviewed against the 3.5.0 source: every
router, explicit URL, decorated action and UI route still has a coverage
decision and the 25 selected operations are unchanged.

Validation: package unit/contract tests, check, build and inspect, plus privacy
scans. Browser, container-runtime and device acceptance tests were not run.

## 3.4.0-0013

- en: Improve installation reliability in Package Center
- zh-TW: 提升在套件中心安裝的穩定性
- zh-CN: 提升在套件中心安装的稳定性
- ja: パッケージセンターでのインストールの安定性を向上
- ko: 패키지 센터에서의 설치 안정성 향상
- de: Zuverlässigkeit der Installation im Paket-Zentrum verbessern
- fr: Améliorer la fiabilité de l’installation dans le Centre de paquets
- es: Mejorar la fiabilidad de la instalación en el Centro de paquetes
- it: Migliorare l’affidabilità dell’installazione nel Centro pacchetti

Rebuilt with CLI 0.53.16. The ingress, gateway and Portal nginx reload is now
declared only for package start and stop: INFO keeps
`startstop_restart_services="nginx.service"` and no longer sets
`instuninst_restart_services`. The install-time reload could collide with DSM
`API.Info` and make Package Center show a `t.indexOf` error after installing.
SDK, App runtime, upstream version and image are unchanged.

## 3.4.0-0012

- Store temporary and runtime files on disk scratch instead of memory tmpfs
- Use published CLI 0.52.16 and SDK/App 0.53.25 (executor 0.53.6)
- Keep all services running as the package account with unchanged privileges

## 3.4.0-0011

- Select an existing NAS folder at any depth for the read/write document consumption mount
- Add regression coverage for legacy share-root upgrades and retained subfolders
- Use published CLI 0.52.15 and SDK/App 0.53.23 with the native chooser and older DSM fallback
- Keep all services running as the package account with unchanged privileges

## 3.4.0-0010

- Add 25 personal-token commands for documents, classification, notes and import tasks
- Complete bounded multipart upload and original download with byte count and SHA-256 receipts
- Preserve native task UUIDs and require explicit confirmation for writes
- Pin published CLI 0.52.5, templates 0.41.3 and SDK/App 0.53.4
- Narrow native-auth exceptions while retaining OIDC and app-privilege entry
- Keep the official 3.4.0 images and upstream source unchanged
