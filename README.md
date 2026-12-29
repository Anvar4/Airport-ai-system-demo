# AeroAI

Aeroportda yoʻlovchilar oqimi, bagaj xavfi va uskunalar holatini tahlil qilish gʻoyasini koʻrsatadigan veb-ilova (demo). Loyiha manzili: [aeroai.uz](https://aeroai.uz)

> Bu demo. Hisob-kitoblar brauzerda formula va namunaviy maʼlumotlar asosida bajariladi: real aeroport tizimiga yoki oʻqitilgan AI modeliga ulanmagan. Roʻyxatdan oʻtish ham faqat `localStorage` da saqlanadi, haqiqiy parol kiritmang.

## Modullar

| Modul | Vazifasi |
|---|---|
| **Q-Simulator** | Yoʻlovchilar soni, postlar va xizmat vaqtiga qarab navbat uzunligi hamda kutish vaqtini hisoblaydi |
| **Risk Analyzer** | Bagaj turi, vazni va tarkibi boʻyicha xavf ballini koʻrsatadi |
| **AI Analytics** | Haftalik yoʻlovchilar oqimi va kechikishlar grafiklari |
| **Smart Maintenance** | Ish soati, harorat va tebranish boʻyicha uskunaning nosozlik xavfini baholaydi |
| **Umumiy hisobot** | Namunaviy hisobot tuzadi va PDF qilib yuklab beradi |

Interfeys 11 tilda: oʻzbek, rus, ingliz, qozoq, tojik, turk, turkman, qirgʻiz, fors, fransuz va nemis. Yorugʻ va tungi rejim bor.

## Texnologiyalar

React 19, Vite, Tailwind CSS 4, Framer Motion, Recharts, i18next, jsPDF, html2canvas

## Ishga tushirish

```bash
git clone https://github.com/Anvar4/Airport-ai-system-demo.git
cd Airport-ai-system-demo
npm install
npm run dev
```

| Buyruq | Vazifasi |
|---|---|
| `npm run build` | Loyihani `dist/` ga yigʻadi |
| `npm run preview` | Yigʻilgan versiyani koʻrsatadi |
| `npm run lint` | ESLint tekshiruvi |

## Tuzilishi

```text
src/
|- components/
|  |- analyzer/    # Risk, analitika, texnik xizmat va hisobot modullari
|  |- sections/    # Bosh sahifa va maʼlumot boʻlimlari
|  |- simulator/   # Navbat simulyatori
|  |- ui/          # Umumiy komponentlar
|- context/        # Kirish holati va mavzu
|- i18n.js         # Tarjimalar
```

Toʻliq talablar: [AeroAI_Texnik_Topshiriq_TZ.txt](AeroAI_Texnik_Topshiriq_TZ.txt)
