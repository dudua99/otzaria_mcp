# get_text: מגבלת ההעתקה של האפליקציה בספר מוגן (book_protection)

## הבעיה
בספרייה v41 יש טבלה `book_protection` (48 ספרים, רמות 1–2) שבה המו"ל מגביל את השימוש בספר.
האפליקציה (`lib/book_protection/models/book_protection.dart`, קומיט 2abdaf838) מגבילה ספר מוגן
(`level >= 1`) ל־`copySegmentLimit = 40` שורות לכל העתקה, וברמה 2 גם הדפסה וייצוא PDF.
ה־MCP מתעלם מהטבלה לגמרי. `get_text` מחזיר עד 200 שורות בקריאה אחת וגם לא מציין שהספר מוגן.

בבדיקה חיה מול v41: `get_text {"book_id":7540,"limit":200}` (חידושי הראה על עבודה זרה, `level=2`)
החזיר 200 שורות (כ־189KB) בלי שום ציון הגבלה.

## שורש הבעיה
`get_text` נוסף בקומיט cf04258 ("mcp: read library v32 (schema 6) ...") עם `limit.clamp(1, 200)`.
טבלת `book_protection` נוספה לספרייה ולאפליקציה אחר כך, ושכבת ה־DB לא בודקת אותה (`Caps` לא מכיר אותה).

## התיקון
- `Caps.book_protection` מזהה את הטבלה. מסד בלי הטבלה מתנהג כמו קודם.
- ב־`Db::get_text`: אם לספר יש `level > 0`, ה־limit מוגבל ל־40, וה־`next_line_index` ממשיך לעבוד לדפדוף.
- התשובה כוללת את `protection_level`, ורק בספר מוגן.
- תיאור הכלי וה־README מעודכנים.

## בדיקות
- קומיט 1 מוסיף את `fixture_tests::protected_book_text_is_limited_like_the_apps_copy_limit`, שנכשל לפני התיקון (`left: 60, right: 40`).
- אחרי התיקון: `cargo fmt --check` ו־`clippy -D warnings` נקיים. `cargo test --locked -p otzaria-mcp` מסתיים ב־121 עברו ו־0 נכשלו (lib 73).
- `real_data` מול seforim.db v41: 9/9.

## הערה
זו החלטת מדיניות: ה־MCP הוא ערוץ שמוציא טקסט מהקורא, ולכן הוא דומה להעתקה. אם רוצים, אפשר להחיל
את אותה מגבלה גם על `get_commentaries` (`commentary_copy_guard` באפליקציה) ולהציג את באנר המו"ל
(`book_banner`/`banner`) ב־`get_book_info`. התיקון הזה נשאר מינימלי.
