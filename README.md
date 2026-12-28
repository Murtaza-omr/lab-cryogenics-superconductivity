# LAB 48 — مختبر هندسة التبريد العميق والموصلية الفائقة | Cryogenic Engineering & Superconductivity Lab

**MURTAZA ENGINEERING & TECHNOLOGY LABS** · Developer: MURTAZA · المطور مرتضى / Developer Mortada

- المعاينة / Preview: https://murtaza-omr.github.io/lab-cryogenics-superconductivity/
- المستودع / Repository: https://github.com/Murtaza-omr/lab-cryogenics-superconductivity
- المنصة الموحدة / Unified labs platform: https://murtaza-omr.github.io/murtaza-engineering-labs/
- منصة المطور مرتضى / Developer Mortada platform: https://murtaza-omr.github.io/

## العربية

مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL / إنجليزي LTR) في صفحة واحدة `index.html` بلا مكتبات خارجية. لوحة تحكم بارزة بـ18 مؤشراً محسوباً حياً من مدخلات الوحدات، رسم COP مقابل حرارة الخزان البارد بمحاور موسومة، سجل أحداث، مساعدة صابونة AI (كرة حمراء بعينين تتبعان المؤشر/اللمس؛ إجابات محلية من البيانات الحية وأسئلة عامة عبر نقطة صابونة، بلا أي حقل مفتاح API)، وتصدير CSV/JSON.

### الوحدات

1. **ثلاجة كارنو والمراحل** — COPc = Tc/(Th−Tc)، COP فعلي بكفاءة نسبية ηrel لكل مرحلة على حدة، نموذج مرحلتين عبر Tm (ومرحلة واحدة مسمّاة عند خروج Tm)، قدرة إدخال وحرارة مرفوضة وFOM.
2. **تسرب حرارة الديوار والتبخر** — توصيل دعامات kAΔT/L، إشعاع سطوح/دروع متساوية ε: σA(Th⁴−Tc⁴)/[(N+1)(2/ε−1)] (N صحيح)، غاز مبسّط بمساحة Arad، تبديل السائل يزامن Tc وانحراف >2K يُحذَّر، نفاد خطي بلا heel/ullage، k ثابتة بلا k(T)، تبخر كتلي/حجمي يومي لسوائل N2/He/H2/O2 بخصائص تقريبية موسومة، وزمن نفاد المخزون.
3. **عزل MLI** — حرارة بموصلية فعالة keff يختارها المستخدم ومقارنة سماكتين بkeff نفسها (flux_t1/R_t1/Q1 صريحة)، مستقلة عن الديوار؛ keff لا يمثل كل الظروف.
4. **الإسالة وجول–طومسون (Linde مبسّط موسوم)** — كسر سائل بتعريفات دقيقة (h1 قبل JT، h2 بخار رجوع خارج المجدد، hf/hg عند الفاصل، مرجع واحد)؛ اتساق h2≥hg وqcold>0 وإلا أُبطلت المخرجات (افتراضي h2=210)، عمل متساوي حرارة بكفاءة متساوية حرارة RT·ln(p2/p1)/ηiso يضغط كل التغذية، طاقة نوعية لكل كغ سائل.
5. **المبادل/المجدد ε-NTU** — صيغ صحيحة للمتعاكس والمتوازي والمتوازن Cr=1، Q ودرجات خروج وLMTD (تقارب صفري مفسَّر ومحذَّر).
6. **الموصل الفائق والمغناطيس** — مواد تقريبية موسومة (NbTi Tc≈9.2K، Nb3Sn Tc≈18K، YBCO Tc≈92K) أو مخصص، هامش إلى Tc لا Tcs، Bc2(T)=Bc2(0)[1−(T/Tc)²] تقريب موسوم، Jc خطي بمقياس Jc0 عند T=0/B=0 ومقطع موصل فائق وحده وIc تقريبي، B/L/I مستقلة وتعديل يدوي→مخصص، طاقة ½LI² وكثافة B²/(2μ0)؛ تحذير الانهيار مؤشر خطر لا تنبؤ.
7. **التبريد الابتدائي** — طاقة m·cp,avg·ΔT وزمن بقدرة صافية متوسطة واستهلاك LN2 تقريبي (ηuse كسر كامنة نافع؛ افتراضي 77.4K ودون 77.36K تُبطل الكمية)؛ cp يتغير بقوة مع الحرارة.
8. **بيانات تبريد CSV صارمة** — `time_s,temp_K` فقط، رفض غير العشري (hex)/السالب/المكرر/غير المتزايد/أقل من 3 أو أكثر من 5000/خارج (0,400] K وTbath فارغة بأرقام أسطر حقيقية، ملاءمة ممركزة حول t0 (A عند t0)، Tbath مفترضة، RMSE ورسم مقصوص مع خط Tbath. العينة الافتراضية اصطناعية موسومة.

### طريقة الاستخدام خطوة بخطوة

1. افتح رابط المعاينة؛ بدّل اللغة من الزر أعلى البطل إن شئت.
2. راقب لوحة التحكم: 18 مؤشراً حياً ورسم COP وسجل أحداث.
3. عدّل مدخلات أي وحدة (كل مدخل موسوم بوحدته؛ النطاقات مفروضة بالكود وتُظلَّل المخالفة) فتتحدث المخرجات واللوحة فوراً؛ القيم خارج النطاق تُظلَّل بالأحمر مع تحذير ثنائي اللغة.
4. في وحدة الديوار اختر السائل؛ في المبادل اختر نوع الجريان؛ في الموصل الفائق اختر المادة ثم عدّل قيمها إن شئت.
5. الصق بيانات تبريد CSV في الوحدة 8 أو حمّل العينة الاصطناعية الموسومة، واضبط Tbath.
6. اسأل صابونة AI (الكرة الحمراء) عن قيم اللوحة والوحدات محلياً، أو سؤالاً عاماً فيذهب لخدمة صابونة مع رسالة صادقة عند الفشل.
7. صدّر النتائج CSV أو JSON من قسم التصدير (مدخلات ومخرجات ووحدات ومصدر وصلاحية لكل قيمة وتحذيرات وعلم اصطناعية وTbath دائماً وثوابت وA ملاءمة؛ النقاط الخام غير مضمنة موثقاً).

### حدود النموذج (بارزة)

نماذج تعليمية مبسطة موسومة فقط — **ليست تصميم سلامة أو أوعية ضغط أو أنظمة أكسجين/هيدروجين أو حماية مغناطيس، ولا تنبؤ انهيار (quench)**. خصائص السوائل والموصلات تقريبية؛ صيغة سطوح/دروع متساوية ε ومعامل الغاز المتبقي وkeff وcp المتوسط تبسيطات تتغير مع الظروف؛ إنثالبيات الإسالة مدخلات مستخدم؛ Bc2(T) وJc تقريبات تعليمية. المراجع: Barron؛ Timmerhaus & Flynn؛ بيانات NIST الثرموفيزيائية (WebBook) وبرنامج NIST Cryogenics؛ Tinkham؛ Incropera. التفاصيل: [docs/MODEL_NOTES.md](docs/MODEL_NOTES.md) والمراجع: [docs/REFERENCES.md](docs/REFERENCES.md) والرخصة: [LICENSE](LICENSE).

### التواصل

Instagram [@hd34](https://instagram.com/hd34) · [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

المطور مرتضى / Developer Mortada — رخصة MIT (انظر [LICENSE](LICENSE)).

---

## English

A bilingual (Arabic RTL / English LTR) interactive university lab in a single `index.html` with no external libraries. A prominent dashboard with 18 live computed indicators, a labelled-axes COP-versus-cold-temperature chart, an event log, the Sabouna AI assistant (red ball whose eyes follow pointer/touch; local answers from live data and general questions via the Sabouna endpoint, never an API-key field), and CSV/JSON export.

### Modules

1. **Carnot refrigerator & staging** — COPc = Tc/(Th−Tc), actual COP at relative efficiency ηrel per stage, two-stage model through Tm (labelled single-stage if Tm leaves range), input power, rejected heat, FOM.
2. **Dewar heat leak & boil-off** — support conduction kAΔT/L, equal-ε surfaces/shields radiation σA(Th⁴−Tc⁴)/[(N+1)(2/ε−1)] (whole-number N), simplified gas over Arad, fluid switch syncs Tc with >2 K deviation warned, linear depletion no heel/ullage, constant k no k(T), daily mass/volume boil-off for N2/He/H2/O2 with labelled approximate properties, inventory depletion time.
3. **MLI insulation** — heat at a user-chosen effective conductivity keff, two-thickness comparison at same keff (explicit flux_t1/R_t1/Q1), independent of dewar; keff does not represent all conditions.
4. **Liquefaction & Joule–Thomson (labelled simplified Linde)** — liquid fraction with precise definitions (h1 before JT, h2 return vapour leaving recuperator, hf/hg at separator, one reference); consistency h2≥hg and qcold>0 or outputs invalidated (default h2=210), isothermal work RT·ln(p2/p1)/ηiso compressing all feed, specific energy per kg liquid.
5. **Exchanger/recuperator ε-NTU** — correct counterflow, parallel-flow and balanced Cr=1 relations, Q, outlet temperatures, LMTD (zero approach explained/warned).
6. **Superconductor & magnet** — labelled approximate materials (NbTi Tc≈9.2 K, Nb3Sn Tc≈18 K, YBCO Tc≈92 K) or custom, margin to Tc not Tcs, labelled Bc2(T)=Bc2(0)[1−(T/Tc)²], linear Jc with Jc0 T=0/B=0 scale, superconductor-only area, approximate Ic, independent B/L/I, manual edit→custom, stored energy ½LI² and density B²/(2μ0); the quench warning is a risk indicator, not a prediction.
7. **Cooldown** — energy m·cp,avg·ΔT, time at average net power, approximate LN2 use (ηuse useful latent fraction; default 77.4 K, below 77.36 K quantity invalidated); cp varies strongly with temperature.
8. **Strict cooldown CSV** — `time_s,temp_K` only; rejects non-plain-decimal (hex)/negative/duplicate/non-increasing/fewer than 3 or >5000/outside (0,400] K and empty Tbath with real line numbers; fit centred on t0 (A at t0), Tbath assumed, RMSE, clipped chart with Tbath line. The default sample is labelled synthetic.

### How to use, step by step

1. Open the preview link; switch language with the hero button if you wish.
2. Watch the dashboard: 18 live indicators, COP chart, event log.
3. Edit any module's inputs (each labelled with unit; ranges enforced in code, violations highlighted); outputs and dashboard update immediately; out-of-range values are highlighted red with a bilingual warning.
4. Choose the cryogen in the dewar module, flow arrangement in the exchanger, and material in the superconductor module (then edit its values if you wish).
5. Paste cooldown CSV in module 8 or load the labelled synthetic sample, and set Tbath.
6. Ask Sabouna AI (the red ball) about dashboard/module values locally, or a general question, which goes to the Sabouna service with an honest message on failure.
7. Export results as CSV or JSON from the export section (inputs, outputs, units, source, per-value validity, warnings, synthetic flag and Tbath always, constants and fit A; raw points documented as excluded).

### Model limits (prominent)

Labelled simplified educational models only — **not safety, pressure-vessel, oxygen/hydrogen-system or magnet-protection design, and no quench prediction**. Cryogen and superconductor properties are approximate; the equal-ε surfaces/shields formula, residual-gas coefficient, keff and average cp are condition-dependent simplifications; liquefaction enthalpies are user inputs; Bc2(T) and Jc are educational approximations. References: Barron; Timmerhaus & Flynn; NIST thermophysical data (WebBook) and NIST Cryogenics programme; Tinkham; Incropera. Details: [docs/MODEL_NOTES.md](docs/MODEL_NOTES.md); references: [docs/REFERENCES.md](docs/REFERENCES.md); license: [LICENSE](LICENSE).

### Contact

Instagram [@hd34](https://instagram.com/hd34) · [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

Developer Mortada / المطور مرتضى — MIT license (see [LICENSE](LICENSE)).
