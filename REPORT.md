# סקירה ובדיקה חיה: otzaria_mcp (upstream/main 8ac943c), 2026-12-01

## 1. בנייה ובדיקות (כמו ב־CI)
| שלב | תוצאה |
|---|---|
| `cargo fmt -p otzaria-mcp --check` | עבר |
| `cargo clippy --locked -p otzaria-mcp --all-targets --no-deps -- -D warnings` | עבר, 0 אזהרות |
| `cargo build --locked --release -p otzaria-mcp` | עבר |
| `cargo test --locked -p otzaria-mcp` (debug) | **120 עברו, 0 נכשלו** (lib 72, admission_control 14, current_notes_search 1, existing_index 1, idle_update_regression 4, library_reload 8, mcp_admission_regression 6, real_data 9 (מדלגות בלי מסד), reload_regression 4, shared_core_contract 1) |
| `cargo test --locked --release` עם `OTZARIA_TEST_DB`/`OTZARIA_TEST_INDEX` של v41 | **120 עברו, 0 נכשלו**. כל 9 בדיקות `real_data` רצו מול המסד האמיתי (כולל corpus golden של find-ref) |

## 2. סביבת הבדיקה החיה
- מקור הנתונים: Release `v41-20261126162443` של SeforimLibrary, הקבצים `seforim-schema7.db.zst` (2 חלקים) ו־`otzaria-library-index.tar.zst` (2 חלקים).
- sha256 של כל חלק ושל הארכיון המאוחד תואם ל־manifest (`f768b8f8…` ו־`2f5dbbec…`).
- המסד: db_version 41, db_schema_version 7, בגודל 4.1GB. האינדקס: 7,934,869 מסמכים, סכמה 11, מנוע 7.0.1.
- `lexical.db` לא קיים ב־release (404). מצב fuzzy נבדק בלי מורפולוגיה לקסיקלית.
- השרת: `target/release/otzaria-mcp --db … --index …` ב־stdio, עם לקוח JSON-RPC (initialize, tools/list, tools/call).

## 3. בדיקה חיה לפי כלי
| כלי | קלט | תוצאה | ראיה |
|---|---|---|---|
| tools/list | | OK | 15 כלים (ה־README אומר 14, ר' באג 3) |
| library_info | | OK | db_version 41, האינדקס זמין, מדדי admission |
| search_books | `משנה ברורה` | OK | 3860 משנה ברורה ראשון |
| search_books | `רמב"ם` | OK | ספרי משנה תורה |
| lookup_title | `שו"ע או"ח` | OK | 382 שולחן ערוך, אורח חיים, exact |
| lookup_title | `מסכת ברכות` | OK | 103 ברכות |
| resolve_ref | `ברכות ב.` | OK | 103 שורה 2, "ברכות, ב., א" |
| resolve_ref | `ברכות ב ע"ב` | OK | שורה 17, "ב:, א" |
| resolve_ref | `רמב"ם הלכות שבת פ"א ה"א` | OK | 308 שורה 3 |
| resolve_ref | `שולחן ערוך אורח חיים סי' שח ס"ק ב` | OK | 382 שורה 2545, "שח, ב" |
| resolve_ref | `בראשית א א` / `בראשית א:א` / `בראשית א, א-ה` | OK | 1 שורה 2 |
| resolve_ref | `משנה ברורה רמג` | OK | 3860 שורה 5904 (רמג, א) |
| resolve_ref | `רש"י בראשית א א ד"ה בראשית` | OK | 3695 שורה 4, dibur_in_ref |
| resolve_ref | `בראשית פרשת נח` | OK | toc, שורה 153 (ו, ט) |
| resolve_ref | `בראשית נא א`, `ברכות סה.` (מחוץ לטווח) | OK | 0 מועמדים. סריקת fallback לוקחת כ־1 שנייה |
| resolve_ref | שטות (`זזזז קקקק`) | OK | 0 מועמדים, 1.7 שניות (סריקת heRef LIKE מלאה) |
| resolve_refs | כפילות, `"  "`, `""` | OK, עם הערה | כפילות נפתרת פעם אחת. ריקים מקבלים שגיאה לכל פריט. ב־`"  "` שדה `reference` מוחזר מקוצץ (`""`) ולא בצורת הקלט |
| get_text | בראשית 0..2, 1582..1583, 1584 (=total), ‎-5, i64::MAX עם limit 1e6 | OK | גבולות נכונים, `next_line_index` null בסוף, מספר שלילי הופך ל־0 |
| get_text | `strip_html:false` | OK | `<big><strong>` נשמר |
| get_text | `version` עברי/אנגלי, וגרסה לא קיימת | OK | מהדורת "טקסט בלבד" או "עם ניקוד". גרסה לא קיימת מחזירה שגיאה (-32603) |
| get_text | ספר לא קיים | OK | -32602 |
| get_text | ספר מוגן 7540 (level 2), limit 200 | **BUG** | 200 שורות (189KB) בלי ציון הגבלה (באג 1) |
| get_book_info | 1, 7540 | OK | אין מידע על הגנה או באנר (חלק מבאג 1) |
| get_book_toc | שורש, `parent_id`, `alt_structure_key` (Parasha), מפתח לא קיים | OK | מפתח לא קיים מחזיר שגיאה. `parent_id` לא קיים מחזיר רשימה ריקה |
| get_book_toc | ספר לא קיים | עקביות | רשימה ריקה, בעוד `get_text` מחזיר שגיאה |
| browse_categories | שורש, `תנ"ך/תורה`, id ‎-1, נתיב לא קיים | OK | גרשיים מנורמלים (`תנ"ך` מתאים ל־`תנ״ך`) |
| full_text_search | `בראשית ברא` advanced/exact/fuzzy | OK | בראשית 1 שורה 2 ראשון. fuzzy: total 448,309 (מרחק 2 על מילה בת 3 אותיות) |
| full_text_search | סינון קטגוריה `תנ"ך/תורה` | OK | total 1 |
| full_text_search | offset 9999 / 10001 | OK | ריק / -32602 |
| full_text_search | `exclude_query`, `grouping` לא חוקי, `scope` לא חוקי, `mode` לא חוקי, query ריק | OK, עם הערה | grouping ו־scope לא חוקיים מחזירים -32603, ו־mode לא חוקי מחזיר -32602 (ר' סעיף 5) |
| search_facet_counts | category, book, era, category=`תנ"ך` | OK | הסכומים סבירים (era 3713 מתוך 3735) |
| get_links | ברכות ב. וגם בראשית א:א, outgoing/incoming, טווח 2–4 עם offset, TARGUM | OK | הדפדוף עקבי בלי כפילויות |
| get_links | `connection_type:"BOGUS"` | **BUG** | `count:0` בשקט (באג 2) |
| get_links | `direction:"sideways"` | OK | שגיאה |
| get_commentaries | ברכות ב. וגם בראשית א:א, טווח, סינון מפרש | OK | רש"י ותוספות ברירת מחדל, תקופות |
| get_commentaries / list_commentators | ספר לא קיים | עקביות | תשובה ריקה ולא שגיאה |
| list_commentators | ברכות ב. וגם בראשית | OK | מקובץ לפי תקופות |
| get_line_anchors | ברכות ב., בראשית א:א, שורה 99999 | OK | אין עוגנים בשורות אלה. שורה לא קיימת מחזירה -32602 |
| פרוטוקול | כלי לא קיים, שיטה לא קיימת, שדה חסר, טיפוס שגוי, limit שלילי, id עשרוני | OK | -32602 / -32601 / isError עם הודעת deserialize |
| מקביליות | 200 קריאות בבת אחת (חיפוש, get_text, resolve_ref) | OK, לפי התכנון | 68 OK, 132 "request queue is full" (קיבולת 32). השרת לא קרס |

## 4. באגים מאומתים וענפי תיקון
כל ענף בנוי מ־upstream/main. קומיט 1 מוסיף בדיקה שנכשלת, וקומיט 2 מתקן. בכל ענף fmt ו־clippy נקיים, ו־`cargo test` מסתיים ב־121 עברו ו־0 נכשלו.

| # | באג | ענף | גוף PR |
|---|---|---|---|
| 1 | `get_text` מתעלם מ־`book_protection`: ספר מוגן נשלף 200 שורות בכל פעם, בלי ציון. האפליקציה מגבילה ל־40 שורות (`copySegmentLimit`) | `fix/book-protection-copy-limit` | [BODY_book-protection-copy-limit.md](BODY_book-protection-copy-limit.md) |
| 2 | `get_links` עם סוג קישור לא מוכר מחזיר רשימה ריקה במקום שגיאה | `fix/get-links-unknown-type` | [BODY_get-links-unknown-type.md](BODY_get-links-unknown-type.md) |
| 3 | README: "כלים (14)" למרות שיש 15 (`resolve_refs` חסר בטבלה). "32 היום" לא נכון ב־v41 | `fix/readme-tool-count` | [BODY_readme-tool-count.md](BODY_readme-tool-count.md) |

## 5. ממצאים שלא תוקנו (מאומתים, חומרה נמוכה)
- **קודי שגיאה.** כל שגיאה שנזרקת בתוך `run_blocking` ממופה ל־`internal_error` (-32603), גם כשמקורה בקלט לא חוקי של המשתמש: `scope`, `grouping`, `direction`, `by`, קטגוריה או נתיב לא קיימים, `version` או `alt_structure_key` לא קיימים. לעומת זאת, `mode` לא חוקי או ספר לא קיים מחזירים -32602 (`server.rs` ב־`run_blocking`, ‎`.map_err(|e| ErrorData::internal_error(..))`). תיקון אפשרי: טיפוס שגיאה `InvalidInput` ו־downcast. נדרש מגע בהרבה מקומות, ולכן לא נכלל.
- **אי־עקביות בספר לא קיים.** `get_book_toc`, `get_commentaries`, `list_commentators` ו־`get_links` מחזירים תשובה ריקה. `get_text`, `get_book_info` ו־`get_line_anchors` מחזירים שגיאה.
- **`resolve_refs` מחזיר את ההפניה מקוצצת.** שדה `reference` מוחזר אחרי trim, כך שקלט `"  "` יוצא `""`. אפשר להתאים בין קלט לפלט רק לפי סדר.
- **טקסט מיושן ב־README/CHANGELOG.** ה־CHANGELOG עדיין מזכיר "סכמת אינדקס 7" ו־"מנוע 4.1.0", ובפועל האינדקס בסכמה 11 והמנוע 7.0.1. ה־README מזכיר "בדיקות מול ספרייה אמיתית (v32)", והן עוברות גם על v41.
- **טבלאות חדשות ב־v41 שה־MCP לא משתמש בהן.** `line_divine_name`/`line_note_divine_name` (תצוגת שמות קודש לפי העדפה, לא באג), ו־`book_banner`/`banner` (קרדיט המו"ל שהאפליקציה מציגה, ר' הערה בבאג 1).

## 6. סקירת PR פתוחים (#12, #13, #14 מאת ledaat)
הבנייה נבדקה על pr14 (מכיל את שלושתם): fmt ו־clippy נקיים, `cargo test` מסתיים ב־**124 עברו ו־0 נכשלו** (lib 74, mcp_admission_regression 8, השאר כמו ב־main).

### ‏#12: full_text_search מזהה פגיעות אישיות ומצורפות, וקישור לכל פגיעה
**נכון:**
- המפתחות `id:`, `uid:` ו־`db:<slug>:<n>` תואמים ל־`lib/data/book_identity.dart`.
- `rsplit_once(':')` מתנהג כמו `attachedSlugOfKey`.
- `line_index = segment` תואם ל־`search_result_opener.dart`.
- פורמט הקישור תואם ל־`book_link_builder.dart`.
- PDF מסווג לפני פענוח המפתח.
- ה־fixtures רק מוסיפים שדות.

**בעיות:**
1. **מזהה מקומי בפגיעות אישיות ומצורפות.** ב־`book_id` מופיע עכשיו מספר, וזה המזהה המקומי של המקור האישי או המצורף. לקוח שמעביר אותו ל־`get_text`, `get_links` או `get_commentaries` יקבל בשקט את הספר הרשמי שיש לו אותו מספר. התיאור מזהיר, אבל הקוד לא מונע. מוצע `book_id: null` (כמו קודם) ושדה נפרד, או שגיאה.
2. **הערה לא מדויקת.** הערת התיעוד ב־`search.rs` אומרת ש־`get_text` קורא קישורים של ספרים אישיים ומצורפים. החל מ־#13 הוא דוחה אותם.
3. **ה־slug לא מקודד.** ב־`source=db:<slug>` ה־slug נכתב לא מקודד. האפליקציה מקודדת (`db%3A…`), ו־slug עברי יוצא כ־UTF-8 גולמי. כנראה עדיין נקרא, אבל לא זהה בבייטים.
4. **חסר שדה `library` בפגיעות מצורפות שמוזגו.**

### ‏#13: get_text קורא קישור otzaria://
**באג מאומת (בבדיקה):** בשורה `server.rs:695`, החישוב `limit + line_index.max(0) - start` גולש. עם `line_index = i64::MAX` (גם דרך `?index=9223372036854775807`), build של debug נכשל ב־"attempt to add with overflow" והקריאה לא חוזרת. ב־release החישוב מתעטף ובמקרה נותן תוצאה נכונה. הבאג חדש ב־PR: ב־main יש רק `.max(0)`. תיקון: `saturating_add`, או `limit + (line_index - start)`.

**הבדלים מהמפענח של האפליקציה** (`external_uri_router.dart`, ‏`parseBookLinkSourceParam`), כל אחד אומת בבדיקת יחידה:
- `source=User` ו־`OTZARIA://` נדחים, והאפליקציה לא תלויה ברישיות.
- `?index=abc` נדחה, והאפליקציה פותחת בתחילת הספר.
- `#fragment` לא מוסר.
- `bookId <= 0` מתקבל, והאפליקציה דוחה אותו.
- ה־slug לא עובר `isValidSlug`.

**קטנות:**
- `before` "נאכל" מתוך `limit` כש־limit=200: עם before=40 חוזרות רק 160 שורות מהשורה המבוקשת והלאה, בניגוד ל־"on top of limit".
- `url` גובר בשקט על `book_id` כששניהם נשלחים.

### ‏#14: get_text מסיר ניקוד וטעמים
**נכון.** הקוד הושווה לפונקציות `removeVolwels`, `removeNikudOnly` ו־`removeTeamim` ב־`lib/utils/text/text_manipulation.dart`:
- הטווחים זהים: U+0591–U+05C7. ה־maqaf, ה־paseq וה־`|` הופכים לרווח, וה־meteg מוסר עם הטעמים.
- הטיפול ב־paseq עם רווח לפניו זהה.
- ברירת המחדל זהה: `remove_teamim` הולך אחרי `remove_nikud`.

לא נמצא באג.

## 7. חשדות שלא אומתו
- **fuzzy עם מרחק 2 על מילים קצרות.** `ברא` תואם כמעט כל דבר (448K פגיעות, הראשונות בלי הדגשה רלוונטית). לא בדקתי אם האפליקציה מקטינה את המרחק למילים קצרות. בלי `lexical.db` אי אפשר להשוות.
- **ביצועי fallback של heRef.** סריקת `LIKE '%…%'` מלאה לוקחת 1–2 שניות לכל הפניה שלא נמצאה, על worker הקריאה היחיד. אצווה של `resolve_refs` עם `heref_fallback:true` והרבה הפניות שגויות עלולה לחסום כלים אחרים לזמן ארוך. לא נמדד מעבר לזה.
- **נתיבי Windows.** הם תואמים ל־`app_paths.dart`: `%APPDATA%\otzaria`, ואחריו `%ProgramData%\otzaria` עם `books\seforim.db` ו־`index`. אבל מצב portable של האפליקציה (`otzaria_data` ליד ה־exe) וספרייה שהועברה לנתיב אחר (נשמר ב־Hive) לא מזוהים. זה מתועד ("העבירו `--db`/`--index`").
