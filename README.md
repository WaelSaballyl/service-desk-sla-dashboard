<p align="center"><b>English</b> · <a href="#arabic-version">العربية</a></p>

# IT Service Desk SLA Dashboard

A three-page Excel dashboard on 24,644 ServiceNow tickets, built to find where a service desk loses its SLA.

![Overview page](images/overview.png)

## Key findings

Tickets that were never reassigned met SLA 78% of the time. One handoff brings it to 57% and two to 40%. Tickets with two or more handoffs are 21% of the volume and hold 39% of the misses.

Hard tickets get reassigned more, so I checked the drop with a logistic regression that holds priority, category and opening week constant. It shrinks a little and stays: 74%, 60%, 47%.

About 65% of the time a ticket is open, it is waiting. Of all open hours, 30% go to waiting on the user and 26% pass before anyone starts. Tickets that waited on the user for more than seven days met SLA 0.9% of the time, which raises the question of whether the SLA clock pauses in that status.

Only 7 of 665 Critical and High tickets met SLA. The log doesn't explain why.

I would start with three things: the pause rule for "Awaiting User Info", the back and forth between Group 20 and Group 70 (over 2,100 moves), and the targets set for Critical and High.

## Pages

**Time in stage** shows where the hours go, and how SLA changes the longer a ticket waits on the user.

![Time in stage page](images/time.png)

**Routing** follows tickets between support groups. 10.5% of them return to a group that had already held them.

![Routing page](images/routing.png)

Five slicers (month, priority, handoffs, waited on user, knowledge article) filter all three pages together.

## How it was built

The source is an update log with 141,712 rows, so a busy ticket appears dozens of times. I kept the last update for ticket-level results and used the full log for time in each status and moves between groups. Cleaning and the regression were done in Python.

In Excel, the Data Model links tickets to their stages and routes, with DAX measures behind every card and chart. `KEEPFILTERS` was needed here. Without it, a card like "Tickets that waited on the user" ignores the slicer on the same field.

The `Findings` sheet repeats the main numbers with live formulas, and `Checks` compares Python, formulas and DAX.

Hours are clock hours, nights and weekends included. SLA in the first four weeks is far below the rest (4% in week 10) and the source gives no reason. From 28 March on, the handoff pattern is the same: 88%, 71%, 51%.

## Open it

Download `IT_Service_Desk_SLA_Dashboard.xlsx` and open it in Excel for Windows. The GitHub preview and phone apps won't show it properly.

## Data

Amaral, C., Fantinato, M. & Peres, S. (2018). *Incident management process enriched event log*. UCI Machine Learning Repository. [doi.org/10.24432/C57S4H](https://doi.org/10.24432/C57S4H), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The company, groups and categories are anonymised. I reduced the log to ticket, stage and route tables and renamed the fields.

---

<a id="arabic-version"></a>
<p align="center"><a href="#it-service-desk-sla-dashboard">English</a> · <b>العربية</b></p>

<div dir="rtl">

# لوحة أداء الدعم الفني والالتزام بالـ SLA

لوحة Excel من ثلاث صفحات تحلّل 24,644 بلاغًا من نظام ServiceNow، والهدف منها معرفة أين يخسر فريق الدعم الفني التزامه بالـ SLA.

## أبرز النتائج

البلاغ الذي لم يُحوَّل إلى أحد التزم بالـ SLA في 78% من الحالات. مع تحويل واحد تنخفض النسبة إلى 57%، ومع تحويلين إلى 40%. والبلاغات التي حُوّلت مرتين أو أكثر تمثّل 21% من العدد وتحمل 39% من حالات التأخير.

البلاغ الصعب يُحوَّل أكثر من غيره، لذلك راجعت النتيجة بنموذج logistic regression يثبّت الأولوية والتصنيف وأسبوع الفتح. خفّ الانخفاض قليلًا وبقي واضحًا: 74% ثم 60% ثم 47%.

نحو 65% من عمر البلاغ انتظار. فمن إجمالي الساعات، 30% في انتظار رد المستخدم و26% قبل أن يبدأ أحد العمل عليه. أما البلاغات التي انتظرت المستخدم أكثر من سبعة أيام فالتزمت في 0.9% من الحالات، وهنا يأتي السؤال: هل يتوقف عدّاد الـ SLA في هذه الحالة؟

من أصل 665 بلاغًا بأولوية Critical وHigh، التزم 7 فقط، ولا يوضح السجل السبب.

لو كنت مع الفريق لبدأت بثلاثة أمور: قاعدة إيقاف العدّاد أثناء انتظار المستخدم، والتحويل المتكرر بين Group 20 وGroup 70 (أكثر من 2,100 حركة)، والأهداف المحددة لبلاغات Critical وHigh.

## الصفحات

- **النظرة العامة (Overview)**: الالتزام حسب التحويلات والأولوية والأسبوع، والبلاغات المفتوحة، وأوقات وصول البلاغات.
- **الوقت في كل حالة (Time in stage)**: أين تذهب الساعات، وكيف يتغير الالتزام كلما طال انتظار المستخدم.
- **حركة البلاغات (Routing)**: التنقل بين الفرق، ومنها 10.5% عادت إلى فريق سبق أن استلمها.

خمسة فلاتر تعمل على الصفحات الثلاث معًا: الشهر، والأولوية، وعدد التحويلات، وانتظار المستخدم، واستخدام مقال المعرفة.

## كيف بُنيت

المصدر سجل تحديثات من 141,712 صفًا، وقد يتكرر البلاغ الواحد فيه عشرات المرات. اعتمدت آخر تحديث لكل بلاغ في نتائج البلاغات، والسجل الكامل في حساب الوقت داخل كل حالة والحركة بين الفرق. التنظيف والنموذج الإحصائي في Python.

داخل Excel يربط الـ Data Model البلاغات بمراحلها ومساراتها، وخلف كل بطاقة ورسم مقياس DAX. وكان استخدام `KEEPFILTERS` ضروريًا، فبدونه تتجاهل بعض البطاقات الفلتر المطبّق على الحقل نفسه.

ورقة `Findings` تعيد حساب الأرقام الرئيسية بمعادلات حية، وورقة `Checks` تقارن بين Python والمعادلات وDAX.

الساعات محسوبة على مدار اليوم وتشمل الليل ونهاية الأسبوع. والالتزام في أول أربعة أسابيع أقل بكثير من بقية الفترة (4% في الأسبوع 10) دون سبب مذكور في المصدر. ومن 28 مارس فصاعدًا يتكرر النمط نفسه: 88% ثم 71% ثم 51%.

## التشغيل

حمّل ملف `IT_Service_Desk_SLA_Dashboard.xlsx` وافتحه في Excel على Windows. معاينة GitHub وتطبيقات الجوال لا تعرض اللوحة كما يجب.

## البيانات

المصدر مذكور في [قسم البيانات](#data) بالأعلى، برخصة CC BY 4.0. أسماء الشركة والفرق والتصنيفات مخفية من المصدر.

</div>
