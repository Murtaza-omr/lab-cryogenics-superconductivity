# Model Notes — LAB 48 Cryogenic Engineering & Superconductivity Lab

ملاحظات النماذج وحدودها لكل وحدة. / Per-module model notes and limits.
المطور مرتضى / Developer Mortada · MURTAZA ENGINEERING & TECHNOLOGY LABS

**Overall boundary / الحد العام:** Educational, labelled, simplified models only.
Not safety design, pressure-vessel design, oxygen/hydrogen-system design,
magnet-protection design, or quench prediction. / نماذج تعليمية مبسطة موسومة
فقط — ليست تصميم سلامة أو أوعية ضغط أو أنظمة أكسجين/هيدروجين أو حماية
مغناطيس، ولا تنبؤ انهيار.

## 1. Carnot refrigerator & staging / ثلاجة كارنو والمراحل
- COPc = Tc/(Th−Tc) is the exact reversible bound between two reservoirs
  (temperatures in kelvin). Actual COP uses ηrel applied explicitly per stage;
  the two-stage cascade rejects stage-1 heat into stage 2 at Tm.
- Limits: real cryocoolers have regenerator losses, pressure drops, finite
  heat-exchanger ΔT and load-dependent ηrel; ηrel is an input, not a
  prediction. FOM = COPact/COPc.
- حد كارنو دقيق للانعكاسي؛ الكفاءة النسبية مدخل مستخدم لا تنبؤ، والخسائر
  الحقيقية (مجدد، هبوط ضغط، فروق حرارة مبادلات) غير ممثلة.

## 2. Dewar heat leak & boil-off / تسرب الديوار والتبخر
- Support conduction Q = kAΔT/L assumes constant k, no k(T) integral (real k(T) varies strongly
  at cryogenic temperatures; use an integrated mean k for real work).
- Radiation Qrad = σA(Th⁴−Tc⁴)/[(N+1)(2/ε−1)]: standard equal-emissivity
  surfaces/shields formula, ε per surface/shield, N whole. Defaults:
  Qrad≈0.533 W, Qtot≈0.579 W, boil-off≈0.311 L/day, depletion≈160.8 d.
  Fluid switch syncs Tc to boiling point; deviation >2 K warned (O2 error).
  Linear depletion, no heel/ullage; vent near atm, not sealed: H2 flammable,
  O2 enriching, asphyxiation risk. Real MLI
  performance is governed by layer density, vacuum and compression (module 3).
- Residual gas Q = α·Arad·p·ΔT (gas area = Arad) is a deliberately simplified user-coefficient
  model, not free-molecular/transition-regime theory; poor vacuum can carry
  far more heat.
- Cryogen properties are labelled approximations at ~1 atm: N2 bp 77.36 K,
  hfg ≈ 199 kJ/kg, ρ ≈ 808 kg/m³; He 4.22 K, ≈20.9 kJ/kg, ≈125 kg/m³;
  H2 20.27 K, ≈446 kJ/kg, ≈71 kg/m³; O2 90.19 K, ≈213 kJ/kg, ≈1141 kg/m³.
  Boil-off assumes all leaked heat vaporises liquid at constant hfg.
- التوصيل بموصلية ثابتة، عامل الدروع تقريب متساوي الانبعاثية، الغاز المتبقي
  مبسّط بمعامل مستخدم، وخصائص السوائل تقريبية موسومة عند ضغط جوي تقريباً.

## 3. MLI / العزل متعدد الطبقات
- Q = keff·A·ΔT/t with user keff. keff is not a material constant: it depends
  on boundary temperatures, layer density, vacuum pressure, seams and
  mechanical compression, and typically degrades sharply with poor vacuum or
  over-compression. The two-thickness comparison explicitly uses the same keff (flux_t1/R_t1/Q1 named); independent of dewar, not added to it; implausible keff/Q and negative direction warned.
- keff ليست ثابت مادة وتتغير مع الفراغ وكثافة الطبقات والحرارة والضغط
  الميكانيكي؛ المقارنة تفترض keff نفسها.

## 4. Liquefaction & Joule–Thomson / الإسالة وجول–طومسون
- Liquid fraction y = (hg−h1)/(hg−hf) from an adiabatic JT flash enthalpy
  balance, requiring hf ≤ h1 ≤ hg. h1 before JT valve, h2 return vapour leaving
  recuperator warm end, hf/hg saturated at separator, one reference;
  user-entered, no real-fluid values. qcold = h2−h1. Consistency h2≥hg and
  qcold>0 else y/wLiq/kgKwh invalidated (default h2=210). Isenthalpic
  throttling; leak/pressure-drop/recuperator losses neglected; no JT
  inversion check; y=100%, tiny ratio, huge qcold/w warned.
- Compression work w = R·T·ln(p2/p1)/ηiso is labelled ideal isothermal work
  (η isothermal efficiency; w/y compresses all feed; high-pressure warning
  is not a safety assessment);
  real multistage compression with intercooling, pressure drops and expander
  (Claude) cycles differ. Energy per kg liquid = w/y.
- كسر السائل من موازنة إنثالبي بمدخلات مستخدم بلا قيم سائل حقيقي؛ عمل الضغط
  مثالي متساوي الحرارة موسوم.

## 5. Exchanger ε-NTU / المبادل
- Standard effectiveness–NTU relations: counterflow
  ε = [1−exp(−NTU(1−Cr))]/[1−Cr·exp(−NTU(1−Cr))], balanced Cr=1:
  ε = NTU/(1+NTU); parallel ε = [1−exp(−NTU(1+Cr))]/(1+Cr).
  Q = ε·Cmin·(Th,in−Tc,in); outlets from energy balances; LMTD from terminal
  differences (zero approach explained/warned, infinite area, no silent dash). Assumes constant capacity rates, constant UA, no phase change,
  no external loss, no axial conduction (important in cryogenic recuperators).
- صيغ قياسية صحيحة؛ تفترض سعات وUA ثابتة وبلا تغير طور أو فقد أو توصيل محوري.

## 6. Superconductor & magnet / الموصل الفائق والمغناطيس
- Labelled approximate Tc: NbTi ≈ 9.2 K, Nb3Sn ≈ 18 K, YBCO ≈ 92 K;
  Bc2(0) and Jc0 defaults are editable approximations, not datasheet values.
- Bc2(T) = Bc2(0)[1−(T/Tc)²] is a parabolic educational approximation.
- Jc ≈ Jc0(1−T/Tc)(1−B/Bc2(T)) labelled linear; Jc0 is T=0/B=0 scale not
  operating. Real Jc depends
  on microstructure/pinning, field angle (especially YBCO), strain and the
  electric-field criterion. Ic = Jc·A uses the entered conductor area only
  (superconductor only, no copper/matrix). Margin to Tc not Tcs; B/L/I
  independent, no load line; manual edits→custom provenance; quench when
  Ic=0 & I>0; load/Bfrac>1 explicit; large stored energy/forces warned;
  YBCO Bc2 anisotropic.
- Stored energy ½LI² and field energy density B²/(2μ0) are exact for the
  stated idealisations. The quench warning (I ≥ Ic, B ≥ Bc2, T ≥ Tc) is a
  risk indicator only — not a quench prediction or protection design.
- تقريبات تعليمية موسومة؛ Jc الحقيقي يعتمد على البنية والاتجاه والإجهاد؛
  تحذير الانهيار مؤشر خطر فقط.

## 7. Cooldown / التبريد الابتدائي
- E = m·cp,avg·ΔT with user average cp; real cp(T) falls strongly toward
  absolute zero (Debye) and phase changes/latent heats are ignored, so use an
  integrated enthalpy difference for real estimates. Time assumes constant
  time-averaged net power Pnet (no separate leak; capacity varies);
  LN2 use assumes hfg ≈ 199 kJ/kg, ρ ≈ 808 kg/m³ and a
  ηuse = useful latent-heat fraction only (no gas enthalpy/losses except
  inside ηuse). Default target 77.4 K; below 77.36 K LN2 alone cannot reach
  it: kg/L invalidated, E/t remain estimates.
- cp يتغير بقوة مع الحرارة؛ النتيجة تقدير تعليمي لا جدول تبريد.

## 8. Cooldown CSV / بيانات التبريد
- Strict parser: header exactly `time_s,temp_K`, 3–5000 rows, plain-decimal
  only (hex rejected), real line numbers, time ≥ 0 strictly increasing,
  temperature in (0, 400] K, empty Tbath rejected. No silent fixes.
- Fit: centred on first point t0, regression ln(T−Tbath) vs (t−t0), Tbath
  assumed not fitted; A amplitude at t0; τ=−1/slope; RMSE on T; chart
  clipped to data with Tbath line; export A/constants, raw points excluded
  and documented. Points at or
  below Tbath make the log undefined and the fit unavailable (rates still
  computed). Default sample is labelled synthetic:
  T = 77 + 223·exp(−t/240), t = 0…600 s.
- محلل صارم بلا إصلاح صامت؛ Tbath مفترضة لا مُلاءمة؛ العينة الافتراضية
  اصطناعية موسومة.
