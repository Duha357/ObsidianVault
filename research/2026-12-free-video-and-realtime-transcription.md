---
status: active
question: Какие бесплатные инструменты с удобным GUI на Windows заменяют pyTranscriber для транскрибации видео/аудио на русском языке (с англицизмами, таймкодами и спикерами) и позволяют записывать и транскрибировать звук с ПК в реальном времени вместо OBS?
kind: web
mode: standard
created: 2026-12-26
updated: 2026-12-26
---

## Содержание

- [[#Выводы]]
- [[#Спорное]]
- [[#Пробелы]]
- [[#Практические выводы]]
	- [[#Сценарий 1: Видео из OBS в текст с таймкодами и спикерами]]
	- [[#Сценарий 2: Запись и транскрибация звука с ПК вместо видео в OBS]]
	- [[#Сценарий 3: Бесплатный облачный резерв]]
	- [[#Чего избегать]]
- [[#Противоречия]]
- [[#Источники]]
- [[#Реестр искажений]]
- [[#Ограничения]]
- [[#Актуальность]]
- [[#Журнал сессий]]

---

## Выводы

- `raryelcostasouza/pyTranscriber` получал релизы `v2.0` (7 июля 2025) и `v2.1` (13 июля 2025) с локальным Whisper, но остался хобби-проектом без встроенной диаризации спикеров и без новых релизов во второй половине 2025–2026 годов [high] — `raryelcostasouza/pyTranscriber`.
- На ПК класса NVIDIA GTX 1070 (8 ГБ VRAM, архитектура Pascal `sm_61`, без FP16 Tensor Cores) новые сборки PyTorch под CUDA 12.8/12.9 (`cu128`/`cu129`) исключили поддержку `sm_61`, а `CTranslate2` (`faster-whisper`) блокирует `float16` на картах с Compute Capability ниже 7.0 [high] — `chidiwilliams/buzz` Issue `#1293`, `aTrainTranscription/aTrain`, документация OpenNMT/CTranslate2, политика сборок PyTorch CUDA 12.8+.
- Надёжный бесплатный способ запускать локальный Whisper на GTX 1070 без ручного даунгрейда CUDA — бэкенд `whisper.cpp` через Vulkan либо `CTranslate2` с принудительным `compute_type=int8` (в 8 ГБ VRAM свободно помещаются `large-v3` и `large-v3-turbo`), либо CPU-инференс через `sherpa-onnx` INT8 на Ryzen 7 5800X [high] — `thewh1teagle/vibe`, `chidiwilliams/buzz`, `Purfview/whisper-standalone-win`, `k2-fsa/sherpa-onnx`, тесты OpenNMT/CTranslate2.
- Лучшая полностью бесплатная open-source замена `pyTranscriber` с минимальным порогом установки на Windows — `Vibe` (`v3.4.0`, MIT): нативный установщик, `whisper.cpp` на Vulkan (обходит проблему CUDA на GTX 1070), локальная диаризация NVIDIA Sortformer без токена Hugging Face (ограничение — до 4 спикеров) и встроенная запись микрофона и системного звука [high] — `thewh1teagle/vibe` (релизы и issues), обзоры Flatpark и VideoHelp.
- Для видео с более чем 4 спикерами, сложным русским с англицизмами и тонкой выгрузкой чистого текста с таймкодами и именами спикеров сильнейшая бесплатная связка на Windows — `Subtitle Edit` (`v5.0.0`, GPL-3.0) с движками `Purfview Faster-Whisper-XXL` (`compute_type=int8`, `pyannote`) или `whisper.cpp` Vulkan + Sortformer [high] — `SubtitleEdit/subtitleedit`, `Purfview/whisper-standalone-win`, обсуждения на Reddit и GitHub.
- Из китайской open-source экосистемы для русского языка с готовой сборкой под Windows и встроенной диаризацией выделяется `pyVideoTrans` (GPL-3.0, поддерживает `Faster-Whisper`, `Qwen3-ASR` и диаризацию CAM++/ONNX/pyannote); `VideoCaptioner` и `jianchang512/stt` удобны для видео в текст, но не имеют встроенной диаризации [moderate] — `jianchang512/pyvideotrans`, `WEIFENG2333/VideoCaptioner`, `jianchang512/stt`.
- По качеству открытых моделей для русского языка с англоязычными IT-терминами в 2025–2026 годах лидируют `Qwen3-ASR-1.7B` (Apache 2.0, нативное переключение языков Ru↔En) и полный `Whisper large-v3` (устойчивее `large-v3-turbo` при частых англицизмах), тогда как `Sber GigaAM-v3 e2e` (MIT) опережает Whisper на чистом русском (WER 2,4–4,5% на Golos против 13,9–19,0%) и быстрее на CPU, но требует внешнего VAD для аудио длиннее 20–30 секунд и слабее на шумных созвонах с англицизмами [moderate] — `salute-developers/GigaAM`, `Qwen/Qwen3-ASR-1.7B`, `nvidia/parakeet-tdt-0.6b-v3`, сравнения на Habr, Hugging Face Open ASR Leaderboard.
- Потоковая транскрибация в реальном времени структурно уступает офлайн-пакетной обработке по точности слов (WER), склонности к галлюцинациям на паузах и особенно по точности разделения спикеров (DER) [high] — Google Research, Microsoft `VibeVoice-ASR-Streaming` (2026), Artificial Analysis AA-WER Streaming, Koenecke et al. (ACM FAccT 2024).
- Большинство популярных бесплатных «комбайнов для встреч» имеют скрытые ограничения или пейволлы: `Meetily` закрывает диаризацию в Pro (\$10/мес), `Screenpipe` сменил MIT на коммерческую source-available лицензию с лимитами истории, `Anarlog` (бывший `Hyprnote`) остаётся в бете на Windows, `Windows 11 Live Captions` поддерживает русский, но не сохраняет текст, а российские сервисы (`Яндекс Телемост`, `SaluteJazz`) не дают бесплатной транскрибации [high] — `Zackriya-Solutions/meetily`, `mediar-ai/screenpipe`, `fastrepl/anarlog`, документация Microsoft, тарифы Яндекс 360 / Сбер / MyMeet.ai.
- Перспективная российская open-source альтернатива «всё в одном» с захватом WASAPI loopback + микрофона отдельными дорожками, готовым `.exe` под Windows и `GigaAM v3/v4` + диаризацией (`pyannote` / ONNX / Sortformer) — `dubr1k/GigaAMGUI`, однако проект не имеет независимых внешних обзоров и аудита сборок за пределами собственного репозитория [low] — `dubr1k/GigaAMGUI`.
- Сильнейшая гипотеза по анализу конкурирующих гипотез (ACH) — H1 (связка локального офлайн-GUI для максимального качества видео и записи аудио без видео вместо OBS) с частичным перекрытием H3 (`Vibe` закрывает оба сценария в одном окне при до 4 спикерах); точка хрупкости — стабильность Vulkan-аллокации в `Vibe` на конкретной GTX 1070 (issues `#738`, `#803`).

[[#Содержание|↑ Назад]]

---

## Спорное

- `GigaAM-v3` против `Whisper large-v3-turbo` на реальных русских записях — на чистых корпусах (Golos, аудиокниги) `GigaAM-v3` кратно лучше по WER, но в независимых производственных тестах на Habr (2026) на шумных созвонах с перекрытием речи и англицизмами `Whisper large-v3` / `large-v3-turbo` часто не уступает или превосходит его.
- `Whisper large-v3` против `Whisper large-v3-turbo` для русского с IT-терминами — `turbo` в 4–8 раз быстрее и требует 1,5–2,5 ГБ VRAM, но урезанный 4-слойный декодер (против 32 слоёв у `large-v3`) чаще транслитерирует английские слова кириллицей.
- Статус лицензии `Purfview Faster-Whisper-XXL` — сторонние блоги ошибочно называют его полностью open-source, хотя в обсуждениях репозитория подтверждено: публичные бинарники бесплатны, но исходники XXL-сборки закрыты, версия Pro доступна только донаторам, а диаризация `reverb_v1/v2` — только для некоммерческого использования.
- `Vibe` при экспорте в `.txt` — по ранним отзывам обычный `.txt` опускал таймкоды и метки спикеров (в отличие от `.srt`/`.vtt`/`.json`/`.docx`), поэтому в свежей `v3.4.0` формат `.txt` стоит проверить на коротком файле и при необходимости выгружать `.srt` или `.docx`.

[[#Содержание|↑ Назад]]

---

## Пробелы

- Нет независимых полевых тестов стабильности `dubr1k/GigaAMGUI` (версия `GigaAMGUI-Rust-Liquid-windows-x64-setup.exe`) на Windows с GTX 1070 и аудита его бинарных релизов.
- Не проверено вживую, использует ли сборка `aTrain` из Microsoft Store совместимый с Pascal `sm_61` бинарник CUDA или автоматически откатывается на CPU (Ryzen 7 5800X).
- Нет единого открытого бенчмарка именно по русско-английскому переключению языков (IT-доклады и созвоны) с прямым сравнением `Qwen3-ASR-1.7B`, `Whisper large-v3`, `GigaAM-v3 e2e` и `Parakeet TDT 0.6B v3` на одном датасете.
- Не проверена практическая работа захвата системного звука в `Vibe v3.4.0` на конкретной аудиоконфигурации Windows пользователя.

[[#Содержание|↑ Назад]]

---

## Практические выводы

##### Сценарий 1: Видео из OBS в текст с таймкодами и спикерами

1. **Основной вариант «поставил и работает» — `Vibe` (`v3.4.0`, MIT):**
	- Скачать Windows-установщик с `https://github.com/thewh1teagle/vibe/releases` (или `winget`).
	- Использовать модель `large-v3` (квантизация `Q8_0`/`Q5_K` или полная в `whisper.cpp` Vulkan — поместится в 8 ГБ VRAM GTX 1070) либо `large-v3-turbo` для скорости.
	- Включить локальную диаризацию (NVIDIA Sortformer, токен Hugging Face не нужен; лимит — до 4 спикеров).
	- Выгружать результат в `.srt`/`.vtt`/`.docx` (или проверить `.txt` в `v3.4.0`), чтобы сохранить таймкоды и спикеров.
	- При ошибке `failed to allocate Vulkan0 buffer` (issues `#738`, `#803`) переключиться на модель `large-v3-turbo` / квантизированную `Q5_K` или на CPU (Ryzen 7 5800X); при ошибке кэша ONNX удалить `.onnx` в `AppData\Local\github.com.thewh1teagle.vibe\`.
2. **Вариант для максимальной точности, >4 спикеров и чистого текста с таймкодами — `Subtitle Edit` (`v5.0.0`, GPL-3.0):**
	- Установить с `https://github.com/SubtitleEdit/subtitleedit/releases` (установщик или portable).
	- Внутри приложения загрузить движок `Purfview Faster-Whisper-XXL` (`r245.4`, обязательно указать `compute_type=int8` для GTX 1070, **не** `float16`!) либо `whisper.cpp` Vulkan.
	- Для диаризации >4 спикеров использовать `--diarize pyannote_v3.1` / `pyannote_v3.0` (либо встроенный *Detect speakers* на Sortformer до 4 спикеров).
	- Включить VAD-фильтр (защита от галлюцинаций Whisper на тишине и музыке).
	- Экспортировать в текст через `File -> Export -> Plain text...` с включением таймкодов и меток спикеров.
3. **Запасные бесплатные GUI-альтернативы:**
	- **`Buzz` (`v1.4.5`, MIT)** — только с бэкендом **`whisper.cpp` Vulkan** (не ставить CUDA-пакет Buzz на GTX 1070 из-за Issue `#1293`).
	- **`aTrain` (AGPL-3.0, Microsoft Store)** — установка в 1 клик, встроенный `pyannote`, ориентирован на интервью; на GTX 1070 вероятна работа на CPU (Ryzen 7 5800X справится).
	- **`pyVideoTrans` (GPL-3.0)** — если нужно попробовать `Qwen3-ASR` (сильнейшее переключение Ru↔En) + локальную диаризацию CAM++/ONNX в готовом Windows-пакете.
	- **`PotPlayer`** (бесплатный плеер со встроенным `Faster-Whisper-XXL`) — если нужно просто быстро открыть видео и сохранить `.srt` без диаризации.

[[#Содержание|↑ Назад]]

---

##### Сценарий 2: Запись и транскрибация звука с ПК вместо видео в OBS

1. **Самый надёжный способ получить качественный текст без записи тяжёлого видео — писать только звук (или 2 раздельные дорожки) и прогонять офлайн:**
	- В уже установленном **OBS Studio** убрать видеоисточник (или включить *Settings -> Output -> Advanced -> Recording -> Custom Output (FFmpeg)*, контейнер `mp3`/`wav`, *Disable Video*) — размер файлов упадёт в десятки раз.
	- Для созвонов 1-на-1 ещё эффективнее писать в OBS стандартный `mkv` с пустой сценой (без видеоисточника), но разнести звук на **2 дорожки** (Дорожка 1 = микрофон, Дорожка 2 = системный звук): транскрибация двух чистых дорожек даёт идеальное разделение «Я / Собеседник» без ошибок нейросетевой диаризации.
2. **Если нужен один бесплатный GUI для записи системного звука + микрофона и транскрибации:**
	- **`Vibe`** — позволяет записать микрофон/системный звук на Windows и сразу расшифровать офлайн (проверить маршрутизацию аудиоустройства в Windows).
	- **`dubr1k/GigaAMGUI`** — умеет захватывать Windows WASAPI loopback + микрофон отдельными дорожками и расшифровывать через `GigaAM-v3/v4` с диаризацией; ставить с оглядкой на низкую зрелость и отсутствие независимого аудита.
3. **Если нужны именно живые субтитры/текст прямо во время записи в OBS:**
	- Бесплатный open-source плагин **`OBS LocalVocal`** (`royshil/obs-localvocal`, `whisper.cpp` Vulkan): вешается аудиофильтром на микрофон и/или Desktop Audio, сохраняет `.txt`/`.srt`, поддерживает русский (брать модель не ниже `small`/`medium`). Качество будет ниже офлайн-прогона.
	- **Windows 11 Live Captions** (`Win+Ctrl+L`) поддерживает русский офлайн, но **не сохраняет текст** (только чтение с экрана).

[[#Содержание|↑ Назад]]

---

##### Сценарий 3: Бесплатный облачный резерв

- **Kaggle (бесплатно 30 часов GPU T4 x2 в неделю):** лучший резерв для длинных записей (2–4 часа) и тяжелой связки `WhisperX` + `pyannote/speaker-diarization-community-1` или `GigaAM-v3` + `pyannote`. Требует подтверждения телефона; загружать аудио строго как Private Dataset.
- **Google Colab (бесплатный T4):** подходит для разовых запусков `WhisperX`, но рвёт сессию при простое 30–90 минут и ограничивает частые запуски.
- **MyMeet.ai (российский облачный сервис):** даёт 100–180 бесплатных минут в месяц с хорошей русской диаризацией (серверы РФ, 152-ФЗ), но блокирует доступ к записям через 30 дней и удаляет через 120 дней — обязательно сразу скачивать текст.
- **Groq API (бесплатный тир `whisper-large-v3-turbo`):** быстрый (до ~8 часов аудио/сутки), но **заблокирован с российских IP и публичных VPN**, ограничен 25 МБ / 30 мин на запрос и не имеет диаризации.

[[#Содержание|↑ Назад]]

---

##### Чего избегать

- **Не:**
	- Ставить PyTorch `cu128`/`cu129` или CUDA-пакет `Buzz` на GTX 1070 — упадёт с `sm_61 is not compatible` / `no kernel image`.
	- Запускать `faster-whisper` на GTX 1070 с `compute_type=float16` — упадёт с `ValueError` (нужен `int8` или `float32`).
	- Использовать для русского языка `SenseVoiceSmall`, `FunClip` и `Distil-Whisper` — русский не поддерживается.
	- Использовать `T-Tech T-one` для широкополосных видео и IT-терминов — модель узко заточена под телефонию 8 кГц без пунктуации.
	- Использовать `CapsWriter-Offline` со стандартным движком `Paraformer` — он только для китайского (для русского нужно вручную переключать на `Qwen3-ASR` или Whisper).
	- Рассчитывать на бесплатную диаризацию в `Meetily` (платный Pro), бесплатную транскрибацию в `Яндекс Телемост` / `SaluteJazz` (платные бизнес-тарифы), `Jianying`/`CapCut` (пейволл), `Screenpipe` (урезанный бесплатный тир и высокая нагрузка на ПК) или заброшенные `Const-me/Whisper` (2023) и `SevaSk/ecoute` (платный OpenAI API).
	- Полагаться на чистый `Whisper` без VAD на видео с музыкой и длинными паузами — риск зацикленных галлюцинаций.

[[#Содержание|↑ Назад]]

---

## Противоречия

| Тезис А | Источник А | Тезис Б | Источник Б | Характер | Как разрешается |
|---|---|---|---|---|---|
| `GigaAM-v3` кратно превосходит `Whisper large-v3` на русском языке (WER 2,4–4,5% против 13,9–19,0%). | SberDevices (`salute-developers/GigaAM`, Habr, ноябрь 2025). | На шумных реальных созвонах с перекрытием речи и англицизмами `Whisper large-v3-turbo` не уступает или побеждает `GigaAM`. | Независимые тесты практиков на Habr (2026). | Наука/бенчмарк против практики. | Оба тезиса верны в своих условиях: `GigaAM-v3` лучше на чистой русской речи, а `Whisper large-v3` и `Qwen3-ASR` надёжнее при шуме и частых англоязычных IT-терминах. |
| `Purfview Faster-Whisper-XXL` — бесплатный open-source инструмент. | Сторонние обзоры (`whipscribe.com`). | Публичные бинарники бесплатны, но исходники XXL-сборки закрыты, а XXL Pro доступен только донаторам. | Обсуждения `Purfview/whisper-standalone-win` на GitHub (2025–2026). | Вторичный обзор против первоисточника. | Приоритет у первоисточника: движок классифицируется как бесплатный closed-source freeware, а не чистый OSS. |
| `Buzz` поддерживает CUDA-ускорение на NVIDIA из коробки. | Документация `chidiwilliams/buzz` (`v1.4.x`). | Сборка Buzz на PyTorch `cu128`/`cu129` не работает на GTX 10-й серии (`sm_61`). | `chidiwilliams/buzz` Issue `#1293` (2025–2026). | Разные поколения железа. | На GTX 1070 использовать `Buzz` только через бэкенд `whisper.cpp` Vulkan либо даунгрейдить PyTorch до `cu124`. |
| Реалтайм-транскрибация удобнее пакетной обработки видео. | Описания `obs-localvocal`, `WhisperLiveKit`, `Meetily`. | Потоковые модели структурно имеют худшие WER и DER и сильнее галлюцинируют на паузах. | Google Research, Microsoft `VibeVoice-ASR-Streaming` (2026), Artificial Analysis. | Удобство против точности. | Для итогового качественного текста писать аудио (или 2 дорожки) и расшифровывать офлайн; реалтайм использовать только если нужен текст прямо в момент события. |

[[#Содержание|↑ Назад]]

---

## Источники

| Источник | Класс | Роль | Дата | Вес | SIFT |
|---|---|---|---|---|---|
| [`raryelcostasouza/pyTranscriber`](https://github.com/raryelcostasouza/pyTranscriber) — релизы `v2.0` / `v2.1` | Первичные артефакты продукта | первичный | 2025-07-13 | 8 | пройдена |
| [`thewh1teagle/vibe`](https://github.com/thewh1teagle/vibe) — релиз `v3.4.0`, issues `#738`, `#803`, `#953` | Первичные артефакты продукта | первичный | 2026-12-01 | 9 | пройдена |
| [`SubtitleEdit/subtitleedit`](https://github.com/SubtitleEdit/subtitleedit) — релизы `4.0.14`, `5.0.0`, PR `#16030` | Первичные артефакты продукта | первичный | 2026-06-22 | 9 | пройдена |
| [`chidiwilliams/buzz`](https://github.com/chidiwilliams/buzz) — релиз `v1.4.5`, Issue `#1293` | Первичные артефакты продукта | первичный | 2026-08-23 | 9 | пройдена |
| [`Purfview/whisper-standalone-win`](https://github.com/Purfview/whisper-standalone-win) — `r245.4`, обсуждения лицензии | Первичные артефакты продукта | первичный | 2025-04 | 8 | пройдена |
| [`aTrainTranscription/aTrain`](https://github.com/aTrainTranscription/aTrain) — репозиторий и Microsoft Store | Первичные артефакты продукта | первичный | 2025–2026 | 8 | пройдена |
| [`WEIFENG2333/VideoCaptioner`](https://github.com/WEIFENG2333/VideoCaptioner) — релизы, issues `#908`, `#1123` | Первичные артефакты продукта | первичный | 2025–2026 | 8 | пройдена |
| [`jianchang512/pyvideotrans`](https://github.com/jianchang512/pyvideotrans) и [`jianchang512/stt`](https://github.com/jianchang512/stt) | Первичные артефакты продукта | первичный | 2025–2026 | 8 | пройдена |
| [`HaujetZhao/CapsWriter-Offline`](https://github.com/HaujetZhao/CapsWriter-Offline) — `docs/识别语言如何配置.md` | Первичные артефакты продукта | первичный | 2025–2026 | 8 | пройдена |
| [`k2-fsa/sherpa-onnx`](https://github.com/k2-fsa/sherpa-onnx) — документация диаризации и INT8 CPU-бенчмарки | Первичные артефакты продукта | первичный | 2025–2026 | 9 | пройдена |
| [`FunAudioLLM/SenseVoice`](https://github.com/FunAudioLLM/SenseVoice) и [`modelscope/FunClip`](https://github.com/modelscope/FunClip) | Первичные артефакты продукта | первичный | 2024–2026 | 8 | пройдена |
| [`salute-developers/GigaAM`](https://github.com/salute-developers/GigaAM) и [Habr SberDevices (статья 973160)](https://habr.com/ru/companies/sberdevices/articles/973160/) | Официальные / Первичные | первичный | 2025-11 | 8 | пройдена |
| [`nvidia/parakeet-tdt-0.6b-v3`](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) и [`nvidia/canary-1b-v2`](https://huggingface.co/nvidia/canary-1b-v2) | Научные / Модели HF | первичный | 2025-08-14 | 9 | пройдена |
| [`Qwen/Qwen3-ASR-1.7B`](https://huggingface.co/Qwen/Qwen3-ASR-1.7B) — релиз и HF Open ASR Leaderboard | Научные / Модели HF | первичный | 2026-01-29 | 9 | пройдена |
| [`t-tech/T-one`](https://huggingface.co/t-tech/T-one) и [Habr T-Bank (статья 890472)](https://habr.com/ru/companies/tbank/articles/890472/) | Официальные / Первичные | первичный | 2025 | 8 | пройдена |
| [`pyannote/speaker-diarization-community-1`](https://huggingface.co/pyannote/speaker-diarization-community-1) и [`3.1`](https://huggingface.co/pyannote/speaker-diarization-3.1) | Научные / Модели HF | первичный | 2025-09 | 9 | пройдена |
| Koenecke et al., *Careless Whisper: Speech-to-Text Hallucination Harms* ([arXiv:2402.08021](https://arxiv.org/abs/2402.08021), ACM FAccT) | Научные | первичный | 2024 | 9 | пройдена |
| Google Research, Microsoft `VibeVoice-ASR-Streaming` (OpenReview) и [Artificial Analysis](https://artificialanalysis.ai) (Streaming vs Offline WER/DER) | Научные / Бенчмарки | первичный, агрегатор | 2024–2026 | 9 | пройдена |
| [`dubr1k/GigaAMGUI`](https://github.com/dubr1k/GigaAMGUI) — релизы Windows `.exe` и README | Первичные артефакты продукта | первичный | 2025–2026 | 5 | частично |
| [`royshil/obs-localvocal`](https://github.com/royshil/obs-localvocal/releases) — релизы `v0.4.x`–`v0.5.x` и форум OBS | Первичные артефакты продукта | первичный | 2025–2026 | 8 | пройдена |
| [`Zackriya-Solutions/meetily`](https://github.com/Zackriya-Solutions/meetily/releases) и [`meetily.ai`](https://meetily.ai) | Первичные артефакты продукта | первичный | 2025–2026 | 8 | пройдена |
| [`fastrepl/anarlog`](https://github.com/fastrepl/anarlog/releases) (бывш. `hyprnote`) | Первичные артефакты продукта | первичный | 2025–2026 | 8 | пройдена |
| [`mediar-ai/screenpipe`](https://github.com/mediar-ai/screenpipe) + трекеры лицензий/цен | Первичные / Агрегаторы | первичный, агрегатор | 2025–2026 | 7 | пройдена |
| [`QuentinFuxa/WhisperLiveKit`](https://github.com/QuentinFuxa/WhisperLiveKit), [`SevaSk/ecoute`](https://github.com/SevaSk/ecoute), [`cjpais/Handy`](https://github.com/cjpais/Handy), [`Const-me/Whisper`](https://github.com/Const-me/Whisper) | Первичные артефакты продукта | первичный | 2023–2026 | 8 | пройдена |
| Документация OpenNMT/CTranslate2, PyTorch CUDA 12.8+, Microsoft Live Captions, OBS Studio, [`console.groq.com`](https://console.groq.com), Kaggle/Colab | Официальные и нормативные | первичный | 2025–2026 | 9 | пройдена |
| Тарифы и отзывы: [`mymeet.ai`](https://mymeet.ai), [`any2text.ru`](https://any2text.ru), [`transcribator.com`](https://transcribator.com), Яндекс Телемост, SaluteJazz, MemoAI, Bcut, Jianying | Официальные / Сообщества | первичный, сообщество | 2025–2026 | 7 | пройдена |
| Обсуждения практиков на Habr, Reddit, SMZDM и трекерах `faster-whisper` (Silero VAD, Pascal `sm_61`, сравнение GigaAM и Whisper) | Кейсы / Сообщества | сообщество | 2025–2026 | 6 | пройдена |

[[#Содержание|↑ Назад]]

---

## Реестр искажений

| Искажение | Статус | Комментарий |
|---|---|---|
| Подтверждения (confirmation) | проверено | Отдельно проверены сбои рекомендованных решений (Vulkan OOM и лимит 4 спикеров в `Vibe`, закрытость исходников `Purfview XXL`, баги `Silero VAD`). |
| Авторитета (authority) | проверено | Бенчмарки SberDevices по `GigaAM` и документация `Buzz` сопоставлены с независимыми тестами на Habr и issues пользователей. |
| Свежести (recency) | проверено | Включены как новинки 2026 (`Qwen3-ASR`, `Vibe v3.4.0`, `Subtitle Edit 5.0`), так и зрелые проекты (`Subtitle Edit 4.x`, `Whisper large-v3`, `OBS` multi-track). |
| Доступности (availability) | проверено | Проверены менее заметные инструменты вне англоязычного мейнстрима (`pyVideoTrans`, `VideoCaptioner`, `sherpa-onnx`, `GigaAMGUI`, `aTrain`). |
| Выжившего (survivorship) | проверено | Включены провалы, заброшенные проекты и смены монетизации (`Const-me/Whisper`, `ecoute`, `Meetily`, `Screenpipe`, `Jianying`, `SenseVoice`, `Distil-Whisper`). |
| Монокультура источников | проверено | Объединены 5+ классов: первичные репозитории и issues, рецензируемые научные работы (ACM FAccT), бенчмарки HF/OpenReview, официальная документация, сообщества и обзоры. |
| Англо-центризм | проверено | Поиск проведён на английском, русском и упрощённом китайском языках. |
| Удовлетворительного минимума (satisficing) | проверено | Выполнены оппозиционные запросы, проверка железа GTX 1070 (`sm_61`) и точечная допроверка установщиков `GigaAMGUI` и `Vibe`. |

[[#Содержание|↑ Назад]]

---

## Ограничения

- Языки поиска: английский, русский, китайский (упрощённый).
- Негативные кейсы: найдены (более 10 верифицированных кейсов: падение CUDA `sm_61` в `Buzz #1293`, Vulkan OOM в `Vibe #738/#803`, галлюцинации Whisper по ACM FAccT 2024, сбои `Silero VAD`, закрытые исходники `Purfview XXL`, пейволлы `Meetily`/`Screenpipe`/`Jianying`/российских ВКС, отсутствие русского в `SenseVoice`/`FunClip`/`Distil-Whisper`, блокировка Groq API в РФ).
- Ориентир по железу: Windows 10/11, ПК класса NVIDIA GTX 1070 (8 ГБ VRAM, Pascal `sm_61`), AMD Ryzen 7 5800X, 16 ГБ ОЗУ; приоритет — бесплатность и простая установка.
- Ограничение среды поиска: инструмент `search_web` возвращает сводки и редирект-ссылки; точные даты последних коммитов без тегов релизов и полевая работа бинарников на конкретном ПК не тестировались запуском.

[[#Содержание|↑ Назад]]

---

## Актуальность

- Дата последнего запроса: 2026-12-26.

[[#Содержание|↑ Назад]]

---

## Журнал сессий

- 2026-12-26 — калибровка задачи (вид: `web`, режим: `standard`), фиксация предпосылок и конкурирующих гипотез (H1 связка GUI для видео + отдельный рекордер-транскрибатор; H2 облако Colab/Kaggle или RU-спецмодели; H3 единый GUI-комбайн; H0 отсутствие простого бесплатного решения) — создан файл исследования.
- 2026-12-26 — проведён сбор и верификация по EN/RU/ZH источникам (78+ запросов через 3 субагента и 5 контрольных запросов), выявлена критическая несовместимость PyTorch `cu128`/`cu129` с GTX 1070 (`sm_61`), выполнены ACH, разбор противоречий, реестр искажений и premortem — заполнены все разделы записки, насыщение достигнуто, готово к переводу в `status: concluded` по решению пользователя.

[[#Содержание|↑ Назад]]
