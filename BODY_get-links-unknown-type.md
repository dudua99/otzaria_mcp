# get_links: סוג קישור לא מוכר מחזיר שגיאה במקום רשימה ריקה

## הבעיה
`get_links` עם סוג שגוי (`connection_type: "BOGUS"`, או טעות כתיב נפוצה כמו `"COMMENTARIES"`) מחזיר
`{"count":0,"links":[]}`. לקוח AI מסיק מזה ש"אין לשורה פירושים". בבדיקה חיה מול v41,
`get_links {"book_id":1,"line_index":2,"connection_type":"BOGUS"}` החזיר `count:0`, ואילו בלי הסינון יש לשורה הזאת עשרות קישורים.
פרמטר לא חוקי אחר באותו כלי (`direction`) כן מחזיר שגיאה.

## שורש הבעיה
מסנן הסוגים נבנה כ־`ct.name IN (...)` עם הערכים שהתקבלו, בלי לבדוק אותם (קומיט cf04258).
שם לא קיים פשוט לא מתאים לאף שורה.

## התיקון
בתחילת `Db::get_links` כל סוג מבוקש נבדק מול טבלת `connection_type`. `SOURCE` הווירטואלי של האפליקציה מותר תמיד.
סוג לא מוכר מחזיר שגיאה: `unknown connection type "X" (see library_info)`. התיקון הוא 11 שורות.

## בדיקות
- קומיט 1 מוסיף את `fixture_tests::unknown_connection_type_is_rejected_not_an_empty_list`, שנכשל לפני התיקון (`expect_err` קיבל `Ok`).
- אחרי התיקון: fmt ו־clippy נקיים. `cargo test --locked -p otzaria-mcp` מסתיים ב־121 עברו ו־0 נכשלו.
- `real_data` מול v41: 9/9.
