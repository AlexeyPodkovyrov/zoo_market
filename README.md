# Интернет-магазин «Зоология»

## Содержание

0. [Интерактивные ресурсы](#интерактивные-ресурсы)
1. [О проекте](#о-проекте)
2. [Заказчик](#заказчик)
3. [Цели и задачи](#цели-и-задачи)
4. [Функциональные требования](#функциональные-требования)
5. [Нефункциональные требования](#нефункциональные-требования)
6. [Интеграции](#интеграции)
7. [Дорожная карта](#дорожная-карта)
8. [Бюджет](#бюджет)
9. [Сроки работы](#сроки-работы)
10. [User Stories](#user-stories)
11. [Use Case-диаграмма](#use-case-диаграмма)
12. [BPMN-диаграммы](#bpmn-диаграммы)
13. [Sequence-диаграммы](#sequence-диаграммы)
14. [C4-диаграмма](#c4-диаграмма)
15. [Схема базы данных](#схема-базы-данных)
16. [OpenAPI-спецификация](#openapi-спецификация)
17. [Заключение](#заключение)

---

## Интерактивные ресурсы

[![Use Case (draw.io)](https://img.shields.io/badge/Use%20Case-draw.io-F08705?logo=diagramsdotnet&logoColor=white)](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=zoo_market.drawio&dark=auto#R%3Cmxfile%3E%3Cdiagram%20name%3D%22%D0%A1%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86%D0%B0-1%22%20id%3D%22N_Sl9jU5Or0gPNDPdr_l%22%3E7VzZkps4FP0aP4ZCYn80XjKpylRlpmd9ShFbbTPBlgvLveTrRyAJJCHbYGO3uzudKgICCaxz7qoLA2e0evqYJ5vlr3iOsgG0508DZzyAENquT%2F8rWp5ZCwCuzVoWeTpnbVLDXfoD8QtF6y6doy1vY00E44ykG7VxhtdrNCNKW5Ln%2BFG97B5nc6VhkyyQ8hhFw90syVDjsr%2FTOVmy1hAGdfsvKF0sxZ2BH7Ezq0RczAfeLpM5fpSanMnAGeUYE7a3ehqhrJg9dV6me85WD5ajNWnT4e55S9Aqxrv1PMmfm735gFvyLH779jFdZcmaHsWPy5Sgu00yK049Uqxp25KsMnoE6O6WJDnh4EGHNtynWTbCGc5pwxqXQ2xJjr8j0TiADvurzojphUV3vCZ3%2FEGAOGbDA5ces0d9SLIdf9TB2B5EYbGNxwPaJSxbYq%2Fct0V71QI%2FlAejcstOO9J%2BUG7FcHReR3AwjMt7sFMTaRtL%2B47oSO8xLXrF4lFRTtCTNNEco48IrxAp4LCXEo0iB7J%2BjzXnPJ%2B3CeEKObG4aDn8MOGMX1RD16SgO5wXZo58%2Bb74iPF822SHiT39U4WyYjos%2Fpn44pd%2FBnYY2TCEEi5QgMvYQLen4QK9qImLEPBK6SmwuAdg4Tf7nSquZL2gv0e7m9%2B4WdjpXklGUL5OCCpx2zaYUP3KVuT4c%2FR1lJAkw4smPVTiSMSgQ1BV3YIXGg2G43E48U00AJPInk6NasOsFqaSEpiU%2B0CS%2FolQF%2BU1kF02lPgCJcXQlHXaxc%2FoJMTfcrq3KPakXkb2Se2ncNCzG6wAvkYLqNIiOF8zUPDvUJLPlq8O%2B2q6Qwn7YYn0S%2BPkAOcSQE2TB5zTCX9dULnSjANJ5qAkeZ5kyUPeYpA%2FhpktXRaIYStoZadgLN3au5JQAtAD2D%2FSIMz%2FGcdZ8ttfyM2cX9Jo%2BUGQCs2Fa2vwFTUm4F0%2BQxWBviRNC1%2BMJowuzskSL%2FA6ySZ1a5wXRgYVT2bTo%2FqazxhvOHv%2BQ4Q8c%2BOf7AhWuTVH98kuI5%2BTbyiLk9n3RTmi4BTz1GMzFjnKEpI%2BqL%2F3gMn9glM6ExU2XhRZAg%2BODwRQHYX6LQtEeMdzDWk1w69FOplwTCVZVK1jN3VqFNmJJIuxJKOR8MOvI5dhD3I5%2BfppPct2c6R6TKdLpDLMlaUy2S7L%2FsUBWs%2BHRVRd3G6D1qxlmhYTUY6v0glYnha81e46EyejcyFzr4y8UjaZdUDVUgFwhD%2FYlh0EqqltryLEJfj%2BfovOFX2zwra70%2BP2FPNslz9UPCkP6qkZt8C9M6bA9vwjKFKuFoq2umBTYLrdbwc%2BAAgsXyGKEwQy5q26eJZzsI%2FjAMs52IXusGffd9MgtBwY1X%2Bh8aGrH87UScN4NZ%2FMDSxXGcqDlutdyhJSUo9RRiE2JaReXcpBiTZYGOiU22C%2F8yonnLTYU2o%2FxfQBP2zYviO5CgceE6hOyQrggoN3Axqvek9X7OdWg3i35W2dRqSj%2FtdpRGrjQwEFWf8Ajc4KbURa9Jil1LBVfSlx8uuItqcov1mL2sEqdgl1QsuzYRjZIHBcYKvaHuhZ5F6jHvPMvyK5rHIULJGkZQehor8vljNSTT31gs4XtiIiTWffd5vXhshQzhSNVOVXZvlrXCbcol4JF8c5H5Y6jKQQgB5V34uovKvEkTKNZa6cFDQegPCk8AK6keUpLImAzIcWHbzwUKBwglpWONaneX27HDObsdPY1r%2BLxNUSL4hIvonpt5tQmrDXACs9FHWSkyxd0Nkcz%2Bg49Mc7caFM01mSDfmJVTqfMzzRNv3Bn6CYcS4fdHAvHnhj2pKulyhPyR%2FoieyNrMwpoFY6%2FIiAF1pckS64HxSzgGoo9pIjogJ2h%2FKHdIbewjq8sq4ztUSgAhr1GVBdpDt5jd4JvYaxPhL3erAHY00Vw3CdrpLMgFoD0ptyopRwcyjCzSrdXzm0U9GoJfRdyQfz96%2BKV2dD1SurvOix8Nno9nLLcNqSaw9VM0Y97IbtbKnGC82W4iIdcrs53zMN3YEIVQEJeNog%2FUal8iS%2FIqmVFetYXZJjylPoVb4jCy5TsxP1%2BqsIHDiUYzxP4rweJG4%2F4G9b5CLL11whV8OpV5nb7%2BDcuNDJmfppw2MZCVkT8si9HUfyeWLJwIp6UbO1dKXrp2Lk2zOhl4tlXLcHif6LO%2BTvRph9G1iRWsziONp6YK%2FCXM3w25NjWO%2FU8Yqc540lcZRXZIQbfR0RdPRipf6KydqkhMSrA5LgDWcE5%2FHu%2BWWWV%2BiT5c%2F%2F8P7lwb%2FFQZniKQ%2FHT%2FLJ8TM%2FumChA6%2F4eqm0EGzjHDVfAXmfWEnVVt2Txsf0ddekMaDhkLq04LqHS1KaPYALNQYdqi4Beoys1yW3riaB2uqiCIr7N0Nm0vs%2FSd%2Ba9HLV%2BAmsd6OeeQ%2FtyDLzcO9qSaOHKOJty3tgvN8JvIfaY1yZ99FPo23wtPcu5JxpmE9T6wGVGt%2FIt716%2FWiXs1cDzUtKXdTordPp5RSstDrQWb%2BCRgr0fP0KXQt24l%2BzhxdGhxWh6%2BvlpGqPCxE2eEOEfUmfQEqNd6MsVVQ26Ls6W1%2BtPcpX7fqAF7tdlntt1n1%2Bcq%2FNmwF19ujaxhna0DL7gvt9T71HEF1D0%2F309PphG89hXt0LDMOORGv2CCO7V6Lp3DjykZBlsil2d6us7Dio64FKnL7gbUpSXNQFfcOE4NWgWTBEsJb3xTuSpWs0qj7qYndJBh%2F4sAh7%2FG71D3JlvSctyYz4YN2Su34zueuoud1II8TlXhT2WgF8eyVFUEq3s5R8MwFfvRIBGtl9GcrRGYvfpq%2B0VCkuPkzoay%2B9vJnPgZgp5TYpdZB7b0yTyOXoY65PLqMlxJdoqkXYHgqZymn%2F9dPd%2B8awfI2AfUxqCAZs%2FS86Yf2PrexfA%2FxQJPz6ryZ23jcXhlL5hs2tfk0E2cDInwya7vkoULMAhFVzCK1xFbK4YlGm%2F3IN%2F12Thb%2BLNJUIIhfr2Kq%2BkLyRq8AeOOGlYI%2FeN%2BzNOkz3OpD6fFX3ApC2ednMkFYwD2Y3YH%2FtOYaBKYXQPb%2FfP26Gl3zeZsgu12%2FJ73e60nvywhO7Spjuhd31Kz2sv%2F%2FKQrD6M7rO5H8%3D%3C%2Fdiagram%3E%3C%2Fmxfile%3E)
[![BPMN Advert (StormBPMN)](https://img.shields.io/badge/BPMN%20Advert-StormBPMN-5A6CE0?logo=bpmn&logoColor=white)](https://stormbpmn.com/app/diagram/ad8c7e50-9c09-4e00-a04b-8412a29cdf92?o=7ffd)
[![BPMN Order (StormBPMN)](https://img.shields.io/badge/BPMN%20Order-StormBPMN-5A6CE0?logo=bpmn&logoColor=white)](https://stormbpmn.com/app/diagram/afc2fe6c-3cf6-4505-b4a4-ca8352408bee?o=7ffd)
[![Sequence Donation (PlantUML)](https://img.shields.io/badge/Sequence%20Donation-PlantUML-A94442?logo=plantuml&logoColor=white)](https://www.plantuml.com/plantuml/uml/XLJ1RjD04BtlLwnw9Z_00PKA8N7ZnjbjVQW8IPKuIDmI1oXIAg9KI9neL8aR5yV4gObhL-eNlFaZtewhhB0IqYhMnlFUp9itipdiHq4l6hnhc-0awlRi0UQei9Onxf58Z0o5N1xOe6-F1X_2dZad-kpax3peHCHUCRveoGW9_aYii3VXyR-WvwzVMTmHyPkVM-GeaIYI0NCQHC5nq0-PQuPlzk4NlgFYVu6A-5oc3uLYNnmrAi-OhCIwLXPqtZR2FyaliTJmoq7dr1YLRrlFdC2d5bSomO85XioJIMnnpsCkNzqnjpAICJNVoTWGxbWKIzODAhQmTCx89JdykY9zIADIdbCLbICpX9EbohRH2ZtEi38EOLk-02jF65uZiIZTezh0ntNMkeMzM68KgtqJFNSwaJcWzfeW9JQhzMxXAy_tWEl7s0NnwQDfQdBXXe_IcA0TULZCV5gdaY_kXR7yQpJhDctfh5DfAooz7AzaeipQJwv1xQPyqWu8tZS8JzOzy4RuSN0ZvIDp3jsMocUt1HImEsc-IUfdCTybG4tG4bE6AgKsHtEZTsr4rCBLlKNolux2TZzi-5mYss-sNpfsHzvQBrd95wNYEzqejDtt73e9JsghVo3RZE92frEYqcAx-qsjNcKL9IC_AvaI7tDdfrlykwPmjg-xt1n-mwzzlOUyxOTyy3VjBm00)
[![Sequence Clinic (PlantUML)](https://img.shields.io/badge/Sequence%20Clinic-PlantUML-A94442?logo=plantuml&logoColor=white)](https://www.plantuml.com/plantuml/uml/ZLIzQjjG6DtlKroo-mKwbDHaoL0eTEYi91e2RXfiPUYMsFG7OZ09XNGeJJrtiMMflhLi6V84vtkZdljL4eebo0yoClVydE_S3-yFeg0VNRplcU0u-j2tUxX7ZfMCiCLCXaYHoNZF1WFRlVWOziqvqQV7f-V1MKJiBS_d7Rd237zbgB1tuT5ZqAitXnPh8XPybd3OOAP87fYJ80gEWa58hHjyim-_SOUS_nboufrC7ZB57dHtd7_WEwOMCLA6N25JNSStf_ZNXs-DqSIsyz9dUc5nAzUOK_EIESYoTPgCB9oL4KV9EFj2HeOaSdrASk_8sPAP4-1aA6FhPVXb2wVZUvNK4EmvT2V75qan-L8m59tAPpZYCy-J8I6nEbyXvlkSJqAj72bdeqMAjKmCzModoZ9joiZrqoAQhIhZLqjwdYX2Uoi6MFbBOt5nMLg2N1sv84sFfoflhM36x7MHHl55IYqH6-BrAfpSOFsuyIdpB96Kq6N9bR4nGIzYdjAaqPMn_DEUczPUQ-k13Ck5eyOVab8VHMb5XeFk_mZoYGZjj1cZWbSLrLqOgXYWqjwzasU52dk3i3wiHjZ8XD3ce7KWsUdk3RTa_YbVuJ3tor4R3wuryRsg9yY8MvHR5Fl5u45nKubSqcwnkqxXsOdPvmT_dlu1)

[![C4 (LikeC4)](https://img.shields.io/badge/C4-LikeC4-4A7E96?logo=diagramsdotnet&logoColor=white)](https://playground.likec4.dev/share/xbS6T0huE5/)
[![DataBase (dbdiagram.io)](https://img.shields.io/badge/Database-dbdiagram.io-2F659A?logo=databricks&logoColor=white)](https://dbdiagram.io/e/6b0d30f04af980b2fbc4a0e1/6b0d37d06514799802458561)
[![OpenAPI (Swagger)](https://img.shields.io/badge/OpenAPI-Swagger-76D729?logo=swagger&logoColor=white)](https://jdegre.github.io/editor/?url=https://raw.githubusercontent.com/AlexeyPodkovyrov/zoo_market/main/openapi.yaml)

---

## О проекте

Разработка маркетплейса для сети зоомагазинов **«Зоология»**, включающего:

- продажу кормов и зоотоваров;
- сбор донатов в приюты для животных;
- продажу породистых кошек и собак;
- запись в ветеринарные клиники;
- запись на услуги для животных (стрижка, передержка, выгул).

Проект стартует с **веб-сайта**, затем планируется **мобильное приложение.**

---

## Заказчик

| Параметр | Значение |
|---|---|
| Название сети | «Зоология» |
| Текущий регион | Дальний Восток (5 крупных городов) |
| Количество офлайн-точек | ~20 магазинов (по 4 в каждом городе) |
| Стратегия развития | Выход на Центральную Россию через 2 года |
| Опыт онлайн-продаж | 6 месяцев (соцсети, мессенджеры) |
| Клиентская база | ~1 500 клиентов (Excel) |

---

## Цели и задачи

- Запустить собственный маркетплейс и перевести онлайн-продажи из соцсетей в управляемую платформу.
- Масштабировать бизнес за пределы ДФО.
- Создать экосистему: товары + услуги + ветклиники + благотворительность.
- Построить систему лояльности и персонализированных рекомендаций.

---

## Функциональные требования

### Модуль «Товары»
- Каталог товаров (корма, аксессуары, атрибуты - поводки, игрушки и т. д.).
- Поиск по каталогу с фильтрацией.
- Избранное.
- Корзина и онлайн-оплата (без наличных).
- Получение товара: **самовывоз** или **доставка** (интеграция с курьерской службой).

### Модуль «Донаты»
- Возможность перечислить часть средств в приюты для животных.

### Модуль «Продажа животных»
- Каталог породистых кошек и собак.
- Карточки животных с описанием и условиями.

### Модуль «Ветеринарные клиники»
- Запись на прием в ветклинику.

### Модуль «Услуги для животных»
- Запись на стрижку, передержку, выгул и т. п.

### Модуль «Клиент»
- Идентификация по номеру телефона.
- Система лояльности (скидки, бонусы).
- Персонализированные подборки товаров на основе лайков и истории покупок (рекомендательная система).
- Уведомления: **push** и **email.**

---

## Нефункциональные требования

| Требование | Описание |
|---|---|
| Платформа | Сначала веб-сайт, затем мобильное приложение |
| Оплата | Только онлайн (без наличных) |
| Инфраструктура | Облачные серверы (не собственные) |
| Масштабируемость | Обязательна (учитывая планы выхода в ЦФО) |
| Надежность | Высокая (SLA-ориентированная архитектура) |
| Безопасность | Защита персональных данных клиентов |

---

## Интеграции

- **1С** - по накладным и платежным документам.
- **Курьерская служба** - для доставки заказов.
- **Фонды и приюты** — для передачи информации о пожертвованиях.
- **МИС ветклиник** - для записи на прием.
- **Сервис уведомлений** - push, email.
- **Платежный шлюз** - онлайн-оплата.

---

## Дорожная карта

Реализация всего функционала рассчитана на **2 года.**


| Этап | Срок | Функционал |
|---|---|---|
| **1** | 0–3 мес. | Продажа товаров для животных |
| **2** | 3–6 мес. | Продажа породистых животных, донаты в приюты |
| **3** | 6–12 мес. | Запись в ветеринарную клинику |
| **4** | 12–18 мес. | Услуги для животных (стрижка, передержка, выгул) |
| **5** | 18–24 мес. | Мобильное приложение, масштабирование на ЦФО |

---

## Бюджет

**15–20 млн ₽** на весь проект в течение **двух лет.**

---

## Сроки работы

> Дата начала проекта: **октябрь 2026**  
> Плановое завершение: **октябрь 2028**

---

## User Stories

Пользовательские истории описывают основные потребности пользователей маркетплейса «Зоология» и ценность, которую они получают от реализации соответствующего функционала.

Для каждой истории определены **ценность для пользователя** и **приоритет реализации.**

| № | История | Ценность для пользователя | Приоритет |
|:---:|---|---|:---:|
| 1 | *Как* **покупатель**, *я хочу* **просматривать** каталог зоотоваров, **сохранять** понравившиеся товары в избранное, **оплачивать** заказ онлайн и **выбирать** самовывоз или доставку, *чтобы* удобно **приобретать** необходимые товары для питомца. | Экономия времени, покупки в одном месте и получение заказа удобным способом. | ![Высокий](https://img.shields.io/badge/-Высокий-red) |
| 2 | *Как* **заводчик**, *я хочу* **размещать** объявления о продаже породистых животных и **отслеживать** результаты их модерации, *чтобы* **находить** покупателей и безопасно **предлагать** животных. | Удобный канал поиска покупателей и повышение доверия к объявлениям. | ![Высокий](https://img.shields.io/badge/-Высокий-red) |
| 3 | *Как* **будущий владелец породистого питомца**, *я хочу* **просматривать** объявления проверенных заводчиков с подтвержденными ветпаспортами, *чтобы* **купить** здоровое животное с гарантией происхождения и **не столкнуться** с мошенниками. | Безопасная покупка здорового животного и защита от мошенничества. | ![Высокий](https://img.shields.io/badge/-Высокий-red) |
| 4 | *Как* **покупатель**, *я хочу* **выбирать** приют и **перечислять** ему пожертвования через платформу, *чтобы* **помогать** животным, не покидая сайт. | Простота и доступность благотворительной помощи. | ![Средний](https://img.shields.io/badge/-Средний-orange) |
| 5 | *Как* **владелец животного**, *я хочу* **просматривать** расписание ветеринарных клиник, **записываться** на прием и на услуги для питомца (стрижка, передержка, выгул) онлайн, *чтобы* быстро **получать** ветеринарную помощь и **находить** подходящих специалистов в одном месте. | Экономия времени и удобный доступ к ветеринарным услугам и услугам для животных. | ![Средний](https://img.shields.io/badge/-Средний-orange) |

---

## Use Case-диаграмма

Диаграмма описывает основные сценарии взаимодействия **Покупателя** и **Заводчика** с системой, а также интеграцию с внешними системами: **Банком**, **Курьерской службой**, **Фондом**, **Специалистом** и **МИС Ветклиники.**

[Интерактивная диаграмма в draw.io](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=zoo_market.drawio&dark=auto#R%3Cmxfile%3E%3Cdiagram%20name%3D%22%D0%A1%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86%D0%B0-1%22%20id%3D%22N_Sl9jU5Or0gPNDPdr_l%22%3E7VzZkps4FP0aP4ZCYn80XjKpylRlpmd9ShFbbTPBlgvLveTrRyAJJCHbYGO3uzudKgICCaxz7qoLA2e0evqYJ5vlr3iOsgG0508DZzyAENquT%2F8rWp5ZCwCuzVoWeTpnbVLDXfoD8QtF6y6doy1vY00E44ykG7VxhtdrNCNKW5Ln%2BFG97B5nc6VhkyyQ8hhFw90syVDjsr%2FTOVmy1hAGdfsvKF0sxZ2BH7Ezq0RczAfeLpM5fpSanMnAGeUYE7a3ehqhrJg9dV6me85WD5ajNWnT4e55S9Aqxrv1PMmfm735gFvyLH779jFdZcmaHsWPy5Sgu00yK049Uqxp25KsMnoE6O6WJDnh4EGHNtynWTbCGc5pwxqXQ2xJjr8j0TiADvurzojphUV3vCZ3%2FEGAOGbDA5ces0d9SLIdf9TB2B5EYbGNxwPaJSxbYq%2Fct0V71QI%2FlAejcstOO9J%2BUG7FcHReR3AwjMt7sFMTaRtL%2B47oSO8xLXrF4lFRTtCTNNEco48IrxAp4LCXEo0iB7J%2BjzXnPJ%2B3CeEKObG4aDn8MOGMX1RD16SgO5wXZo58%2Bb74iPF822SHiT39U4WyYjos%2Fpn44pd%2FBnYY2TCEEi5QgMvYQLen4QK9qImLEPBK6SmwuAdg4Tf7nSquZL2gv0e7m9%2B4WdjpXklGUL5OCCpx2zaYUP3KVuT4c%2FR1lJAkw4smPVTiSMSgQ1BV3YIXGg2G43E48U00AJPInk6NasOsFqaSEpiU%2B0CS%2FolQF%2BU1kF02lPgCJcXQlHXaxc%2FoJMTfcrq3KPakXkb2Se2ncNCzG6wAvkYLqNIiOF8zUPDvUJLPlq8O%2B2q6Qwn7YYn0S%2BPkAOcSQE2TB5zTCX9dULnSjANJ5qAkeZ5kyUPeYpA%2FhpktXRaIYStoZadgLN3au5JQAtAD2D%2FSIMz%2FGcdZ8ttfyM2cX9Jo%2BUGQCs2Fa2vwFTUm4F0%2BQxWBviRNC1%2BMJowuzskSL%2FA6ySZ1a5wXRgYVT2bTo%2FqazxhvOHv%2BQ4Q8c%2BOf7AhWuTVH98kuI5%2BTbyiLk9n3RTmi4BTz1GMzFjnKEpI%2BqL%2F3gMn9glM6ExU2XhRZAg%2BODwRQHYX6LQtEeMdzDWk1w69FOplwTCVZVK1jN3VqFNmJJIuxJKOR8MOvI5dhD3I5%2BfppPct2c6R6TKdLpDLMlaUy2S7L%2FsUBWs%2BHRVRd3G6D1qxlmhYTUY6v0glYnha81e46EyejcyFzr4y8UjaZdUDVUgFwhD%2FYlh0EqqltryLEJfj%2BfovOFX2zwra70%2BP2FPNslz9UPCkP6qkZt8C9M6bA9vwjKFKuFoq2umBTYLrdbwc%2BAAgsXyGKEwQy5q26eJZzsI%2FjAMs52IXusGffd9MgtBwY1X%2Bh8aGrH87UScN4NZ%2FMDSxXGcqDlutdyhJSUo9RRiE2JaReXcpBiTZYGOiU22C%2F8yonnLTYU2o%2FxfQBP2zYviO5CgceE6hOyQrggoN3Axqvek9X7OdWg3i35W2dRqSj%2FtdpRGrjQwEFWf8Ajc4KbURa9Jil1LBVfSlx8uuItqcov1mL2sEqdgl1QsuzYRjZIHBcYKvaHuhZ5F6jHvPMvyK5rHIULJGkZQehor8vljNSTT31gs4XtiIiTWffd5vXhshQzhSNVOVXZvlrXCbcol4JF8c5H5Y6jKQQgB5V34uovKvEkTKNZa6cFDQegPCk8AK6keUpLImAzIcWHbzwUKBwglpWONaneX27HDObsdPY1r%2BLxNUSL4hIvonpt5tQmrDXACs9FHWSkyxd0Nkcz%2Bg49Mc7caFM01mSDfmJVTqfMzzRNv3Bn6CYcS4fdHAvHnhj2pKulyhPyR%2FoieyNrMwpoFY6%2FIiAF1pckS64HxSzgGoo9pIjogJ2h%2FKHdIbewjq8sq4ztUSgAhr1GVBdpDt5jd4JvYaxPhL3erAHY00Vw3CdrpLMgFoD0ptyopRwcyjCzSrdXzm0U9GoJfRdyQfz96%2BKV2dD1SurvOix8Nno9nLLcNqSaw9VM0Y97IbtbKnGC82W4iIdcrs53zMN3YEIVQEJeNog%2FUal8iS%2FIqmVFetYXZJjylPoVb4jCy5TsxP1%2BqsIHDiUYzxP4rweJG4%2F4G9b5CLL11whV8OpV5nb7%2BDcuNDJmfppw2MZCVkT8si9HUfyeWLJwIp6UbO1dKXrp2Lk2zOhl4tlXLcHif6LO%2BTvRph9G1iRWsziONp6YK%2FCXM3w25NjWO%2FU8Yqc540lcZRXZIQbfR0RdPRipf6KydqkhMSrA5LgDWcE5%2FHu%2BWWWV%2BiT5c%2F%2F8P7lwb%2FFQZniKQ%2FHT%2FLJ8TM%2FumChA6%2F4eqm0EGzjHDVfAXmfWEnVVt2Txsf0ddekMaDhkLq04LqHS1KaPYALNQYdqi4Beoys1yW3riaB2uqiCIr7N0Nm0vs%2FSd%2Ba9HLV%2BAmsd6OeeQ%2FtyDLzcO9qSaOHKOJty3tgvN8JvIfaY1yZ99FPo23wtPcu5JxpmE9T6wGVGt%2FIt716%2FWiXs1cDzUtKXdTordPp5RSstDrQWb%2BCRgr0fP0KXQt24l%2BzhxdGhxWh6%2BvlpGqPCxE2eEOEfUmfQEqNd6MsVVQ26Ls6W1%2BtPcpX7fqAF7tdlntt1n1%2Bcq%2FNmwF19ujaxhna0DL7gvt9T71HEF1D0%2F309PphG89hXt0LDMOORGv2CCO7V6Lp3DjykZBlsil2d6us7Dio64FKnL7gbUpSXNQFfcOE4NWgWTBEsJb3xTuSpWs0qj7qYndJBh%2F4sAh7%2FG71D3JlvSctyYz4YN2Su34zueuoud1II8TlXhT2WgF8eyVFUEq3s5R8MwFfvRIBGtl9GcrRGYvfpq%2B0VCkuPkzoay%2B9vJnPgZgp5TYpdZB7b0yTyOXoY65PLqMlxJdoqkXYHgqZymn%2F9dPd%2B8awfI2AfUxqCAZs%2FS86Yf2PrexfA%2FxQJPz6ryZ23jcXhlL5hs2tfk0E2cDInwya7vkoULMAhFVzCK1xFbK4YlGm%2F3IN%2F12Thb%2BLNJUIIhfr2Kq%2BkLyRq8AeOOGlYI%2FeN%2BzNOkz3OpD6fFX3ApC2ednMkFYwD2Y3YH%2FtOYaBKYXQPb%2FfP26Gl3zeZsgu12%2FJ73e60nvywhO7Spjuhd31Kz2sv%2F%2FKQrD6M7rO5H8%3D%3C%2Fdiagram%3E%3C%2Fmxfile%3E)

![Use Case-диаграмма](use_case_diagram.png)

---

## BPMN-диаграммы

В проекте описаны **два** ключевых бизнес-процесса: 
- [Модерация объявлений на продажу животных](#модерация-объявлений-на-продажу-животных)
- [Оформление и выполнение заказа](#оформление-и-выполнение-заказа)

---

### Модерация объявлений на продажу животных

Диаграмма описывает процесс модерации и проверки объявлений на продажу животных. Процесс включает автоматические проверки (**цены, описания, фотографий, вида животного, мошенничества и ветпаспорта через интеграцию с МИС ветклиники**), а также ручную проверку модератором в спорных ситуациях. Предусмотрена возможность **возврата объявления заводчику на доработку** с ограничением по времени (7 дней).

[Интерактивная BPMN-диаграмма в StormBPMN](https://stormbpmn.com/app/diagram/ad8c7e50-9c09-4e00-a04b-8412a29cdf92?o=7ffd)

**Спецификация BPMN:** [animal_advertisement.bpmn](animal_advertisement.bpmn). Откройте [StormBPMN](https://stormbpmn.com/) или [bpmn.io](https://demo.bpmn.io/) и загрузите файл через **File -> Import**.

![BPMN-диаграмма процесса модерации объявлений](<bpmn_diagram_animal_advertisement.png>)

---

### Оформление и выполнение заказа 

Диаграмма описывает процесс **оформления заказа, онлайн-оплаты через банк,** а также **логику получения товара**: самовывоз или доставку курьерской службой. Отражены **статусы заказа, уведомления покупателя и таймаут неоплаченного заказа** (30 минут).

[Интерактивная BPMN-диаграмма в StormBPMN](https://stormbpmn.com/app/diagram/afc2fe6c-3cf6-4505-b4a4-ca8352408bee?o=7ffd)

**Спецификация BPMN:** [order_execution.bpmn](order_execution.bpmn). Откройте [StormBPMN](https://stormbpmn.com/) или [bpmn.io](https://demo.bpmn.io/) и загрузите файл через **File -> Import**.

![BPMN-диаграмма процесса выполнения заказа](<bpmn_diagram_order_execution.png>)

---

## Sequence-диаграммы

Диаграммы описывают **два** ключевых сценария, где система взаимодействует с внешними системами:

- [Пожертвование в приют](#пожертвование-в-приют)
- [Запись в ветеринарную клинику](#запись-в-ветеринарную-клинику)

---

### Пожертвование в приют

Внешними системами являются **Банк** (оплата) и **Фонд** (получатель). Пожертвование **сохраняется в БД** только после **успешной** оплаты.

[Интерактивная диаграмма в PlantUML](https://www.plantuml.com/plantuml/uml/XLJ1RjD04BtlLwnw9Z_00PKA8N7ZnjbjVQW8IPKuIDmI1oXIAg9KI9neL8aR5yV4gObhL-eNlFaZtewhhB0IqYhMnlFUp9itipdiHq4l6hnhc-0awlRi0UQei9Onxf58Z0o5N1xOe6-F1X_2dZad-kpax3peHCHUCRveoGW9_aYii3VXyR-WvwzVMTmHyPkVM-GeaIYI0NCQHC5nq0-PQuPlzk4NlgFYVu6A-5oc3uLYNnmrAi-OhCIwLXPqtZR2FyaliTJmoq7dr1YLRrlFdC2d5bSomO85XioJIMnnpsCkNzqnjpAICJNVoTWGxbWKIzODAhQmTCx89JdykY9zIADIdbCLbICpX9EbohRH2ZtEi38EOLk-02jF65uZiIZTezh0ntNMkeMzM68KgtqJFNSwaJcWzfeW9JQhzMxXAy_tWEl7s0NnwQDfQdBXXe_IcA0TULZCV5gdaY_kXR7yQpJhDctfh5DfAooz7AzaeipQJwv1xQPyqWu8tZS8JzOzy4RuSN0ZvIDp3jsMocUt1HImEsc-IUfdCTybG4tG4bE6AgKsHtEZTsr4rCBLlKNolux2TZzi-5mYss-sNpfsHzvQBrd95wNYEzqejDtt73e9JsghVo3RZE92frEYqcAx-qsjNcKL9IC_AvaI7tDdfrlykwPmjg-xt1n-mwzzlOUyxOTyy3VjBm00)

**Код диаграммы:** [sequence_donation.puml](sequence_donation.puml). Откройте [PlantUML Web Server](https://www.plantuml.com/plantuml/uml/) и вставьте код из файла.

![PlantUML пожертвование в приют](https://www.plantuml.com/plantuml/png/XLJ1RjD04BtlLwnw9Z_00PKA8N7ZnjbjVQW8IPKuIDmI1oXIAg9KI9neL8aR5yV4gObhL-eNlFaZtewhhB0IqYhMnlFUp9itipdiHq4l6hnhc-0awlRi0UQei9Onxf58Z0o5N1xOe6-F1X_2dZad-kpax3peHCHUCRveoGW9_aYii3VXyR-WvwzVMTmHyPkVM-GeaIYI0NCQHC5nq0-PQuPlzk4NlgFYVu6A-5oc3uLYNnmrAi-OhCIwLXPqtZR2FyaliTJmoq7dr1YLRrlFdC2d5bSomO85XioJIMnnpsCkNzqnjpAICJNVoTWGxbWKIzODAhQmTCx89JdykY9zIADIdbCLbICpX9EbohRH2ZtEi38EOLk-02jF65uZiIZTezh0ntNMkeMzM68KgtqJFNSwaJcWzfeW9JQhzMxXAy_tWEl7s0NnwQDfQdBXXe_IcA0TULZCV5gdaY_kXR7yQpJhDctfh5DfAooz7AzaeipQJwv1xQPyqWu8tZS8JzOzy4RuSN0ZvIDp3jsMocUt1HImEsc-IUfdCTybG4tG4bE6AgKsHtEZTsr4rCBLlKNolux2TZzi-5mYss-sNpfsHzvQBrd95wNYEzqejDtt73e9JsghVo3RZE92frEYqcAx-qsjNcKL9IC_AvaI7tDdfrlykwPmjg-xt1n-mwzzlOUyxOTyy3VjBm00)

---

### Запись в ветеринарную клинику

Расписание и запись ведет **МИС ветклиники**. Запись **сохраняется в БД** только после её **подтверждения.**

[Интерактивная диаграмма в PlantUML](https://www.plantuml.com/plantuml/uml/ZLIzQjjG6DtlKroo-mKwbDHaoL0eTEYi91e2RXfiPUYMsFG7OZ09XNGeJJrtiMMflhLi6V84vtkZdljL4eebo0yoClVydE_S3-yFeg0VNRplcU0u-j2tUxX7ZfMCiCLCXaYHoNZF1WFRlVWOziqvqQV7f-V1MKJiBS_d7Rd237zbgB1tuT5ZqAitXnPh8XPybd3OOAP87fYJ80gEWa58hHjyim-_SOUS_nboufrC7ZB57dHtd7_WEwOMCLA6N25JNSStf_ZNXs-DqSIsyz9dUc5nAzUOK_EIESYoTPgCB9oL4KV9EFj2HeOaSdrASk_8sPAP4-1aA6FhPVXb2wVZUvNK4EmvT2V75qan-L8m59tAPpZYCy-J8I6nEbyXvlkSJqAj72bdeqMAjKmCzModoZ9joiZrqoAQhIhZLqjwdYX2Uoi6MFbBOt5nMLg2N1sv84sFfoflhM36x7MHHl55IYqH6-BrAfpSOFsuyIdpB96Kq6N9bR4nGIzYdjAaqPMn_DEUczPUQ-k13Ck5eyOVab8VHMb5XeFk_mZoYGZjj1cZWbSLrLqOgXYWqjwzasU52dk3i3wiHjZ8XD3ce7KWsUdk3RTa_YbVuJ3tor4R3wuryRsg9yY8MvHR5Fl5u45nKubSqcwnkqxXsOdPvmT_dlu1)

**Код диаграммы:** [sequence_clinic.puml](sequence_clinic.puml). Откройте [PlantUML Web Server](https://www.plantuml.com/plantuml/uml/) и вставьте код из файла.

![PlantUML запись в ветклинику](https://www.plantuml.com/plantuml/png/ZLIzQjjG6DtlKroo-mKwbDHaoL0eTEYi91e2RXfiPUYMsFG7OZ09XNGeJJrtiMMflhLi6V84vtkZdljL4eebo0yoClVydE_S3-yFeg0VNRplcU0u-j2tUxX7ZfMCiCLCXaYHoNZF1WFRlVWOziqvqQV7f-V1MKJiBS_d7Rd237zbgB1tuT5ZqAitXnPh8XPybd3OOAP87fYJ80gEWa58hHjyim-_SOUS_nboufrC7ZB57dHtd7_WEwOMCLA6N25JNSStf_ZNXs-DqSIsyz9dUc5nAzUOK_EIESYoTPgCB9oL4KV9EFj2HeOaSdrASk_8sPAP4-1aA6FhPVXb2wVZUvNK4EmvT2V75qan-L8m59tAPpZYCy-J8I6nEbyXvlkSJqAj72bdeqMAjKmCzModoZ9joiZrqoAQhIhZLqjwdYX2Uoi6MFbBOt5nMLg2N1sv84sFfoflhM36x7MHHl55IYqH6-BrAfpSOFsuyIdpB96Kq6N9bR4nGIzYdjAaqPMn_DEUczPUQ-k13Ck5eyOVab8VHMb5XeFk_mZoYGZjj1cZWbSLrLqOgXYWqjwzasU52dk3i3wiHjZ8XD3ce7KWsUdk3RTa_YbVuJ3tor4R3wuryRsg9yY8MvHR5Fl5u45nKubSqcwnkqxXsOdPvmT_dlu1)

---

## C4-диаграмма

Диаграмма описывает системный контекст, демонстрируя границы маркетплейса и его взаимодействие с внешним миром. В центре находится сама система, окруженная пользователями (**Покупатель**, **Заводчик**) и внешними сервисами, обеспечивающими бизнес-логику: платежи (**Банк**), логистику (**Курьерская служба**), благотворительность (**Фонд**), услуги (**Специалист**), медицинские записи (**МИС Ветклиники**), а также уведомления (**Сервис уведомлений**) и учет (**1С:Предприятие**).

[Интерактивная диаграмма в LikeC4](https://playground.likec4.dev/share/xbS6T0huE5/)

**Спецификация C4:** [zoo_market.c4](zoo_market.c4). Откройте [LikeC4 Playground](https://playground.likec4.dev/) и вставьте код из файла в редактор.

---

### Уровень C1. Контекст системы

Показывает маркетплейс «Зоология» как единую систему (черный ящик) в окружении пользователей и внешних сервисов. На этом уровне видно, **кто** использует систему и **с какими внешними системами** она обменивается данными, без детализации внутреннего устройства.

![C1 - контекст системы](C4_context.png)

---

### Уровень C2. Контейнеры

Раскрывает внутреннюю структуру системы: веб-приложение, мобильное приложение (в перспективе), API-шлюз, backend-сервисы и базу данных. Показывает, **как** компоненты взаимодействуют между собой и с внешними системами, какие протоколы и технологии используются.

![C2 - контейнеры](C4_containers.png)

---

## Схема базы данных

Схема базы данных описывает структуру хранения данных интернет-магазина «Зоология». В ней представлены основные сущности системы: **пользователи, товары (с комментариями от пользователей), избранное, заказы, доставка, платежные методы, пожертвования и записи на услуги.**

**Банки**, **фонды** и **ветеринарные клиники** - **внешние системы**, поэтому они не хранятся в базе данных.

[Интерактивная схема данных в dbdiagram.io](https://dbdiagram.io/e/6b0d30f04af980b2fbc4a0e1/6b0d37d06514799802458561)

**Схема базы данных:** [db_schema.dbml](db_schema.dbml). Откройте [dbdiagram.io](https://dbdiagram.io/d) и загрузите файл через **File -> Import from...** или **просто вставьте код из файла в редактор.**

![Схема базы данных](db_schema.png)

---

## OpenAPI-спецификация

API интернет-магазина сети зоомагазинов «Зоология» предоставляет операции для управления пользователями, товарами, избранным, комментариями, заказами, пожертвованиями и записями на услуги для животных и прием к ветеринару. Информация о банках, фондах и ветклиниках предоставляется внешними системами. **Всего 16 путей.**

[Интерактивная спецификация OpenAPI в Swagger Editor](https://jdegre.github.io/editor/?url=https://raw.githubusercontent.com/AlexeyPodkovyrov/zoo_market/main/openapi.yaml)

**Спецификация OpenAPI:** [openapi.yaml](openapi.yaml) или [openapi.json](openapi.json). Откройте [Swagger Editor](https://forge.etsi.org/swagger/editor/) и загрузите файл через **File -> Import file** или **просто вставьте код из файла в редактор.**

![openapi_page1](openapi_page1.png)
![openapi_page2](openapi_page2.png)
![openapi_page3](openapi_page3.png)

---

## Заключение

В рамках проектирования интернет-магазина «Зоология» была разработана полная документация:

- сформулированы **функциональные и нефункциональные требования**;
- описаны **пользовательские истории (User Stories) с ценностью и приоритетом реализации**;
- описаны **сценарии взаимодействия** пользователей с системой **(Use Case-диаграмма)**;
- смоделированы **ключевые бизнес-процессы** с помощью **BPMN-диаграмм**;
- детализированы **взаимодействия с внешними системами** на **Sequence-диаграммах**;
- спроектирована **архитектура системы** (**C4-диаграмма**);
- разработана **схема базы данных**, отражающая структуру хранения данных;
- подготовлена **спецификация OpenAPI** для разработки backend-сервисов.

> *Документация подготовлена для проекта интернет-магазина «Зоология» в рамках дисциплины "Архитектура информационных систем".*
