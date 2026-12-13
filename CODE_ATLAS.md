# DavLauncher · משגר קיצורים

[תיקיות מימוש](.github/code-atlas/MODULES.md) · [עץ מלא](.github/code-atlas/TREE.txt) · [מפתח נתיבים](.github/code-atlas/paths.tsv) · [הצהרות נבחרות](.github/code-atlas/symbols.tsv)

**בחירת גרסה** · המדריך להלן מתייחס לענף ברירת המחדל `main`. לפני עריכה השוו את ענף העבודה ואת מזהה הגרסה. המפה מתעדת את מבנה הפרויקט ואינה מעניקה הרשאות כתיבה.

**davidpovarsky/Shortcut-launcher** · [עץ הגרסה](https://github.com/davidpovarsky/Shortcut-launcher/tree/e9a605a9370d8414dda226e5742108b4bb009221/) · 90 נתיבים

`main` · `e9a605a9370d8414dda226e5742108b4bb009221`

מקור ההשוואה — אין מקור השוואה במרשם. בדקו היסטוריית Git, קוד מיובא ותלויות לפני עריכה.

## משימה לדוגמה · עריכת פרופיל משגר

| תפקיד | מקום בעץ | דוגמה או הצהרה | השוואת הדוגמה |
|---|---|---|---|
| מודלים | [`Sources/Shared/Models`](https://github.com/davidpovarsky/Shortcut-launcher/tree/e9a605a9370d8414dda226e5742108b4bb009221/Sources/Shared/Models) | [`Sources/Shared/Models/LauncherTint.swift`](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/Shared/Models/LauncherTint.swift) [LauncherTint](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/Shared/Models/LauncherTint.swift#L4) | אין מקור להשוואה |
| מסך עריכה | [`Sources/App/Views/LauncherEditorView.swift`](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/App/Views/LauncherEditorView.swift) | ↩ [LauncherEditorView](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/App/Views/LauncherEditorView.swift#L3) | אין מקור להשוואה |
| שמירה | [`Sources/Shared/Storage`](https://github.com/davidpovarsky/Shortcut-launcher/tree/e9a605a9370d8414dda226e5742108b4bb009221/Sources/Shared/Storage) | [`Sources/Shared/Storage/SharedLauncherStore.swift`](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/Shared/Storage/SharedLauncherStore.swift) [SharedLauncherStore](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/Shared/Storage/SharedLauncherStore.swift#L3) | אין מקור להשוואה |
| פעולות | [`Sources/Shared/Intents`](https://github.com/davidpovarsky/Shortcut-launcher/tree/e9a605a9370d8414dda226e5742108b4bb009221/Sources/Shared/Intents) | [`Sources/Shared/Intents/LauncherEntity.swift`](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/Shared/Intents/LauncherEntity.swift) [LauncherEntity](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/Shared/Intents/LauncherEntity.swift#L4) | אין מקור להשוואה |
| בדיקות | [`Tests/DavLauncherTests/LauncherProfileTests.swift`](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Tests/DavLauncherTests/LauncherProfileTests.swift) | ↩ [LauncherProfileTests](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Tests/DavLauncherTests/LauncherProfileTests.swift#L4) | אין מקור להשוואה |

בדקו שמירה, טעינה והפעלת אותו פרופיל דרך ווידג׳ט. השאירו קוד משותף מחוץ לשכבת המסכים.

## איפה משלבים שינוי

| תפקיד | מקום בעץ | דוגמה או הצהרה | השוואת הדוגמה |
|---|---|---|---|
| כניסת יישום | [`Sources/App/DavLauncherApp.swift`](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/App/DavLauncherApp.swift) | ↩ [DavLauncherApp](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/App/DavLauncherApp.swift#L4) | אין מקור להשוואה |
| רכיבים | [`Sources/App/Views/Components`](https://github.com/davidpovarsky/Shortcut-launcher/tree/e9a605a9370d8414dda226e5742108b4bb009221/Sources/App/Views/Components) | [`Sources/App/Views/Components/LauncherRowView.swift`](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/App/Views/Components/LauncherRowView.swift) [LauncherRowView](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/App/Views/Components/LauncherRowView.swift#L3) | אין מקור להשוואה |
| הצגה משותפת | [`Sources/Shared/Presentation`](https://github.com/davidpovarsky/Shortcut-launcher/tree/e9a605a9370d8414dda226e5742108b4bb009221/Sources/Shared/Presentation) | [`Sources/Shared/Presentation/LauncherTint+SwiftUI.swift`](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/Shared/Presentation/LauncherTint%2BSwiftUI.swift) [LauncherTint](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/Shared/Presentation/LauncherTint%2BSwiftUI.swift#L3) | אין מקור להשוואה |
| ווידג׳טים | [`Sources/Widgets`](https://github.com/davidpovarsky/Shortcut-launcher/tree/e9a605a9370d8414dda226e5742108b4bb009221/Sources/Widgets) | [`Sources/Widgets/DavLauncherWidgetsBundle.swift`](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/Widgets/DavLauncherWidgetsBundle.swift) [DavLauncherWidgetsBundle](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/Widgets/DavLauncherWidgetsBundle.swift#L5) | אין מקור להשוואה |

הטבלה מתארת סדר בדיקה מומלץ. הדוגמאות בתיקיות הן נקודות עיון. התאימו את השינוי למחלקה או לממשק הקיימים לאחר בדיקת הקריאות והבעלות.

## לפני כתיבה ובדיקות

1. בדקו את הענף ואת השינויים המקומיים. קראו את הוראות המאגר והוראות התיקיות החלות על הקובץ. [`AGENTS.md`](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/AGENTS.md)
2. השוו את שורות היעד למקור ולהיסטוריה. שמרו את קוד המקור ואת החוזים הקיימים. הרחבה מקומית שייכת לשכבת הפורק. נתיב חדש או שונה אינו הוכחת בעלות.
3. ודאו שהקובץ נכלל ביעד, בחבילה או ברישום הנכון. אתרו את הוראות הבנייה במאגר ובצרכן.
4. התחילו בבדיקה הקרובה לפעולה, שחזרו את המקרה המקורי והוסיפו מקרה גבול. [`Tests/DavLauncherTests/LauncherProfileTests.swift`](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Tests/DavLauncherTests/LauncherProfileTests.swift)
5. ודאו שההפרש כולל רק את השינוי שלכם. תעדו גרסה, קבצים ובדיקות בפועל.

```sh
git status --short --branch
git rev-parse HEAD
git log -5 --oneline -- "Sources/Shared/Models"
git diff --check
```

## עץ ברמה העליונה

```text
  .github/  (3)
  AGENTS.md
  Assets.xcassets/  (15)
  Config/  (5)
  Resources/  (4)
  Sources/  (38)
  Tests/  (1)
  docs/  (4)
  scripts/  (13)
```

## אינדקס לפי שמות ונתיבים

| סוג משוער | כמות | דוגמאות |
|---|---:|---|
| בנייה וכלים | 21 | [`project.yml`](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/project.yml) · [`scripts/_common.sh`](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/scripts/_common.sh) |
| מימוש נוסף | 4 | [`Sources/App/DavLauncherApp.swift`](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/App/DavLauncherApp.swift) · [`Sources/App/AppDelegate.swift`](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/App/AppDelegate.swift) |
| מודלים וחוזים | 6 | [`Sources/Shared/Models/LauncherTint.swift`](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/Shared/Models/LauncherTint.swift) · [`Sources/Shared/Models/LauncherProfile.swift`](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/Shared/Models/LauncherProfile.swift) |
| מסכים ותצוגה | 9 | [`Sources/App/Views/LauncherEditorView.swift`](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/App/Views/LauncherEditorView.swift) · [`Sources/Shared/Presentation/LauncherTint+SwiftUI.swift`](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/Shared/Presentation/LauncherTint%2BSwiftUI.swift) |
| ניווט ופעולות | 9 | [`Sources/Shared/Intents/LauncherEntity.swift`](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/Shared/Intents/LauncherEntity.swift) · [`Sources/Shared/Intents/ResetLauncherIntent.swift`](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/Shared/Intents/ResetLauncherIntent.swift) |
| מצב ובקרים | 3 | [`Sources/Shared/Models/LauncherState.swift`](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/Shared/Models/LauncherState.swift) · [`Sources/Shared/Storage/SharedLauncherStore.swift`](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/Shared/Storage/SharedLauncherStore.swift) |
| רכיבי ממשק | 4 | [`Sources/Widgets/DavLauncherWidgetsBundle.swift`](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/Widgets/DavLauncherWidgetsBundle.swift) · [`Sources/Widgets/Controls/LauncherControl.swift`](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/Widgets/Controls/LauncherControl.swift) |
| שירותים וגישור | 3 | [`Sources/Shared/Services/LauncherError.swift`](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/Shared/Services/LauncherError.swift) · [`Sources/Shared/Services/NotificationService.swift`](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Sources/Shared/Services/NotificationService.swift) |
| בדיקות | 2 | [`Tests/DavLauncherTests/LauncherProfileTests.swift`](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/Tests/DavLauncherTests/LauncherProfileTests.swift) · [`scripts/test.sh`](https://github.com/davidpovarsky/Shortcut-launcher/blob/e9a605a9370d8414dda226e5742108b4bb009221/scripts/test.sh) |

העץ משקף את גרסת המקור שלפני הוספת המדריך. הסיווג האוטומטי הוא כלי איתור. סימוני ההצהרות נלקחו מסריקה טקסטואלית של קובצי מפתח לפי מזהה Git. היקף הבדיקות במדריך הוא המלצה בלבד.
