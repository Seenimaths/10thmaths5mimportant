# 10th Standard Maths — PowerPoint Interactive Studio & PWA Portal
**தமிழ்நாடு சமச்சீர் கல்வி — 10ஆம் வகுப்பு கணிதம் (பவர்பாயிண்ட் அனிமேஷன் & மதிப்பீட்டுத் தளம்)**

An installable **Progressive Web App (PWA)** for GitHub Pages combining **129 animated step-by-step interactive sums** and **253 official Public Exam Questions (2019–2026, 2M & 5M)** with **Learn & Teach (PowerPoint Animation)** and **Evaluate / Test** modes in **English & தமிழ் வழி**.

## Included Features
- **Learn & Teach (PowerPoint Animation Mode)**: `▶ Play PPT Steps`, `⏭ Next Slide Step`, `🔄 Replay`, speed selector, and flying-term animations across all 6 interactive chapters.
- **Evaluate / Test Mode**: Locks Hints, Show Step, and Full Solution; tracks live Timer, Marks, Accuracy %, and generates a printable/copyable **Student Evaluation Report Card**.
- **Long Division Side Rough-Work Fraction Inputs**: Students type stacked **Numerator / Denominator** (`Num / Den = Ans`) and watch the verified answer fly straight into the Quotient box.
- **Public Exam Bank (2019–2026)**: All 253 bilingual 2-Mark & 5-Mark questions across Chapters 1–8 with dropdown filters.
- **Installable PWA**: Includes `manifest.json`, `sw.js`, `icon-192.png`, and `icon-512.png` so Chrome/Edge immediately shows the **Install App** icon in the address bar and banner once hosted on GitHub Pages!

## Deploy to GitHub Pages (PWA Ready in 3 Steps)
```bash
git init
git add index.html manifest.json sw.js icon-192.png icon-512.png README.md
git commit -m "Deploy 10th Maths PowerPoint Interactive Studio PWA"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo-name>.git
git push -u origin main
```
Enable **Settings → Pages → Branch: `main` / `/root` → Save**. Open `https://<your-username>.github.io/<your-repo-name>/` — the browser address bar will automatically show the **Install App (⊕)** button!
