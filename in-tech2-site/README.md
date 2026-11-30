# עדכון 30.11.2026 — הדף עבר ל-Vercel והטופס כבר לא שולח ל-Make

- **כתובת חיה:** https://in-tech2-site.vercel.app (פריסה: `vercel deploy --prod` מתוך התיקייה; `vercel.json` עם `cleanUrls` כדי ש-`/thank-you` יעבוד).
- **הטופס שולח ל-** `https://webinarhasifamail0.vercel.app/api/intech-lead` (השרת של טק-קריירה, ריפו webinar-mailer-tech-career). הליד נכנס ללוח המועמדים הראשי, קבוצה "מתעניינים באינטק", ומקבל מייל 0 מ-intech@. **ה-webhook של Make כבר לא בשימוש בדף הזה.**
- **צ'קבוקסים:** `exp-consent` (חובה, חוסם שליחה) ו-`exp-marketing` (רשות). שניהם נשלחים כ-`consentUpdates` / `consentMarketing` / `consentAt`.
- **וואטסאפ:** 972546977407 (מאיה), במקום מספר הדמה.
- **התוכן גנרי:** הוסרו כל התאריכים ותיאורי "הסדרה הקרובה", וכפתור "הוספה ליומן" בעמוד התודה מוסתר.
- **הכתובת הישנה (in-tech2.netlify.app)** עדיין מציגה את הגרסה הישנה ושולחת ל-Make. כדאי להפנות אותה לכתובת החדשה.

---

# in-tech2 – דף הנחיתה של InTech (הגרסה החיה)

זה ה-build המדויק שעלה ל-https://in-tech2.netlify.app/ (Next.js static export).
כדי להעלות ל-Netlify, גוררים את כל התיקייה הזו (Drag & Drop).

## חשוב: התיקונים האלה חייבים להיכנס לקוד המקור

כל העלאה של build חדש מקוד המקור הנוכחי מוחקת את התיקונים, והלידים מפסיקים להגיע ל-Monday.
התיקונים בוצעו ישירות על ה-build. הקבצים הרלוונטיים הם `_next/static/chunks/778-*.js` (הטופס), `index.html` ו-`thank-you.html`:

1. **שליחת הטופס:** במקום `/api/submit` (שלא קיים ב-Netlify), הטופס שולח POST JSON ל-Make webhook:
   `https://hook.us1.make.com/uxo3e7wtbd5twdw5kajta3pyahkfqq3d`
   ה-webhook מעביר את הליד ללוח Monday.
2. **registration-status:** הבדיקה של `/api/registration-status` הוסרה, והטופס תמיד פתוח.
3. **UTM:** הטופס מעביר `utm_source` / `utm_medium` / `utm_campaign` מה-URL. אם אין UTM, הוא מזהה instagram/facebook לפי user-agent, referrer ו-fbclid. ברירת המחדל היא `website` / "תוכנית חשיפה אינטק".
4. **שדות:** כל 6 השדות הם חובה, והטופס שולח גם `birthDate` וגם `education`.
5. **Meta Pixel:** הפיקסלים 856657836799520 ו-1741483466914006 שולחים אירוע Lead. לפני המעבר ל-`/thank-you` יש השהיה של 400ms, כדי ששני הפיקסלים יספיקו לשלוח.
6. **כרטיס "לשיחה עם האפליקציה":** הכרטיס מוביל ל-`#lead-form`, וכל הכרטיס לחיץ.

הפס "X מתוך 25 מקומות" קורא ל-`/api/spots-count` ומוסתר. זה בכוונה, כי אין מגבלת מקומות.
