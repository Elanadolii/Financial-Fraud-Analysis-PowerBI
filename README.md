# Financial-Fraud-Analysis-PowerBI
Graduation Project OF DEPI "PowerBI Specialist"
Project Title: Financial Transaction And Fraud Analysis System(Enterprise V3)
)
Prepared By: [Mahmoud morsi, Hisham Behairy, Mohamed Elsisi, Nada Ali, Nicole George]

1. إدارة وتخطيط المشروع (Project Planning & Management):

نطاق المشروع (Scope): بناء نظام ذكاء أعمال (BI) متكامل لتحليل حركات الاحتيال المالي، بهدف تقليل الخسائر المالية وتحديد الثغرات الزمنية والجغرافية في قنوات الدفع.

الأدوات (Tools): Microsoft Power BI (للتصميم وبناء النماذج)، Power Query (لتنظيف البيانات)، DAX (للمعادلات الحسابية المعقدة).

الجدول الزمني (Phases): 1. تنظيف وتجهيز البيانات (Data Preparation).
2. هندسة العلاقات ونمذجة البيانات (Data Modeling).
3. بناء المؤشرات (DAX Calculations).
4. تصميم واجهة المستخدم ولوحات التحكم (UI/UX & Visualization).

2. مراجعة الأدبيات (Literature Review):

تعتمد الأنظمة المصرفية التقليدية على مراجعة السجلات بشكل يدوي أو عبر تقارير مسطحة (Flat Reports) لا توفر رؤية استباقية.

في هذا المشروع، انتقلنا إلى الاعتماد على التحليل البصري التفاعلي (Interactive Visual Analytics) المبني على البيانات التاريخية (Data-Driven Decision Making)، مما يتيح للإدارة العليا اكتشاف الأنماط المعقدة، مثل أوقات ذروة الهجوم (Heatmaps) وسلوك المحتالين، وهو ما يتوافق مع أحدث ممارسات الأمن السيبراني المالي.

3. جمع المتطلبات (Requirements Gathering):

متطلبات البيانات (Data Requirements): دمج 3 جداول رئيسية: العمليات المركزية (Transactions)، بيانات العملاء (Customers)، وسجلات التجار (POS Merchants).

متطلبات الأعمال (Business Requirements): الإدارة العليا تحتاج للإجابة على: متى تقع الهجمات؟ (Time Analysis)، أين تقع الهجمات وكيف؟ (Channels Analysis)، ومن هم الضحايا؟ (Customer Profiling).

مؤشرات الأداء (KPIs): إجمالي الخسائر (Total Fraud Loss)، معدل الاحتيال (Fraud Rate)، ونسبة استرداد الأموال (Recovery Rate).

4. تحليل وتصميم النظام (System Analysis & Design):

هندسة البيانات (Data Architecture): تم استخدام هيكل النجمة (Star Schema). تم ربط جدول العمليات بجدول الاحتيال بعلاقة (One-to-One) لضمان عدم تكرار المبالغ، وتم إنشاء جدول تقويم مركزي (Calendar Table) لتوحيد التصفية الزمنية عبر جميع الصفحات.
تصميم الواجهة (UI/UX Design): * واجهة هبوط رئيسية (Landing Page) للتنقل المركزي.

استخدام رادار حراري (Heatmap) لاكتشاف التقاطع بين أيام الأسبوع وساعات الذروة.

تصميم يعتمد على الـ Dark Theme لإبراز البيانات وتسهيل القراءة للقيادة العليا.
استخدام رادار حراري (Heatmap) لاكتشاف التقاطع بين أيام الأسبوع وساعات الذروة.

تصميم يعتمد على الـ Dark Theme لإبراز البيانات وتسهيل القراءة للقيادة العليا.
