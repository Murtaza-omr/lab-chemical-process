# LAB 18 — مختبر هندسة العمليات الكيميائية | Chemical Process Engineering Lab

**MURTAZA ENGINEERING & TECHNOLOGY LABS** · Developer: MURTAZA · **المطور مرتضى / Developer Mortada**

- ▶️ المعاينة الحية | Live preview: https://murtaza-omr.github.io/lab-chemical-process/
- 🧪 المنصة الموحدة | Unified platform: https://murtaza-omr.github.io/murtaza-engineering-labs/
- 🏠 منصة المطور مرتضى | Mortada Platform: https://murtaza-omr.github.io/

## الفكرة | The idea

مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL / English LTR) بحسابات حقيقية في المتصفح،
بلوحة تحكم حية من 14 مؤشراً ومساعد **صابونة AI** يجيب عن بياناتك الحية محلياً
والأسئلة العامة عبر خدمة صابونة — بلا أي حقل مفتاح API.

An interactive bilingual university lab (Arabic RTL / English LTR) with real
in-browser calculations, a live 14-indicator dashboard and the **Sabouna AI**
assistant answering live-data questions locally and general questions via the
Sabouna service — with no API-key field anywhere.

## الوحدات | Modules

1. **حركية المفاعلات** — أرينيوس، تحويل PFR/CSTR/دفعة تحليلي للرتب 0/1/2،
   دامكولر، إنتاج، ارتفاع أدياباتي تقريبي موسوم.
   *Reactor kinetics — Arrhenius, analytical PFR/CSTR/batch conversion for
   orders 0/1/2, Damköhler, production, labelled adiabatic rise.*
2. **وميض بخار–سائل** — بنزين/تولوين بأنطوان وراؤول وراخفورد–رايس، ضغطا
   فقاعة وندى، منحنى y–x.
   *VLE flash — benzene/toluene via Antoine, Raoult and Rachford–Rice,
   bubble/dew pressures, y–x curve.*
3. **التقطير الثنائي** — McCabe–Thiele بدرج مراحل فعلي، Fenske، Rmin من خط q.
   *Binary distillation — McCabe–Thiele with actual stage stepping, Fenske,
   Rmin from the q-line.*
4. **إعادة تدوير وتطهير + سرير محشو** — موازنة حالة مستقرة تحليلية بإغلاق
   موازنة، وهبوط ضغط إرغون مع Rep.
   *Recycle & purge + packed bed — analytical steady-state balance with
   closure check, Ergun pressure drop with Rep.*
5. **CSV أرينيوس** — استيراد `temp_k,k_value` وانحدار ln k مقابل 1/T لاستخراج
   Ea وA وR²؛ عيّنة اصطناعية موسومة.
   *Arrhenius CSV — import `temp_k,k_value`, regress ln k vs 1/T for Ea, A
   and R²; labelled synthetic sample.*

تصدير النتائج CSV/JSON. النماذج المثالية موسومة وحدودها موثقة داخل المختبر —
لا نتيجة قياس حقيقي؛ القياس الوحيد هو CSV الذي تستورده أنت.
Results export to CSV/JSON. Ideal models are labelled with documented limits
inside the lab — no result is a real measurement; the only measurement is a
CSV you import.

## طريقة الاستخدام | How to use

1. افتح المعاينة وابدأ من لوحة التحكم (14 مؤشراً حياً).
   Open the preview and start at the dashboard (14 live indicators).
2. عدّل حرارة المفاعل وEa وراقب PFR مقابل CSTR.
   Edit reactor temperature and Ea; watch PFR vs CSTR.
3. غيّر حرارة/ضغط الوميض وراقب كسر البخار والتراكيب.
   Change flash temperature/pressure; watch vapour fraction and compositions.
4. ارفع الارتجاع R وراقب المراحل تقترب من حد Fenske — تحت Rmin لا حل.
   Raise reflux R; stages approach the Fenske limit — below Rmin, no solution.
5. جرّب التطهير: أقل تطهير = تحويل كلي أعلى وتدفق داخلي أكبر.
   Try purge: less purge = higher overall conversion, larger internal flow.
6. استورد CSV، صدّر النتائج، واسأل صابونة AI عن بياناتك الحية.
   Import a CSV, export results, and ask Sabouna AI about your live data.

## التواصل | Contact

- Instagram: [@hd34](https://instagram.com/hd34)
- Phone / WhatsApp: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المطور مرتضى / Developer Mortada** · MIT License (see `LICENSE`)
