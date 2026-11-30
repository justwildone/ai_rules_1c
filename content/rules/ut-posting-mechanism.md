---
description: "UT 11 posting contract: packet hooks and where they live, packet rules, extension register as a registrar, deferred re-posting, pitfalls."
alwaysApply: false
category: architecture
---

# UT Typical Posting — Accounting Mechanism Contract

Applies to: extensions that add their own accumulation register and movements to UT 11 (УТ 11.5) documents through the standard posting mechanism.

The point of the contract is that **the platform runs the packet, not the mechanism**. The mechanism only contributes query texts and later loads the result. Anything that executes a query, unloads a result or writes records on its own is outside the pattern and will diverge from the standard.

---

## 1. The posting pipeline

`ПроведениеДокументов.ПровестиДокумент` runs, inside the document's posting transaction, in this order:

1. `ПараметрыДляПроведенияДокумента(Документ, Свойства)` — every mechanism of the document.
2. `ПодготовитьНаборыЗаписейКРегистрацииДвижений` — record sets are prepared; the document has not been written yet.
3. `ТаблицыДляДвижений(Документ, МенеджерДокумента, ДвижимыеРегистры, ДопПараметры)` → `МенеджерДокумента.ДанныеДокументаДляПроведения(...)` — **the document's manager builds the common packet**: it collects query texts into a `СписокЗначений` and calls `ПроведениеДокументов.ИнициализироватьДанныеДокументаДляПроведения(Запрос, ТекстыЗапроса, ДопПараметры)`, which executes everything as one packet.
4. `ОтразитьДвиженияПодчиненныхРегистров` → each mechanism's `ОтразитьДвижения(ТаблицыДляДвижений, Движения, Отказ)`.
5. `ПередЗаписьюДвиженийДокумента(Документ, МенеджерВременныхТаблиц, Отказ)`.
6. The document is written; then `ПослеЗаписиДвиженийДокумента(Документ, МенеджерВременныхТаблиц, Отказ)`.

Everything above is one transaction. A mechanism never opens its own transaction, and never takes its own lock (see §6).

## 2. Where a mechanism's query texts enter the packet

The standard hook for a mechanism's own movement data is the per-document localization procedure in the `<Документ>Локализация` common module. Its **name and signature are not universal**:

- `ПриобретениеТоваровУслугЛокализация.ДополнитьТекстыЗапросовПроведения(Запрос, ТекстыЗапроса, Регистры, ДокументОбъект)` — four parameters;
- `ВводОстатковЛокализация.ВводОстатковДополнитьТекстыЗапросовПроведения(Запрос, ТекстыЗапроса, Регистры)` — three;
- `ВводОстатковЛокализация.ВводОстатковТоваровДополнитьТекстыЗапросовПроведения(Запрос, ТекстыЗапроса, Регистры)` — same shared module, document-prefixed name.

Take the exact name and signature from the module source; do not build them from a template. `cfe-patch-method` reads the signature from the configuration. The interceptor is `&После("<точное имя процедуры>")`.

- It is called by the document's manager module **before** `ИнициализироватьДанныеДокументаДляПроведения`, so appended texts are part of the executed packet.
- `ТекстыЗапроса` is a **parameter**, not a local variable — the `&После` interceptor may append to it.

What does **not** work:

- `&После("ДанныеДокументаДляПроведения")` — `Запрос` and `ТекстыЗапроса` are **local variables** there; annotations cannot reach them. Only `&ИзменениеИКонтроль` can, and that duplicates the whole method body (see *When no localization call exists* below).
- `ПроведениеДокументов.ДобавитьЗапросыСторноДвижений` — this is the reversal hook. It returns immediately for an ordinary posting (it proceeds only when the document is an `Исправление`), so it cannot carry ordinary movement texts.
- `РасчетСебестоимостиПроведениеДокументов.ОтразитьВМеханизмеУчетаЗатратИСебестоимости` — a **UT-specific** call made from most manager modules, but not from all of them. Never assume uniformity; check the actual manager module of every document you support.

### When no localization call exists

A document with no `<Документ>Локализация` module of its own may still have a hook: the procedure can live in a **shared** localization module under a document-prefixed name. `ВводОстатковТоваров` has no `ВводОстатковТоваровЛокализация`, yet its manager calls `ВводОстатковЛокализация.ВводОстатковТоваровДополнитьТекстыЗапросовПроведения(...)` — an empty vendor stub that `&После` intercepts cleanly.

Before concluding there is no hook, read the manager's `ДанныеДокументаДляПроведения` and look for any `…ДополнитьТекстыЗапросовПроведения` call it makes.

Only when the manager calls nothing of the kind is the manager method itself the entry point:

`&ИзменениеИКонтроль("ДанныеДокументаДляПроведения")` — copy the whole method and insert your call before the final `Возврат ПроведениеДокументов.ИнициализироватьДанныеДокументаДляПроведения(Запрос, ТекстыЗапроса, ДопПараметры)`. The call appends to the same `ТекстыЗапроса` list the method is about to execute.

Cost to accept: the method body is duplicated in the extension, and a vendor update replaces the base method, not your copy. `cfe-patch-method -Check` (drift report against the vendor original) is the routine control, and the platform ladder in §7 verification is the final proof that the interceptor still targets an existing method.

## 3. Packet rules

`ТекстыЗапроса` is a `СписокЗначений`:

- `Значение` — the query text;
- `Представление` — the name of the result table. `ВыгрузитьРезультатыЗапросаПроведения` prefixes it with `Таблица` unless it already starts with it, so a register `X` is added as `Представление = "X"` and arrives in `ТаблицыДляДвижений` as `ТаблицаX`.

Rules:

- **No trailing semicolons.** `ВыгрузитьРезультатыЗапросаПроведения` counts statements by splitting the text on `;` to compute the result index; a trailing `;` shifts every later index and silently returns the wrong table.
- A text with an empty `Представление` is executed but produces no table — that is how a `ПОМЕСТИТЬ` statement is contributed.
- Check `ПроведениеДокументов.ТребуетсяТаблицаДляДвижений(ИмяРегистра, Регистры)` before adding anything: it tells whether the register is among the document's movable registers for this posting.
- **Never add a table of the same name twice.** A table added through `ПроведениеДокументов.ДобавитьТаблицуДанныхДокумента` in `ПараметрыДляПроведенияДокумента` and the same table produced by a packet text raise «Пересечение имен таблиц данных документа».
- One packet, no nested queries against physical or virtual tables: materialize into a temporary table first (`ПОМЕСТИТЬ`), then read from it. A nested subquery over `РегистрНакопления.X.Остатки(...)` defeats the purpose.

## 4. The document's own data

The manager already selects the document once; every query of the packet should reuse temporary tables rather than re-read the physical table.

However, **the temporary table names are not universal**. Across UT documents the same content lives under `ДанныеДокументаШапка` / `ДанныеДокументаТаблицаТовары`, `Товары`, `ВтТаблицаТовары`, `Статусы`, or is not created at all. Do not reference a "standard" name blindly — the query fails with an unknown table.

Practical rule: build your own temporary tables with your own names (for an extension, prefixed — `стм_ДанныеДокументаШапка`, `стм_ДанныеДокументаТовары`) and populate them in the same packet from `Документ.<Имя>` filtered by `&Ссылка`. One selection per posting, no collision with the manager's names.

`&Ссылка` is set by the manager before the packet — no guard needed.

## 5. Contract methods

| Method | Phase | Responsibility |
|---|---|---|
| `ПараметрыДляПроведенияДокумента(Документ, Свойства)` | before the packet | subordinated registers, `ЕстьПроизводныеДвижения`, control registers, context in `Документ.ДополнительныеСвойства` |
| `ТекстыЗапросовСторнирования(МетаданныеДокумента)` | packet | correspondence `полное имя регистра → текст запроса` used **only for corrections** |
| `ТекстыЗапросовКонтрольДатыЗапретаПоТаблицеИзменений(Запрос)` | packet | forbidden-date control; works only for objects that have a change table (`РегистрНакопления.X.Изменения`) — an extension register usually has none |
| `ОтразитьДвижения(ТаблицыДляДвижений, Движения, Отказ)` | after the packet | `ПроведениеДокументов.ОтразитьДвижения(ТаблицыДляДвижений, Движения, ИмяРегистра)` — sets `Записывать` and loads the ready table |
| `ПередЗаписьюДвиженийДокумента(Документ, МенеджерВременныхТаблиц, Отказ)` | before write | last-moment adjustment; the document object is available, movement record sets still unwritten |
| `ПослеЗаписиДвиженийДокумента(Документ, МенеджерВременныхТаблиц, Отказ)` | after write | sequence border rollback and registration only; **do not** re-post dependent documents here — see §6 *Deferred re-posting* |

Registration of the mechanism itself:

- `ПроведениеДокументовЛокализация.ДополнитьУчетныеМеханизмыКонфигурации(МеханизмыКонфигурации)` — `&После`, insert `ИмяМеханизма → ИмяОбщегоМодуля`.
- `ПроведениеДокументов.УчетныеМеханизмыДокумента(МенеджерДокумента)` — `&ИзменениеИКонтроль`, add the mechanism name to the documents it serves.
- `ПроведениеДокументов.ОбработкаУдаленияПроведенияДокумента(Документ, Отказ)` — `&После`, runs when a posting is cancelled; restore the reversed document the mechanism set aside.

### Own register as a registrar

An extension's accumulation register becomes movable only through the document's `RegisterRecords`: the borrowed document must list the register, otherwise `Документ.Движения.<Регистр>` does not exist and the platform has no registrar whose movements it clears.

- The platform **clears the registrar's movements before every re-posting**. The mechanism must rebuild the whole movement set for the document on each posting; never append to what is already there.
- Writing record sets directly (`Регистр.<Регистр>.СоздатьНаборЗаписей()`) is for a registrar the platform never posts — initial balances written by a data processor under a `КорректировкаРегистров`. It is not a shortcut around the packet for ordinary documents.

## 6. Locks and transactions

Do **not** take `БлокировкаДанных` in the mechanism. The mechanism runs inside the posting transaction: everything read by a query at the end of the posting is already protected until the transaction ends. That is precisely why the query must run late, in the packet, and not in `ПараметрыДляПроведенияДокумента`.

Consequence to accept: two documents with overlapping analytics posted concurrently may deadlock and the platform reports the lock error — this is the standard behaviour, not a defect.

### Deferred re-posting

`ПослеЗаписиДвиженийДокумента` still runs inside the posting transaction. Re-posting dependent documents synchronously there — the obvious way to keep a sequence — collides with UT subsystem locks («Задания к записи в прочие активы пассивы», deadlocks) and makes one posting touch an unbounded set of documents.

Accepted pattern: record the earliest affected date in a border register, roll the border back, and let a background job or a manual restoration processing re-post the dependent documents outside the current transaction. The posting stays predictable; the long work and its failure handling belong to the restoration.

## 7. Pitfalls collected from practice

- **Untyped value-table columns.** Columns of a `ТаблицаЗначений` passed as a query parameter have no type, so `Данные.Номенклатура.ТипНоменклатуры` does not resolve. Cast explicitly: `ВЫРАЗИТЬ(Данные.Номенклатура КАК Справочник.Номенклатура).ТипНоменклатуры`.
- **Per-document field names.** Sum fields differ (`Сумма` vs `СуммаСНДС`), attributes exist only on some documents (`ЗаказКлиента`, `Менеджер`, `Склад`). Resolve them by `Метаданные.Документы[Имя].Реквизиты.Найти(...)` and emit the appropriate expression, rather than assuming a common shape.
- **Reference fields of typed ТЧ columns** are resolved directly (`Строки.Ссылка.Склад`), so header attributes do not need a separate join when a row-level value is enough.
- **Document date and manager** can be carried through the header temporary table (`Документ.Дата`, `Документ.Менеджер`) instead of extra query parameters — fewer parameters, one selection.
- **`ДанныеДокументаДляПроведения` returning early** for some documents means your localization interceptor may still fire for a document whose packet you do not support; always gate by document name.
- **Refusals and their messages.** Put correctness checks in `ОтразитьДвижения` — the packet result is available there — and refuse with `Отказ` plus `ОбщегоНазначения.СообщитьПользователю`. The caller sees only «Не удалось провести …»; the reason is in the user-message queue, read it with `ПолучитьСообщенияПользователю(Истина)`. The event log carries only the generic text.
- **Сторно.** Do not contribute your own texts for the `Сторно` document: the standard mechanism calls `ТекстыЗапросовСторнирования` of the reversed document itself, and an extra branch duplicates every reversed movement. Return early for `Сторно` and let the standard path work.
- **One dispatcher, one document map.** Keep a single `ДополнитьТекстыЗапросовДвижений` gate and one settings map (document name → flags such as "FIFO expense", "packet texts"), not parallel per-feature document lists. In a 26-document extension four parallel lists needed four edits per new document; the map reduced it to one line.
- **Verification.** `cfe-validate` sees only source shape; a statement that an interceptor targets an existing method can only be answered by the platform ladder `/CheckModules` → `/CheckCanApplyConfigurationExtensions` → `/CheckConfig` (`designer-batch-checks.md`).