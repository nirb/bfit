# bfit — אימון Calisthenics

אתר סטטי בעמוד יחיד (עברית, RTL), 17 דקות, בלי ציוד, מותאם לגיל 50+.
מתארח ב־Cloudflare Pages בפרויקט `instinct-fit`, כתובת: https://fit.bejeranos.com

## מבנה
- `index.html` — כל האפליקציה: HTML/CSS/JS מוטמעים, 33 שלבי אימון, תפריט התאמה אישית (סיבובים, הכללת תרגילים, משכים), טיימר, ספירה לאחור.
- `img/{id}.mp4` — סרטון אנימציה בלולאה לכל תרגיל (540×540, בלי שמע). מזהים: walk, shoulder, hip, neck, knee, squat, pushup, bridge, birddog, calf, plank, catcow, thread, child, hipflex, ham, hamL, chest, breath, rest.
- `img/{id}-0.webp` — פוסטר לכל תרגיל.
- `manifest.webmanifest`, `sw.js` (מטמון `bfit-v47` — להעלות גרסה בכל עדכון נכסים), `icons/` — PWA.

## פריסה
עם Wrangler:
```sh
npx wrangler pages deploy . --project-name=instinct-fit --branch=main
```
לתצוגה מקדימה: `--branch=bfit-new-animations` (או כל שם ענף שאינו main).
