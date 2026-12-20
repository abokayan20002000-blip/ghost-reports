# QA-AX03: الحالات التاريخية المتأثرة، مواصفة الإصلاح بعد قراراتك

**الريبو:** `youssef-elqady/GHOST-2.0` · **الفرع:** `land/dec15` · **الـSHA اللي اتقرأ:** `a87adce7344f3644a3b0dc23f86697c95f11df53` · **النسخة:** ٢٠ ديسمبر ٢٠٢٦ (بعد قراراتك على الأسئلة التلاتة)

---

## الخلاصة

- **الحالة المتأثرة، بتعريف من الكود:** توريد **آجل** حالته **مرفوض**، وعليه **دفعة حيّة** (اتسجلت وماتعملش لها عكس كامل). الرفض بيشيل التوريد من طرف المشتريات، والدفعة بتفضل في طرف المدفوع، فالرصيد يقل بقيمتها.
- **قرارك بقى هو القاعدة:** مفيش رفض لتوريد عليه صافي دفعات حيّة مش صفر، **لأي نوع توريد** (نقدي، آجل، وأي نوع تاني). العكس الكامل مابيمنعش، والعكس الجزئي بيمنع طالما فيه صافي لسه.
- **التسوية عندك = عكس الدفعة بالمسار الموجود.** الأصل بيفضل زي ما هو، وصف العكس بيتسجل مرتبط بيه. مفيش قيد غير نقدي، ومفيش نوع حركة جديد دلوقتي.
- **التاريخ مابيتلمسش:** لا تعديل ولا حذف ولا عكس تلقائي لأي صف قديم. الاستعلام في القسم ٣ قراءة فقط، وبيتشغّل على قاعدة حقيقية عندك، والنتايج تيجي لك قبل أي قرار لحالة بحالة.
- **الحلول بقت اتنين مش أربعة:** (أ) يفضل زي ما هو، أو (ب) عكس الدفعة. (ج١) هو نفسه (ب) مش حل تالت، و(ج٢) وتغيير معادلة الرصيد مستبعدين بقرارك، ومكتوبين تحت عشان يفضلوا موثّقين مش مفتوحين.

---

## ٠) اللي اتغير عن النسخة اللي سلمتك

القسم ده للمراجعة بس: كل بند في النسخة القديمة بقى عنده قرار، وده الفرق بالظبط.

| # | البند في النسخة القديمة | اللي كان مكتوب | قرارك | إيه اللي اتغير هنا |
|---|---|---|---|---|
| ١ | سؤال ١ في القسم ٨: «حتى تتم تسويته» معناها إيه | كان مفتوح، ومعروض جنبه (ب) و(ج٢) و«قيد معاكس» | التسوية = عكس الدفعة فعليًا بالمسار الموجود، الأصل بيفضل، وصف عكس مرتبط بيه. مفيش موافقة على قيد غير نقدي ولا نوع حركة جديد دلوقتي | القسم ٤ اتعاد كتابته: (ب) هي التسوية الوحيدة، و(ج٢) والرابع مستبعدين بنص قرارك |
| ٢ | سؤال ٢ في القسم ٨: المنع على كل الأنواع ولا الآجل بس | كان مفتوح، وT7 كان مشروط ومكتوب جنبه «وهو قرارك» | المنع على كل أنواع التوريد. عكس كامل مابيمنعش، عكس جزئي بيمنع طالما فيه صافي | T7 بقى إلزامي وبيغطي كل قيم `PaymentTerms`، والقاعدة اتفصلت عن تعريف الحالة المتأثرة (القسم ٢) |
| ٣ | شرط الصافي في تعريف الحالة المتأثرة (القسم ٢، شرط ٤) | «صافي الدفعات **موجب** أكبر من صفر» | «مافيش رفض لحد ما صافي الدفعات الحيّة = صفر» | شرط المنع بقى **≠ ٠** مش **> ٠**، وزاد فرع في استعلام ٢ للصافي السالب لو ظهر في البيانات |
| ٤ | القسم ٤: «العكس على الدفعة كلها، مفيش عكس جزئي» | ده اللي قراه الكود في `SupplierPayment.Reverse` | كلامك بيعتبر العكس الجزئي حالة موجودة | تعارض شكلي لازم يتأكد وقت التنفيذ: القاعدة اتكتبت على الصافي مش على وجود عكس جزئي، وT3ب بتزرع صفوف العكس مباشرة عشان متبقاش معتمدة على دعم العكس الجزئي في الشاشة. الريبو مش عندي في الجلسة دي، فمقدرتش أعيد قراءة `Reverse` |
| ٥ | القسم ٨: «اللي محتاج منك» | تلات أسئلة مفتوحة | التلاتة اتجاوبوا | القسم ٨ بقى «اللي باقي»: تشغيل الاستعلامات، وقرار كل حالة (أ) أو (ب)، ومين رجّع الفلوس وامتى |
| ٦ | القسم ٥: الحد بين الجديد والتاريخ | خمس قواعد | قرارك زوّد شرطين: نطاق المنع، وحد التسوية | القسم ٥ بقى سبع قواعد، وكل واحدة ليها اختبار أو بوابة |

**اللي ماتغيرش خالص:** تعريف الحالة المتأثرة نفسه (توريد مرفوض + آجل + دفعة حيّة)، والاستعلامات، وحد التاريخ (لا تعديل ولا حذف ولا عكس تلقائي)، وقاعدة إن الاستعلام بيتشغّل عندك والنتايج تيجي لك قبل أي قرار.

---

## ١) ده إيه، وده مش إيه

**ده:** مواصفة الإصلاح بعد قرارك في ٢٠ ديسمبر على الأسئلة التلاتة اللي تقرير ١٩ ديسمبر سابها مفتوحة: معنى التسوية، نطاق المنع، والحالات التاريخية. الوثيقة بتعرّف الحالة المتأثرة، والحد بين القاعدة الجديدة والتاريخ، والحلول المسموحة، والاختبارات اللي بتثبت إن القاعدة شغالة.

**ده مش:** مفيش كود اتغيّر، مفيش migration، مفيش فرع، مفيش push، والريبو ما اتلمسش. مفيش صف واحد في أي قاعدة بيانات اتقرأ أو اتكتب في الجلسة دي.

**إزاي اتحقق:** نفس نسخة الريبو على نفس الـSHA (`land/dec15` عند `a87adce`) اللي اتقرأت في تقرير ١٩ ديسمبر، والمسارات اللي تحت في آخر الوثيقة. الأرقام اللي في الوثيقة محسوبة من تتبّع الكود، مش من تشغيل. القاعدة الجديدة نفسها (نطاق المنع وشرط الصافي) جاية من قرارك، مش من الكود.

---

## ٢) تعريف الحالة المتأثرة، من الكود

**نقطة لازم تتقال الأول:** تعريف الحالة المتأثرة هنا **مش** هو قاعدة المنع. الحالة المتأثرة هي اللي الرصيد فيها غلط دلوقتي، وهي **آجل بس**، لأن الآجل هو الوحيد اللي بيدخل حساب الرصيد من الأصل. قاعدة المنع في القسم ٥ **أوسع منها**: كل أنواع التوريد. الاتنين متشابهين في الشكل ومختلفين في النطاق، والخلط بينهم هو أسهل غلطة في التنفيذ.

### الجداول والأعمدة اللي بتدخل في الحساب

| الجدول | الأعمدة اللي بتفرق | منين في الكود |
|---|---|---|
| `StockReceipts` | `Id`, `SupplierName`, `Status`, `PaymentTerms`, `TotalCost`, `ShiftId`, `CreatedAt`, `DecidedById`, `DecidedAt`, `RejectionReason`, `RejectionOutcome`, `UpdatedAt` | `StockReceipt.cs:37-78` · `StockReceiptConfiguration.cs:12-44` |
| `SupplierPayments` | `Id`, `SupplierName`, `Amount`, `PaidAt`, `Source`, `ShiftId`, `ReceiptId`, `ReversalOfId`, `CreatedById`, `UpdatedAt` | `SupplierPayment.cs:12-45` · `SupplierPaymentConfiguration.cs:12-34` |
| `Users` | `Id`, `FullName` (للاسم في التقرير بس) | `GHOSTDbContext.cs:86` |

### القيم المخزّنة (أرقام، مش نصوص)

| الحقل | القيم |
|---|---|
| `StockReceipts.Status` | ١ = `Pending` · ٢ = `Approved` · ٣ = `Rejected` (`StockReceiptStatus.cs:3-8`) |
| `StockReceipts.PaymentTerms` | ١ = `PaidInCash` · ٢ = `OnCredit` · ٣ = `Opening` · ٤ = `PaidFromTreasury` (`StockReceiptPaymentTerms.cs`) |
| `SupplierPayments.ReversalOfId` | `NULL` = دفعة حقيقية · غير `NULL` = صف عكس بيشاور على الدفعة الأصلية |

### الشرط، بالحروف

الحالة المتأثرة هي توريد `R` بيتحقق فيه الأربعة:

1. `R.Status = 3` (مرفوض).
2. `R.PaymentTerms = 2` (آجل). ده الشرط اللي بيخلي المشتريات تدخل في حساب الرصيد من الأصل.
3. فيه دفعة `P` بـ`P.ReceiptId = R.Id`. الرابط صريح: الدفعة بتحمل `ReceiptId` التوريد اللي بتسدده (`SupplierPayment.cs:29-30`)، وصف العكس بيورّث نفس `ReceiptId` (`SupplierPayment.cs:103`).
4. صافي الدفعات المرتبطة **موجب**: `Σ(P.Amount where ReversalOfId IS NULL) − Σ(P.Amount where ReversalOfId IS NOT NULL) > 0`. يعني الدفعة لسه حيّة. لو اتعمل لها عكس كامل، الصافي صفر والحالة مش متأثرة بالرصيد.

**بعد القاعدة، الحالة دي مابقاش ممكن تتكوّن من جديد:** أي رفض جديد بيتطلب الصافي صفر (القسم ٥، قاعدة ٢)، فالتعريف ده بقى وصف للتاريخ الموجود، والقاعدة هي اللي بتمنع تكراره.

**عن الصافي السالب:** لو ظهر صافي أقل من صفر (عكس أكتر من الدفعة، مثلاً نتيجة عكس مكرر أو بيانات أقدم من قيد «الدفعة ماتتعكسش مرتين»)، دي مش حالة متأثرة بالعيب ده: الرصيد بيطلع أعلى من الحقيقة مش أقل. بس بتظهر في استعلام ٢ (`Kind = 5`) عشان تبقى مرئية وماتتلمسش، ولأن قاعدة المنع بتاعتك بتقف على «الصافي = صفر» بالظبط، فالصافي السالب بيمنع الرفض كمان.

### إزاي الرصيد بيقرأ سالب

المعادلة موجودة مرتين بنفس الشكل: واحدة بترسم الشاشة، وواحدة بتحكم بوابة الدفع.

- **الشاشة:** `SupplierQueries.GetBalancesAsync` (`SupplierQueries.cs:124-174`).
- **بوابة الدفع:** `MoneyLedgerRepository.SupplierBalanceAsync` (`MoneyLedgerRepository.cs:27-50`).

المعادلة:

```
رصيد المورد =  Σ TotalCost   للتوريدات (Status = 2 و PaymentTerms = 2)
             − Σ Amount      للدفعات اللي (ReceiptId IS NULL) أو (توريدها PaymentTerms = 2)،
                             بالصافي: الدفعة الحيّة بالموجب وصف العكس بالسالب
```

وفيها الفرق اللي بيعمل العيب:

- **المشتريات** بتتعد **بشرط الحالة** (`Status = 2` بس): `SupplierQueries.cs:128` و `MoneyLedgerRepository.cs:35`.
- **الدفعات** بتتعد **من غير أي شرط على حالة التوريد**: الشرط الوحيد إن التوريد اللي عليها آجل: `SupplierQueries.cs:135-147` و `MoneyLedgerRepository.cs:42-47`.

فالرفض بيطلّع الـ٣٠٠ من الطرف الأول، وبيسيب الـ٣٠٠ في الطرف التاني. الحالة البسيطة: توريد آجل ٣٠٠، دفعة ٣٠٠، رفض ← `0 − 300 = −300`.

وصلاحية الرفض نفسها مالهاش أي شرط على الدفعات في الكود الحالي: `StockReceipt.Reject` (`StockReceipt.cs:192-269`) بيفحص المخزون والكاش والسبب، ومابيسألش هل على التوريد دفعة. و`StockReceiptHandler.RejectAsync` (`StockReceiptHandler.cs:344-423`) نفس الحاجة. **ده بالظبط اللي القاعدة الجديدة بتقفله.**

### الأنواع في البيانات

| النوع | الشرط على البيانات | الرصيد | مكانه |
|---|---|---|---|
| **١. مرفوض وعليه دفعة حيّة** | `Status = 3` + `PaymentTerms = 2` + صافي الدفعات المرتبطة > ٠ | **أقل من الحقيقة، وسالب لو مفيش آجل معتمد تاني لنفس الاسم** | ده المتأثر. استعلام ١ |
| **٢. مرفوض وعليه دفعة اتعمل لها عكس كامل** | `Status = 3` + `PaymentTerms = 2` + صفوف دفعات موجودة والصافي = ٠ | سليم (صفر صافي) | تاريخ محمي، لازم يظهر وماتتلمسش. استعلام ٢ (Kind = 2) |
| **٣. مرفوض وعليه دفعة على توريد مش آجل** | `Status = 3` + `PaymentTerms ≠ 2` + دفعة مرتبطة | مفيش سالب، لأن الدفعة مستبعدة من الحساب أصلًا | فلوس مسجّلة ومش محسوبة في الرصيد. استعلام ٢ (Kind = 3). **ده النوع اللي T7 بيقفل بابه للجديد** |
| **٤. آجل لسه Pending وعليه دفعة حيّة** | `Status = 1` + `PaymentTerms = 2` + دفعة حيّة | سالب بنفس الحساب، من غير رفض أصلًا | بيانات أقدم من قاعدة ٣ ديسمبر (التوريد بيتسجل Approved). استعلام ٢ (Kind = 4) |
| **٥. صافي سالب (لو موجود)** | عكس أكتر من الدفعة على نفس التوريد | أعلى من الحقيقة | استعلام ٢ (Kind = 5)، للمعرفة بس |

**وحالة فرعية جوه النوع ١:** اسم الدفعة مختلف عن اسم التوريد (مسافة، حرف، اسم مكتوب تاني). السالب بيظهر على حساب الاسم اللي في الدفعة، والمشتريات بتنقص من حساب الاسم اللي في التوريد. الكود مابيمنعش ده: `RecordAsync` بيتحقق إن الاسم عنده أي توريد (`SupplierPaymentsHandler.cs:61-62`)، ومابيتحققش إن التوريد المختار بتاع نفس الاسم. الاستعلام بيطلّعها في عمود `PaymentNameDiffers`. **قاعدة المنع مش بتتأثر بالاسم ده:** الفحص على `ReceiptId`، فتوريد اسمه مختلف عن اسم دفعته بيتقفل برضه.

---

## ٣) استعلام القراءة فقط

### جداول وأعمدة اللي بيلمسها

`dbo.StockReceipts` (`Id`, `SupplierName`, `Status`, `PaymentTerms`, `TotalCost`, `ShiftId`, `CreatedAt`, `DecidedById`, `DecidedAt`, `RejectionReason`, `RejectionOutcome`, `UpdatedAt`) · `dbo.SupplierPayments` (`Id`, `SupplierName`, `Amount`, `PaidAt`, `Source`, `ShiftId`, `ReceiptId`, `ReversalOfId`, `UpdatedAt`) · `dbo.Users` (`Id`, `FullName`).

قراءة فقط: كله `SELECT`، ومفيش جدول مؤقت، ومفيش أي كتابة.

### الاستعلام ١: الحالات المتأثرة (النوع ١)

```sql
SET NOCOUNT ON;

WITH Live AS (
    SELECT p.ReceiptId, p.SupplierName, p.Amount, p.PaidAt
    FROM dbo.SupplierPayments AS p
    WHERE p.ReversalOfId IS NULL
      AND p.ReceiptId IS NOT NULL
),
Rev AS (
    SELECT p.ReceiptId, p.Amount
    FROM dbo.SupplierPayments AS p
    WHERE p.ReversalOfId IS NOT NULL
      AND p.ReceiptId IS NOT NULL
),
PerReceipt AS (
    SELECT r.Id                        AS ReceiptId,
           COUNT(l.Amount)             AS LivePaymentCount,
           ISNULL(SUM(l.Amount), 0)    AS LivePaid,
           ISNULL((SELECT SUM(v.Amount) FROM Rev AS v WHERE v.ReceiptId = r.Id), 0) AS ReversedPaid,
           MIN(l.PaidAt)               AS FirstPaidAt,
           MAX(l.PaidAt)               AS LastPaidAt
    FROM dbo.StockReceipts AS r
    LEFT JOIN Live AS l ON l.ReceiptId = r.Id
    GROUP BY r.Id
),
SupplierBalance AS (
    SELECT s.SupplierName,
           SUM(s.Purchased)               AS PurchasedOnCredit,
           SUM(s.Paid)                    AS PaidCounted,
           SUM(s.Purchased) - SUM(s.Paid) AS Balance
    FROM (
        SELECT r.SupplierName, SUM(r.TotalCost) AS Purchased, CAST(0 AS decimal(18,2)) AS Paid
        FROM dbo.StockReceipts AS r
        WHERE r.Status = 2 AND r.PaymentTerms = 2
        GROUP BY r.SupplierName

        UNION ALL

        SELECT p.SupplierName,
               CAST(0 AS decimal(18,2)),
               SUM(CASE WHEN p.ReversalOfId IS NULL THEN p.Amount ELSE -p.Amount END)
        FROM dbo.SupplierPayments AS p
        WHERE p.ReceiptId IS NULL
           OR EXISTS (SELECT 1 FROM dbo.StockReceipts AS x
                      WHERE x.Id = p.ReceiptId AND x.PaymentTerms = 2)
        GROUP BY p.SupplierName
    ) AS s
    GROUP BY s.SupplierName
    HAVING LTRIM(RTRIM(ISNULL(s.SupplierName, ''))) <> ''
)
SELECT
    r.Id                                AS ReceiptId,
    r.SupplierName                      AS ReceiptSupplier,
    r.TotalCost                         AS ReceiptTotalCost,
    r.CreatedAt                         AS ReceivedAt,
    r.DecidedAt                         AS RejectedAt,
    u.FullName                          AS RejectedBy,
    r.RejectionOutcome                  AS RejectionOutcome,   -- 1 = رد كاش، 2 = تحميل على الموظف
    r.RejectionReason                   AS RejectionReason,
    r.ShiftId                           AS ReceiptShiftId,
    pr.LivePaymentCount                 AS LivePaymentCount,
    pr.LivePaid                         AS LivePaidTotal,
    pr.ReversedPaid                     AS ReversedPaidTotal,
    pr.LivePaid - pr.ReversedPaid       AS NetPaymentOnReceipt,
    pr.FirstPaidAt                      AS FirstPaidAt,
    pr.LastPaidAt                       AS LastPaidAt,
    CASE WHEN EXISTS (
            SELECT 1 FROM Live AS l2
            WHERE l2.ReceiptId = r.Id
              AND LTRIM(RTRIM(l2.SupplierName)) <> LTRIM(RTRIM(ISNULL(r.SupplierName, '')))
         ) THEN 1 ELSE 0 END            AS PaymentNameDiffers,
    b.Balance                           AS SupplierBalanceNow,
    b.PurchasedOnCredit                 AS SupplierPurchasedOnCredit,
    b.PaidCounted                       AS SupplierPaidCounted
FROM dbo.StockReceipts AS r
JOIN PerReceipt AS pr      ON pr.ReceiptId = r.Id
LEFT JOIN dbo.Users AS u   ON u.Id = r.DecidedById
LEFT JOIN SupplierBalance AS b ON b.SupplierName = r.SupplierName
WHERE r.Status = 3
  AND r.PaymentTerms = 2
  AND pr.LivePaid - pr.ReversedPaid > 0
ORDER BY r.DecidedAt DESC, r.Id;

### الاستعلام ٢: الأنواع التانية (٢ و٣ و٤ و٥)، عشان تظهر وماتتلمسش

```sql
SELECT 2 AS Kind, r.Id AS ReceiptId, r.SupplierName, r.TotalCost, r.Status, r.PaymentTerms,
       r.DecidedAt, r.RejectionOutcome
FROM dbo.StockReceipts AS r
WHERE r.Status = 3 AND r.PaymentTerms = 2
  AND EXISTS (SELECT 1 FROM dbo.SupplierPayments AS p WHERE p.ReceiptId = r.Id)
  AND NOT EXISTS (SELECT 1 FROM dbo.SupplierPayments AS p WHERE p.ReceiptId = r.Id AND p.ReversalOfId IS NULL)

UNION ALL

SELECT 3, r.Id, r.SupplierName, r.TotalCost, r.Status, r.PaymentTerms,
       r.DecidedAt, r.RejectionOutcome
FROM dbo.StockReceipts AS r
WHERE r.Status = 3 AND r.PaymentTerms <> 2
  AND EXISTS (SELECT 1 FROM dbo.SupplierPayments AS p WHERE p.ReceiptId = r.Id)

UNION ALL

SELECT 4, r.Id, r.SupplierName, r.TotalCost, r.Status, r.PaymentTerms,
       r.DecidedAt, r.RejectionOutcome
FROM dbo.StockReceipts AS r
WHERE r.Status = 1 AND r.PaymentTerms = 2
  AND EXISTS (SELECT 1 FROM dbo.SupplierPayments AS p WHERE p.ReceiptId = r.Id AND p.ReversalOfId IS NULL)

UNION ALL

SELECT 5, r.Id, r.SupplierName, r.TotalCost, r.Status, r.PaymentTerms,
       r.DecidedAt, r.RejectionOutcome
FROM dbo.StockReceipts AS r
WHERE EXISTS (SELECT 1 FROM dbo.SupplierPayments AS p WHERE p.ReceiptId = r.Id)
  AND ISNULL((SELECT SUM(CASE WHEN p.ReversalOfId IS NULL THEN p.Amount ELSE -p.Amount END)
              FROM dbo.SupplierPayments AS p WHERE p.ReceiptId = r.Id), 0) < 0

ORDER BY Kind, DecidedAt DESC;
```

### الاستعلام ٣: الموردين اللي رصيدهم سالب دلوقتي (بصرف النظر عن السبب)

```sql
WITH SupplierBalance AS (
    SELECT s.SupplierName,
           SUM(s.Purchased)               AS PurchasedOnCredit,
           SUM(s.Paid)                    AS PaidCounted,
           SUM(s.Purchased) - SUM(s.Paid) AS Balance
    FROM (
        SELECT r.SupplierName, SUM(r.TotalCost) AS Purchased, CAST(0 AS decimal(18,2)) AS Paid
        FROM dbo.StockReceipts AS r
        WHERE r.Status = 2 AND r.PaymentTerms = 2
        GROUP BY r.SupplierName

        UNION ALL

        SELECT p.SupplierName,
               CAST(0 AS decimal(18,2)),
               SUM(CASE WHEN p.ReversalOfId IS NULL THEN p.Amount ELSE -p.Amount END)
        FROM dbo.SupplierPayments AS p
        WHERE p.ReceiptId IS NULL
           OR EXISTS (SELECT 1 FROM dbo.StockReceipts AS x
                      WHERE x.Id = p.ReceiptId AND x.PaymentTerms = 2)
        GROUP BY p.SupplierName
    ) AS s
    GROUP BY s.SupplierName
    HAVING LTRIM(RTRIM(ISNULL(s.SupplierName, ''))) <> ''
)
SELECT b.SupplierName,
       b.PurchasedOnCredit,
       b.PaidCounted,
       b.Balance,
       (SELECT COUNT(*) FROM dbo.StockReceipts AS r
         WHERE r.SupplierName = b.SupplierName AND r.Status = 3 AND r.PaymentTerms = 2)
           AS RejectedCreditReceipts,
       (SELECT COUNT(*) FROM dbo.StockReceipts AS r
         WHERE r.SupplierName = b.SupplierName AND r.Status = 3 AND r.PaymentTerms = 2
           AND EXISTS (SELECT 1 FROM dbo.SupplierPayments AS p
                       WHERE p.ReceiptId = r.Id AND p.ReversalOfId IS NULL))
           AS RejectedWithLivePayment,
       (SELECT COUNT(*) FROM dbo.SupplierPayments AS p
         WHERE p.SupplierName = b.SupplierName AND p.ReceiptId IS NULL AND p.ReversalOfId IS NULL)
           AS OnAccountPayments
FROM SupplierBalance AS b
WHERE b.Balance < 0
ORDER BY b.Balance;
```

### أعمدة المخرجات ومعناها

| العمود | معناه |
|---|---|
| `ReceiptId`, `ReceiptSupplier`, `ReceiptTotalCost` | التوريد واسم المورد عليه وقيمته |
| `ReceivedAt`, `RejectedAt`, `RejectedBy` | تاريخ التوريد، تاريخ الرفض، اللي رفض |
| `RejectionOutcome`, `RejectionReason` | ١ = رد كاش، ٢ = تحميل على الموظف، والسبب المكتوب |
| `LivePaymentCount`, `LivePaidTotal`, `FirstPaidAt`, `LastPaidAt` | الدفعات الحيّة على التوريد ده |
| `ReversedPaidTotal` | اللي اتعمل له عكس من الدفعات المرتبطة |
| `NetPaymentOnReceipt` | صافي الدفعة اللي لسه بتتحسب في الرصيد. **ده مبلغ الأثر** |
| `PaymentNameDiffers` | ١ = اسم الدفعة مختلف عن اسم التوريد، فالسالب على حساب تاني |
| `SupplierBalanceNow`, `SupplierPurchasedOnCredit`, `SupplierPaidCounted` | رصيد المورد دلوقتي زي ما الشاشة بتحسبه |
| `Kind` (في استعلام ٢) | ٢ = عكس كامل · ٣ = نوع مش آجل · ٤ = Pending بدفعة · ٥ = صافي سالب |

### إزاي تشغّلها، والحد اللي لازم يتقال

- **الاستعلامات ماتشغّلتش هنا.** مفيش SQL Server في البيئة اللي كتبت فيها، فمفيش أي رقم عن عدد الحالات. اللي في الوثيقة هو التعريف والاستعلامات، مش النتيجة.
- **تشغيلها قرارك، على قاعدة حقيقية.** على نسخة من قاعدة المكان أو على قاعدة scratch (`GHOST_IT_*`)، **مش على `GHOST2` ولا `GHOST_AUTH02_IT`**. الاستعلامات قراءة فقط، بس القاعدة نفسها هي اللي عليها الحماية.
- **النتايج تيجي لك قبل أي قرار.** مفيش تسوية هتتعمل قبل ما تشوف الصفوف وتقول لكل حالة (أ) أو (ب).
- **حدود الاستعلامات:** بتقرأ الجدولين كاملين (حجم مكان واحد، فمش مشكلة)، ومابتستخدمش `#temp`. مقارنة الأسماء بالحرف زي الشاشة بالظبط: الشاشة بتجمّع بالاسم المخزّن من غير trim، والأسماء بتتخزن مقصوصة من الأصل (`StockReceipt.cs:116` و `SupplierPayment.cs:58`).
- لو لقيت صفوف في استعلام ١، دي الحالات اللي محتاجة قرارك. استعلام ٢ بيوريك الحالات اللي شكلها قريب ومش متأثرة، عشان محدش يصلحها بالغلط.

---

## ٤) حلول الحالات التاريخية، بعد قرارك

**قرارك حدّد الحلول.** التسوية عندك معناها **عكس الدفعة فعليًا بالمسار الموجود**: الدفعة الأصلية بتفضل زي ما هي، وصف عكس جديد بيتسجل مرتبط بيها، والفلوس بترجع لنفس المصدر الأصلي (دي قاعدة ١٢ ديسمبر، `SupplierPaymentsHandler.cs:162-215`). مفيش موافقة على قيد معاكس من غير فلوس، ومفيش موافقة على نوع حركة جديد دلوقتي. فالحلول المتاحة لكل حالة بقت اتنين، والباقي مقفول بقرارك.

| الحل | إيه اللي بيتغير في البيانات | إيه اللي بيتغير في الفلوس | التكلفة والمخاطرة | محتاج منك |
|---|---|---|---|---|
| **(أ) يفضل زي ما هو** | صفر كتابة. مفيش أي صف بيتغير | صفر | **ده مش تسوية، ده تأجيل.** الرصيد يفضل أقل من الحقيقة على طول. صفحة المدفوعات تقرأ «مدفوع مقدمًا ٣٠٠» (`admin-supplier-payments.tsx:28-34`, `:118`, `:133`)، وصفحة الموردين تقرأ «المستحق على الموردين بكل الفترات: −٣٠٠» (`admin-suppliers.tsx:149`). وكمان **المورد يتقفل**: أي دفعة جديدة بترجع «الدفعة أكبر من المبلغ المستحق للمورد» (`SupplierPaymentsHandler.cs:65-68` + `server-messages.ts:288`) لأن المستحق سالب. الضرر محصور في شاشة الموردين وبوابة الدفع: تقارير الأرباح بتقرأ حركات الكاش مش رصيد المورد (`ReportQueries.cs:668`) | ولا حاجة، بس تكون عارف إن الرقم ده غلط واخترت تسيبه |
| **(ب) عكس الدفعة بالمسار الموجود** | صف عكس جديد مرتبط بالدفعة الأصلية. الأصل بيفضل زي ما هو، مفيش تعديل ومفيش حذف (`SupplierPayment.cs:91-108`) | **فلوس فعلية بترجع**: للدرج لو الشيفت الأصلي لسه مفتوح، وغير كده cash-in في الخزينة (`SupplierPaymentsHandler.cs:162-215`) | الرصيد يرجع لطبيعته. بس ده مش تصحيح رقم: معناه إن المورد رجّع الـ٣٠٠. لو المورد مرجّعش الفلوس، الحل ده بيكتب حركة كاش مش حقيقية، وده اللي بيخليه محتاج قرارك لكل حالة مش قرار عام | قرار لكل حالة، وإن الفلوس اتقبضت فعلًا، ومين رجّعها وامتى |

### الحلول اللي خرجت بقرارك، ومكتوبة عشان تفضل موثقة

| الحل | ليه خرج | مصيره |
|---|---|---|
| **(ج١) صف عكس دفعة كقيد معاكس** | ده هو (ب) بالظبط، مش حل تالت | مدمج في (ب) |
| **(ج٢) نوع جديد (إشعار دائن / تسوية رصيد)** | «مفيش موافقة على قيد غير نقدي ولا نوع حركة جديد دلوقتي» | **مستبعد دلوقتي.** لو رجعته بعدين، محتاج تصميم + migration + شاشة + تقرير + بوابة، وباب لازم يتقفل بحيث ميبقاش طريقة لتعديل التاريخ |
| **تغيير معادلة الرصيد** (استبعاد دفعات التوريدات المرفوضة، أو قصّ الرصيد عند صفر) | ده كمان تصحيح غير نقدي، ونفس شكل DEF-2 (فلوس بتخرج من الحساب من غير قيد) | **مستبعد بقرارك.** المعادلة ماتتغيرش في نفس الـcommit (قاعدة ٥ في القسم ٥) |

**اللي بيفضل من الفرق بين (أ) و(ب):** مفيش حل تالت. يعني كل حالة تاريخية هتتقسم لقرارين: يا إما تتسيب (والرقم الغلط يفضل ظاهر ومحدش بيصلحه بالغلط)، يا إما تتعكس دفعة حقيقية والفلوس ترجع. والاختيار بينهم مش تقني، ده سؤال «المورد رجّع الفلوس ولا لأ».

**اللي هيظهر لكل حالة، والتقرير بيقوله:**

| السؤال | الإجابة من الاستعلام |
|---|---|
| مين المورد وكام التوريد | `ReceiptSupplier` · `ReceiptTotalCost` |
| إمتى اتورد وامتى اترفض ومين رفضه وليه | `ReceivedAt` · `RejectedAt` · `RejectedBy` · `RejectionReason` |
| الرفض اتحسب بأي طريقة | `RejectionOutcome` (رد كاش / تحميل على الموظف) |
| الدفعة اللي على التوريد | `LivePaymentCount` · `LivePaidTotal` · `FirstPaidAt` · `LastPaidAt` |
| فيه عكس؟ وكام | `ReversedPaidTotal` |
| **الأثر بالمبلغ** | `NetPaymentOnReceipt` |
| الرصيد دلوقتي على الشاشة | `SupplierBalanceNow` |
| السالب على حساب مين | `PaymentNameDiffers` |
| فيه رصيد سالب لنفس المورد من غير الحالة دي | `SupplierPurchasedOnCredit` · `SupplierPaidCounted` |

---

## ٥) الحد بين إصلاح الجديد والتاريخ

الحد مكتوب كسبع قواعد. اللي بيتغير في الكود هو **منع الرفض** وبس، وكل الباقي بيحمي التاريخ.

1. **القاعدة الجديدة بتتقرأ في لحظة الرفض بس، وعلى توريد حالته `Pending` أو `Approved`.** ده مش كلام جديد: `EnsureReversible` (`StockReceipt.cs:273-277`) بيرفض أي حالة غير الاتنين دول قبل أي حاجة. أي صف `Status = 3` مابيوصلش للقاعدة أصلًا، فمستحيل تتغير حالته.

2. **شرط المنع، بالنص:** الرفض ممنوع طالما **صافي الدفعات الحيّة المرتبطة بالتوريد ≠ ٠**. الصافي = `Σ(Amount للدفعات اللي ReversalOfId IS NULL) − Σ(Amount لصفوف العكس)` على الصفوف اللي `ReceiptId = R.Id`. وتفصيله:
   - **كل أنواع التوريد** (`PaymentTerms` = ١ و٢ و٣ و٤، وأي قيمة جديدة تتضاف بعدين): المنع مش مربوط بالآجل. الآجل هو اللي بيعمل سالب في الرصيد، والنقدي مش بيعمله، والمنع في النقدي أشد من الخطر المالي، وده قرارك ومسجّل هنا.
   - **الفحص على `ReceiptId` مش على اسم المورد.** دفعة على توريد تاني لنفس المورد مابتمنعش الرفض.
   - **عكس كامل (الصافي = ٠): الرفض بيمشي.** صف الدفعة وصف العكس بيفضلوا موجودين.
   - **عكس جزئي (الصافي > ٠): الرفض ممنوع** طالما فيه أي مبلغ حيّ لسه.
   - **صافي سالب (لو موجود): الرفض ممنوع كمان**، لأنه مش صفر. الحالة دي مش متأثرة بالعيب، بس القاعدة عندك مكتوبة على «صفر» بالظبط، فالمنع بيسري عليها.
   - **الرفض الممنوع ما بيكتبش حاجة:** مفيش تغيير حالة، مفيش رجوع مخزون، مفيش حركة كاش، مفيش صف دفعة جديد، ورسالة عربية واضحة بتقول السبب (عليه دفعة مسجلة بكذا، لازم تتعكس الأول).

3. **القاعدة بتقرأ `SupplierPayments` ومابتكتبش فيه، ومابتكتبش في أي صف تاريخي.** مفيش `UPDATE` ولا `DELETE` على الدفعات في الكود كله، ومفيش endpoint بيحذف دفعة. التصحيح الوحيد الموجود هو صف عكس جديد (`SupplierPayment.Reverse`). ولا `UPDATE` على أي توريد مرفوض أو أي دفعة قديمة، لا في الكود ولا في migration ولا سكربت تشغيل.

4. **الفحص جوّه معاملة مقفولة.** `RejectAsync` مالهاش `BeginAsync` ولا قفل (`StockReceiptHandler.cs:344-423`، ومفيش `_tx` جوّاها، خلافًا لـ`CreateAsync` اللي بتفتح معاملة صريحة (`StockReceiptHandler.cs:172-195`). من غير معاملة، دفعة ممكن تتسجل بين القراءة والكتابة ونرجع لنفس الحالة. القفل شرط في القاعدة مش تحسين، وT6 هو اللي بيثبته.

5. **معادلة الرصيد ماتتغيرش في نفس الـcommit.** اللي بيتغير هو منع الرفض. أي تغيير في طريقة قراءة الرصيد قرار منفصل، ومستبعد بقرارك (القسم ٤)، ومكانه مش هنا.

6. **أي تسوية تاريخية = عكس دفعة عبر المسار الموجود، صف جديد بقرارك، مش تعديل.** يعني لو اخترت (ب)، بتتعمل بنفس مسار العكس الموجود، والصف القديم بيفضل زي ما هو. مفيش قيد غير نقدي، مفيش نوع حركة جديد، ومفيش تصحيح تلقائي بيدج.

7. **بوابة آلية بعد أي نشر:** الاستعلام تحت بيتشغّل قبل وبعد. الأرقام لازم تبقى متطابقة، و`TouchedSince` لازم يبقى صفر. أي فرق معناه إن حاجة لمست التاريخ، والنشر يتوقف.

```sql
DECLARE @Since datetimeoffset = '2026-12-20T00:00:00+02:00';   -- غيّرها للحظة النشر

SELECT
    (SELECT COUNT(*) FROM dbo.StockReceipts WHERE Status = 3)                       AS RejectedReceipts,
    (SELECT COUNT(*) FROM dbo.SupplierPayments)                                     AS PaymentRows,
    (SELECT COUNT(*) FROM dbo.SupplierPayments WHERE ReversalOfId IS NULL)          AS LivePaymentRows,
    (SELECT ISNULL(SUM(Amount), 0) FROM dbo.SupplierPayments WHERE ReversalOfId IS NULL)  AS LivePaymentTotal,
    (SELECT ISNULL(SUM(Amount), 0) FROM dbo.SupplierPayments WHERE ReversalOfId IS NOT NULL) AS ReversalTotal,
    (SELECT ISNULL(CHECKSUM_AGG(BINARY_CHECKSUM(r.Id, r.Status, r.PaymentTerms, r.TotalCost,
                                                r.DecidedAt, r.DecidedById, r.RejectionReason,
                                                r.RejectionOutcome, r.UpdatedAt)), 0)
       FROM dbo.StockReceipts AS r WHERE r.Status = 3)                              AS RejectedFingerprint,
    (SELECT ISNULL(CHECKSUM_AGG(BINARY_CHECKSUM(p.Id, p.SupplierName, p.Amount, p.PaidAt,
                                                p.ReceiptId, p.ReversalOfId, p.ShiftId,
                                                p.Source, p.UpdatedAt)), 0)
       FROM dbo.SupplierPayments AS p)                                              AS PaymentFingerprint,
    (SELECT COUNT(*) FROM dbo.StockReceipts WHERE Status = 3 AND UpdatedAt >= @Since) AS RejectedTouchedSince,
    (SELECT COUNT(*) FROM dbo.SupplierPayments WHERE UpdatedAt >= @Since)            AS PaymentsTouchedSince;
```
```

**اللي بيثبت إن التاريخ ماتلمسش:** `RejectedFingerprint` و`PaymentFingerprint` بيتغيروا لو أي عمود في أي صف مرفوض أو أي دفعة اتغير، و`RejectedTouchedSince` و`PaymentsTouchedSince` بيتحسبوا من لحظة النشر. الاتنين لازم يفضلوا زي ما هم وصفر. لو الرقم اتغير، ده مش «فرق بسيط»، ده اكتشاف إن حاجة لمست التاريخ، والقرار بيرجع لك.

---

## ٦) إثبات إن القاعدة الجديدة شغالة

الملفات: `backend/tests/GHOST.Tests/Inventory/StockReceiptCreditTests.cs` (قواعد الرفض) · `backend/tests/GHOST.Tests/Suppliers/SupplierBalanceTests.cs` (الرصيد) · ملف جديد `backend/tests/GHOST.SqlServer.Tests/StockReceiptRejectionSqlServerTests.cs` (القفل والفلوس على SQL Server حقيقي، بنمط `[ScratchFact]` و`ScratchDb` الموجود).

**العمود «قبل» هو السلوك على `a87adce`، والعمود «بعد» هو اللي لازم يتحقق بعد القاعدة.** التيست اللي بيعدّي في «قبل» وفي «بعد» اسمه حارس انحدار: وظيفته يثبت إن القاعدة مقفلتش حاجة مش المفروض تتقفل.

| # | التيست | قبل (على `a87adce`) | بعد (بالقاعدة) |
|---|---|---|---|
| **T1** | `Rejecting_a_credit_receipt_with_a_live_payment_is_refused`: توريد آجل ٣٠٠ ← دفعة ٣٠٠ ← رفض | **يفشل التيست**: الرفض بينجح، التوريد بيبقى `Rejected`، والرصيد **−٣٠٠** | الرفض مرفوض برسالة عربية واضحة، التوريد يفضل `Approved`، المخزون مايترجعش، مفيش حركة كاش، مفيش صف دفعة جديد، والرصيد **صفر** |
| **T2** | `A_credit_receipt_with_no_payment_is_still_rejectable`: توريد آجل ٣٠٠ بدون دفعة ← رفض | يعدّي | لازم يعدّي (حارس انحدار: القاعدة مش بتقفل الرفض كله) |
| **T3أ** | `After_the_payment_is_fully_reversed_the_receipt_can_be_rejected`: دفعة ٣٠٠ ← عكس كامل ← رفض | يعدّي | لازم يعدّي، ومعاه تأكيد إن صف الدفعة وصف العكس الاتنين موجودين زي ما هم، وإن الصافي صفر قبل الرفض وبعده |
| **T3ب** | `A_partially_reversed_payment_still_blocks_the_rejection`: دفعة ٣٠٠ + صف عكس ١٠٠ (الصافي ٢٠٠) ← رفض | **يفشل التيست**: الرفض بينجح والرصيد **−٢٠٠** | الرفض مرفوض، التوريد يفضل `Approved`، الرصيد يفضل **−٢٠٠** زي ما هو، مفيش صفوف جديدة. **ملاحظة تنفيذ:** لو مسار العكس في الشاشة بيعكس الدفعة كلها بس (زي ما اتقرأ في `SupplierPayment.Reverse`)، التيست بيزرع الصفين مباشرة في القاعدة، لأن اللي بيتختبر هو شرط الصافي مش دعم العكس الجزئي |
| **T4** | `A_payment_on_another_receipt_of_the_same_supplier_does_not_block_the_rejection`: توريدين آجل ٣٠٠ و٢٠٠، الدفعة على التاني، رفض الأول | يعدّي | لازم يعدّي (بيثبت إن الفحص على `ReceiptId` مش على اسم المورد) |
| **T5** | `A_historical_rejected_receipt_with_a_payment_is_left_untouched`: صف مرفوض بدفعة حيّة مزروع في القاعدة، بيعدّي عليه مسار الرفض ومسار الرصيد | يعدّي | لازم يعدّي، ومعاه تأكيد إن `Status` لسه ٣، والدفعة زي ما هي، ومفيش صفوف جديدة، والرصيد لسه **−٣٠٠** (يعني مفيش تصحيح تلقائي) |
| **T6** | `Recording_a_payment_while_the_rejection_runs_leaves_one_outcome` (SQL Server): دفعة ورفض في نفس اللحظة على نفس التوريد | **يفشل التيست**: الاتنين بينجحوا والرصيد **−٣٠٠** | واحد بس بينجح: يا الرفض اتمنع والدفعة اتسجلت، يا الدفعة اتمنعت والتوريد اترفض. ممنوع الاتنين |
| **T7** | `A_receipt_with_a_live_payment_is_refused_for_every_payment_term` (نظريّة على `PaymentTerms` = ١ و٢ و٣ و٤): توريد ٣٠٠ دفعة ٣٠٠ ← رفض | **يفشل التيست** في الأربعة: الرفض بينجح. والنقدي تحديدًا مابيعملش سالب، فالتيست بيثبت كمان إن الرصيد كان سليم قبل الرفض (عشان يبان إن المنع هنا قرارك مش أثر مالي) | مرفوض في الأربعة. الرسالة نفسها والسلوك نفسه: مفيش تغيير حالة، مفيش رجوع مخزون، مفيش حركة كاش، ومفيش صف دفعة جديد |
| **T8** | `Rejecting_a_credit_receipt_without_a_payment_writes_no_cash` (SQL Server): رفض آجل بدون دفعة | يعدّي | لازم يعدّي: المخزون يرجع، مفيش حركة كاش، والرصيد مايتأثرش |

**قاعدة الحكم:** T1 وT3ب وT6 وT7 هما اللي لازم يفشلوا على `a87adce` ويثبتوا الخسارة. T2 وT3أ وT4 وT5 وT8 حراس انحدار، لازم يعدّوا قبل وبعد. والفلوس والقفل مايتقفلوش من in-memory: T1 وT6 وT8 لازم يتشغلوا على SQL Server حقيقي (scratch)، لأن in-memory مش دليل.

---

## ٧) حاجات لقيتها في الكود، غير اللي في السجل

| # | اللي في السجل | اللي في الكود |
|---|---|---|
| ١ | «الشاشة بتقول المورد عليه ٣٠٠ بدل إن له» | مفيش شاشة بتقول كده. `balanceLabel` بتحوّل أي سالب لـ«مدفوع مقدمًا ٣٠٠» (`admin-supplier-payments.tsx:28-30`)، والإجمالي في نفس الصفحة «إجمالي المدفوع مقدمًا: ٣٠٠» (`:32-34`)، وصفحة الموردين بتطبع الإجمالي خام: «المستحق على الموردين بكل الفترات: −٣٠٠» (`admin-suppliers.tsx:149`). الاتنين مش صح، بس الجملة اللي بتظهرلك مختلفة عن اللي في السجل، وده بيفرق في إصلاح «الاتجاه الصحيح» اللي طلبته |
| ٢ | الرفض بيكتب حركة كاش | للتوريد الآجل الرفض **مابيكتبش** حركة كاش أصلًا (`StockReceipt.cs:210-211` و`:244-245`: رد الكاش لـ`PaidInCash` بس). لكن الشاشة بتفتح «تعود النقدية إلى الخزينة المفتوحة حاليًا» كاختيار افتراضي لكل توريد (`admin-products.tsx:194`, `:262-268`)، وبتطلب شيفت مفتوح قبل الرفض طالما الاختيار الافتراضي (رد الكاش) هو المختار (`:212-214`). فالتوريد الآجل بيتسجل عليه `RejectionOutcome = 1` وهو ماردّش كاش، أو `2` (تحميل على الموظف) اللي بيكتب ملاحظة عجز باسم الموظف في التدقيق (`StockReceiptHandler.cs:393-405`) من غير أي عجز حقيقي |
| ٣ | `RejectAsync` بلا transaction ولا قفل | صح، ومهم للقاعدة الجديدة: من غير معاملة مقفولة، الفحص ممكن يتخطاه تسجيل دفعة في نفس اللحظة |

---

## ٨) اللي باقي

1. **تشغيل الاستعلامات على قاعدة حقيقية وإرسال النتايج لك.** على نسخة من قاعدة المكان أو `GHOST_IT_*`، مش على `GHOST2` ولا `GHOST_AUTH02_IT`. مفيش رقم حالة واحد في الوثيقة دي، وكل اللي بعد كده معتمد على الصفوف اللي هتطلع.
2. **قرار لكل حالة من صفوف استعلام ١: (أ) أو (ب).** ولو (ب): إن الفلوس رجعت فعلًا، ومين رجّعها وامتى. مفيش تسوية هتتعمل قبل القرار ده، ومفيش تصحيح تلقائي بيدج.
3. **حاجة واحدة للتنفيذ، مش قرار:** هل مسار العكس بيعكس الدفعة كلها بس؟ لو آه، T3ب بتزرع صفوف العكس مباشرة، ومفيش أي تغيير مطلوب في مسار العكس. الريبو مش عندي في الجلسة دي، فالسؤال ده بيتقفل أول ما التنفيذ يفتح الكود.

**اللي مش محتاج قرار منك، بس محتاج موافقتك على المواصفة:** كتابة القاعدة (منع الرفض على الصافي ≠ ٠ لكل الأنواع، جوّه معاملة مقفولة)، وكتابة الاختبارات التسعة (T1 وT2 وT3أ وT3ب وT4 وT5 وT6 وT7 وT8)، وتشغيل T1 وT3ب وT6 وT7 على `a87adce` وإثبات إنها بتفشل قبل الإصلاح.

---

## المواصفة كاملة؟

**آه، كافية للتنفيذ بعد ما الاختبارات تتكتب.** القاعدة مكتوبة بشرط رياضي واحد (الصافي ≠ ٠) على مستوى الصف (`ReceiptId`)، ونطاقها محدد (كل أنواع التوريد)، والحد مع التاريخ مكتوب في سبع قواعد منها بوابة أرقام بعد النشر، والحلول المسموحة بقت اتنين بقرارك، والاختبارات التسعة كل واحد ليه شرط فشل قبل وشرط نجاح بعد. الحاجة الوحيدة اللي لسه مفتوحة هي أرقام الحالات التاريخية وقرارها، ودي مش جزء من تنفيذ القاعدة، هي شغل بيانات بيبدأ بعد النشر.

---

**الملفات اللي اتقرأت، لو عايز تراجع بنفسك:** `SupplierQueries.cs:124-174` · `MoneyLedgerRepository.cs:27-50` · `StockReceiptHandler.cs:344-423` · `StockReceipt.cs:192-277` · `SupplierPaymentsHandler.cs:57-230` · `SupplierPayment.cs:47-108` · `admin-supplier-payments.tsx:27-34, 103, 118, 133` · `admin-suppliers.tsx:149` · `admin-products.tsx:183-219, 258-272`.
