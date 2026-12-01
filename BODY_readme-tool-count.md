# README: 15 כלים (כולל resolve_refs) ולא 14

## הבעיה
הכותרת ב־README היא "## כלים (14)", וטבלת הכלים לא כוללת את `resolve_refs`. אבל `tools/list` מחזיר 15 כלים
(בדקתי בהרצה חיה). בנוסף, הטקסט אומר ש־`schema_version` הוא "32 היום", ובספרייה v41 הערך הוא 41.

## שורש הבעיה
`resolve_refs` נוסף בקומיט 8b2e4ce (PR #10, "feat(mcp): resolve references in cooperative batches").
הוא תועד בפסקה מתחת לטבלה, אבל מספר הכלים והטבלה לא עודכנו.

## התיקון
- הכותרת מעודכנת ל־"כלים (15)" ונוספה שורה ל־`resolve_refs` בטבלה.
- "32 היום" הוחלף ב־"למשל 41 בספרייה v41".

## בדיקות
- קומיט 1 מוסיף את `server::readme_tests::readme_tool_table_lists_every_tool`. הבדיקה משווה את ה־README ל־`tool_router().list_all()`, ונכשלה לפני התיקון ("README must say \"## כלים (15)\"").
- אחרי התיקון: fmt ו־clippy נקיים. `cargo test --locked -p otzaria-mcp` מסתיים ב־121 עברו ו־0 נכשלו.
