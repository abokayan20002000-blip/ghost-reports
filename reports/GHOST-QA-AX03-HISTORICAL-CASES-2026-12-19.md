# QA-AX03: الحالات التاريخية المتأثرة، قبل أي تسوية

**الريبو:** `youssef-elqady/GHOST-2.0` · **الفرع:** `land/dec15` · **الـSHA:** `a87adce7344f3644a3b0dc23f86697c95f11df53` · **التاريخ:** 19 ديسمبر 2026

---

## الخلاصة

- **الحالة المتأثرة، بتعريف من الكود:** توريد **آجل** حالته **مرفوض**، وعليه **دفعة حيّة** (اتسجلت وماتعملش لها عكس). الرفض بيشيل التوريد من طرف المشتريات، والدفعة بتفضل في طرف المدفوع، فالرصيد يقل بقيمتها.
- **اللي بتقوله الشاشة النهاردة مش "المورد عليه ٣٠٠".** صفحة المدفوعات بتحوّل أي رصيد سالب لـ«مدفوع مقدمًا ٣٠٠»، وصفحة الموردين بتطبع الإجمالي خام: «المستحق على الموردين بكل الفترات: −٣٠٠». الاتنين غلط، بس مش بنفس الجملة اللي في سجل العيوب.
- **الاستعلام في القسم ٣ قراءة فقط ومتشغّلش هنا.** مفيش SQL Server في البيئة اللي كتبت فيها الملف، فمفيش رقم للحالات. تشغيله قرارك على جهازك أو على نسخة.
- **التاريخ مابيتلمسش:** القاعدة الجديدة بتتقرأ في لحظة الرفض بس، ومابتكتبش في `SupplierPayments`، ومفيش حذف للدفعات في الكود من الأصل.
- **أربعة أنواع** للحالات في البيانات، واحد بس منهم هو المتأثر فعلًا. التفصيل في القسم ٢، والأنواع التلاتة التانية في القسم ٣ (استعلام ٢).

---

## ١) ده إيه، وده مش إيه

**ده:** تحليل قراءة فقط لقرارك في QA-AX03 (19 ديسمبر، ٩:٣٩ م): الخيار (أ) للحالات الجديدة، الحالات القديمة ماتتعدلش وماتتحذفش منها حركات، وتقرير بالحالات التاريخية المتأثرة قبل أي تسوية.

**ده مش:** مفيش كود اتغيّر، مفيش migration، مفيش فرع، مفيش push، والريبو ما اتلمسش. مفيش صف واحد في أي قاعدة بيانات اتقرأ أو اتكتب: مفيش SQL Server هنا.

**إزاي اتحقق:** نسخة من الريبو على نفس الـSHA (`land/dec15` عند `a87adce`)، وقرأت المسارات اللي تحت في الكود بنفسي: `SupplierQueries.cs`، `MoneyLedgerRepository.cs`، `StockReceiptHandler.cs`، `StockReceipt.cs`، `SupplierPaymentsHandler.cs`، `SupplierPayment.cs`، وإعدادات الجداول، وشاشات الموردين والمدفوعات والمخزون. المصدر التاني: تقرير القبول الباك إند (§6، §12) وسجل العيوب. **كل رقم في الملف ده محسوب من تتبّع الكود، مش من تشغيل.**

---

## ٢) تعريف الحالة المتأثرة، من الكود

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

وصلاحية الرفض نفسها مالهاش أي شرط على الدفعات: `StockReceipt.Reject` (`StockReceipt.cs:192-269`) بيفحص المخزون والكاش والسبب، ومابيسألش هل على التوريد دفعة. و`StockReceiptHandler.RejectAsync` (`StockReceiptHandler.cs:344-423`) نفس الحاجة.

### الأنواع الأربعة في البيانات

| النوع | الشرط على البيانات | الرصيد | مكانه |
|---|---|---|---|
| **١. مرفوض وعليه دفعة حيّة** | `Status = 3` + `PaymentTerms = 2` + صافي الدفعات المرتبطة > ٠ | **أقل من الحقيقة، وسالب لو مفيش آجل معتمد تاني لنفس الاسم** | ده المتأثر. استعلام ١ |
| **٢. مرفوض وعليه دفعة اتعمل لها عكس** | `Status = 3` + `PaymentTerms = 2` + صفوف دفعات موجودة بس مفيش دفعة حيّة | سليم (صفر صافي) | تاريخ محمي، لازم يظهر وماتتلمسش. استعلام ٢ (Kind = 2) |
| **٣. مرفوض وعليه دفعة على توريد مش آجل** | `Status = 3` + `PaymentTerms ≠ 2` + دفعة مرتبطة | مفيش سالب، لأن الدفعة مستبعدة من الحساب أصلًا | فلوس مسجّلة ومش محسوبة في الرصيد. استعلام ٢ (Kind = 3) |
| **٤. آجل لسه Pending وعليه دفعة حيّة** | `Status = 1` + `PaymentTerms = 2` + دفعة حيّة | سالب بنفس الحساب، من غير رفض أصلًا | بيانات أقدم من قاعدة ٣ ديسمبر (التوريد بيتسجل Approved). استعلام ٢ (Kind = 4) |

**وحالة فرعية جوه النوع ١:** اسم الدفعة مختلف عن اسم التوريد (مسافة، حرف، اسم مكتوب تاني). السالب بيظهر على حساب الاسم اللي في الدفعة، والمشتريات بتنقص من حساب الاسم اللي في التوريد. الكود مابيمنعش ده: `RecordAsync` بيتحقق إن الاسم عنده أي توريد (`SupplierPaymentsHandler.cs:61-62`)، ومابيتحققش إن التوريد المختار بتاع نفس الاسم. الاستعلام بيطلّعها في عمود `PaymentNameDiffers`.

**الخلاصة في سطر:** أربعة أنواع، واحد بس منهم هو الحالة المتأثرة اللي الرصيد فيها غلط.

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
```

### الاستعلام ٢: الأنواع التانية (٢ و٣ و٤)، عشان تظهر وماتتلمسش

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

### إزاي تشغّلها، والحد اللي لازم يتقال

- **الاستعلام ماتشغّلش هنا.** مفيش SQL Server ولا .NET في البيئة اللي كتبت فيها، فمفيش أي رقم عن عدد الحالات. اللي في الملف ده هو التعريف والاستعلام، مش النتيجة.
- **تشغيله قرارك، على جهازك.** شغّله على نسخة من قاعدة المكان أو على قاعدة scratch (`GHOST_IT_*`)، **مش على `GHOST2` ولا `GHOST_AUTH02_IT`**. الاستعلام قراءة فقط، بس القاعدة نفسها هي اللي عليها الحماية.
- **حدود الاستعلام:** بيقرأ الجدولين كاملين (حجم مكان واحد، فمش مشكلة)، ومابيستخدمش `#temp`. مقارنة الأسماء بالحرف زي الشاشة بالظبط: الشاشة بتجمّع بالاسم المخزّن من غير trim، والأسماء بتتخزن مقصوصة من الأصل (`StockReceipt.cs:116` و `SupplierPayment.cs:58`).
- لو لقيت صفوف في استعلام ١، دي الحالات اللي محتاجة قرارك. استعلام ٢ بيوريك الحالات اللي شكلها قريب ومش متأثرة، عشان محدش يصلحها بالغلط.

---

## ٤) اللي هيظهر لكل حالة، وتكلفة التلات حلول

### لكل حالة، التقرير بيقول

| السؤال | الإجابة من الاستعلام |
|---|---|
| مين المورد وكام التوريد | `ReceiptSupplier` · `ReceiptTotalCost` |
| إمتى اتورد وامتى اترفض ومين رفضه وليه | `ReceivedAt` · `RejectedAt` · `RejectedBy` · `RejectionReason` |
| الرفض اتحسب بأي طريقة | `RejectionOutcome` (رد كاش / تحميل على الموظف) |
| الدفعة اللي على التوريد | `LivePaymentCount` · `LivePaidTotal` · `FirstPaidAt` · `LastPaidAt` |
| فيه عكس؟ | `ReversedPaidTotal` |
| **الأثر بالمبلغ** | `NetPaymentOnReceipt` |
| الرصيد دلوقتي على الشاشة | `SupplierBalanceNow` |
| السالب على حساب مين | `PaymentNameDiffers` |
| فيه رصيد سالب لنفس المورد من غير الحالة دي | `SupplierPurchasedOnCredit` · `SupplierPaidCounted` |

### التلات حلول، وتكلفة كل واحد

| الحل | إيه اللي بيتغير في البيانات | إيه اللي بيتغير في الفلوس | التكلفة والمخاطرة | محتاج منك |
|---|---|---|---|---|
| **(أ) يفضل زي ما هو** | صفر كتابة. مفيش أي صف بيتغير | صفر | الرصيد يفضل أقل من الحقيقة على طول. صفحة المدفوعات تقرأ «مدفوع مقدمًا ٣٠٠» (سطور ٢٨-٣٤، ١١٨، ١٣٣ في `admin-supplier-payments.tsx`)، وصفحة الموردين تقرأ «المستحق على الموردين بكل الفترات: −٣٠٠» (`admin-suppliers.tsx:149`). وكمان **المورد يتقفل**: أي دفعة جديدة بترجع «الدفعة أكبر من المبلغ المستحق للمورد» (`SupplierPaymentsHandler.cs:65-68` + `server-messages.ts:288`) لأن المستحق سالب. الضرر محصور في شاشة الموردين وبوابة الدفع: تقارير الأرباح بتقرأ حركات الكاش مش رصيد المورد (`ReportQueries.cs:668`) | ولا حاجة، بس تعرف إن الأرقام دي غلط |
| **(ب) تسوية بعكس الدفعة** | صف عكس جديد مرتبط بالدفعة الأصلية. الأصل بيفضل زي ما هو، مفيش تعديل ومفيش حذف (`SupplierPayment.cs:91-108`) | **فلوس فعلية بترجع**: للدرج لو الشيفت الأصلي لسه مفتوح، وغير كده cash-in في الخزينة (`SupplierPaymentsHandler.cs:162-215`) | الرصيد يرجع صفر. بس ده مش تصحيح رقم: معناه إن المورد رجّع الـ٣٠٠. العكس على الدفعة كلها، مفيش عكس جزئي، وبيحتاج Admin. لو المورد مرجّعش الفلوس، الحل ده بيكتب حركة كاش مش حقيقية | قرار لكل حالة، ومين رجّع الفلوس وامتى |
| **(ج) قيد معاكس** | مفيش نوع قيد موجود بيأثر على رصيد المورد غير `SupplierPayments` والتوريدات. فالخيارات: (ج١) صف عكس دفعة، وده (ب) بالظبط · (ج٢) نوع جديد (إشعار دائن/تسوية رصيد) | (ج١) فلوس بترجع زي (ب) · (ج٢) مفيش فلوس بتتحرك، بس محتاج جدول/نوع جديد | (ج٢) تصميم جديد + migration + شاشة + تقرير + بوابة، وبيفتح باب لازم يتقفل بحيث ميبقاش طريقة لتعديل التاريخ. ملاحظة: قيد في الخزينة لوحده (cash-in) **مش** بيلمس رصيد المورد خالص | (ج٢) موافقة على التصميم والـmigration |

**وحل رابع ممكن يخطرلك، وده وصفه مش توصية:** تغيير معادلة الرصيد نفسها (استبعاد دفعات التوريدات المرفوضة، أو قصّ الرصيد عند صفر). ده بيخلي الشاشة تقرأ صفر من غير ما يتحرك صف. وتكلفته إن الـ٣٠٠ تختفي من الحساب وهي مدفوعة فعلًا، وده نفس شكل DEF-2 (فلوس بتخرج من الحساب من غير قيد). وأي تغيير في المعادلة بيغيّر معنى التاريخ، فهو قرارك لوحده.

---

## ٥) الحد بين إصلاح الجديد والتاريخ

الحد مكتوب كخمس قواعد، وكل واحدة ليها اختبار في القسم ٦:

1. **القاعدة الجديدة بتتقرأ في لحظة الرفض بس، وعلى توريد حالته `Pending` أو `Approved`.** ده مش كلام جديد: `EnsureReversible` (`StockReceipt.cs:273-277`) بيرفض أي حالة غير الاتنين دول قبل أي حاجة. أي صف `Status = 3` مابيوصلش للقاعدة أصلًا، فمستحيل تتغير حالته.
2. **القاعدة بتقرأ `SupplierPayments` ومابتكتبش فيه.** مفيش `UPDATE` ولا `DELETE` على الدفعات في الكود كله، ومفيش endpoint بيحذف دفعة. التصحيح الوحيد الموجود هو صف عكس جديد (`SupplierPayment.Reverse`).
3. **معادلة الرصيد ماتتغيرش في نفس الـcommit.** اللي بيتغير هو منع الرفض. أي تغيير في طريقة قراءة الرصيد قرار منفصل بقرارك.
4. **بوابة آلية بعد أي نشر:** الاستعلام تحت بيتشغّل قبل وبعد. الأرقام لازم تبقى متطابقة، و`TouchedSince` لازم يبقى صفر. أي فرق معناه إن حاجة لمست التاريخ، والنشر يتوقف.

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

5. **أي تسوية تاريخية = صف جديد بقرارك، مش تعديل.** يعني لو اخترت (ب)، بتتعمل بنفس مسار العكس الموجود، والصف القديم بيفضل زي ما هو.

**وحاجة لازم تتقال عن الرفض الحالي:** `RejectAsync` مالهاش `BeginAsync` ولا قفل (`StockReceiptHandler.cs:344-423`، ومفيش `_tx` جوّاها، خلافًا لـ`CreateAsync` اللي بتفتح معاملة صريحة (`StockReceiptHandler.cs:172-195`). يعني لو القاعدة الجديدة اتكتبت كقراءة عادية، دفعة ممكن تتسجل بين القراءة والكتابة، ونرجع لنفس الحالة. القاعدة لازم تكون جوّه معاملة مقفولة، والاختبار T6 هو اللي بيثبت ده.

---

## ٦) إثبات إن القاعدة الجديدة شغالة

الملفات: `backend/tests/GHOST.Tests/Inventory/StockReceiptCreditTests.cs` (قواعد الرفض) · `backend/tests/GHOST.Tests/Suppliers/SupplierBalanceTests.cs` (الرصيد) · ملف جديد `backend/tests/GHOST.SqlServer.Tests/StockReceiptRejectionSqlServerTests.cs` (القفل والفلوس على SQL Server حقيقي، بنمط `[ScratchFact]` و`ScratchDb` الموجود).

| # | التيست | قبل | بعد |
|---|---|---|---|
| **T1** | `Rejecting_a_credit_receipt_with_a_live_payment_is_refused`: توريد آجل ٣٠٠ ← دفعة ٣٠٠ ← رفض | الرفض بينجح، التوريد بيبقى `Rejected`، والرصيد **−٣٠٠** | الرفض مرفوض برسالة عربية واضحة، التوريد يفضل `Approved`، المخزون مايترجعش، مفيش حركة كاش، مفيش صف دفعة جديد، والرصيد **صفر** |
| **T2** | `A_credit_receipt_with_no_payment_is_still_rejectable`: توريد آجل ٣٠٠ بدون دفعة ← رفض | بيعدي | لازم يعدي (حارس انحدار: القاعدة مش بتقفل الرفض كله) |
| **T3** | `After_the_payment_is_reversed_the_receipt_can_be_rejected`: دفعة ٣٠٠ ← عكس ← رفض | بيعدي | لازم يعدي، ومعاه تأكيد إن صف الدفعة وصف العكس الاتنين موجودين زي ما هم، وإن الرصيد صفر قبل الرفض وبعده |
| **T4** | `A_payment_on_another_receipt_of_the_same_supplier_does_not_block_the_rejection`: توريدين آجل ٣٠٠ و٢٠٠، الدفعة على التاني، رفض الأول | بيعدي | لازم يعدي (بيثبت إن القاعدة على `ReceiptId` مش على اسم المورد) |
| **T5** | `A_historical_rejected_receipt_with_a_payment_is_left_untouched`: صف مرفوض بدفعة حيّة مزروع في القاعدة، بيعدّي عليه مسار الرفض ومسار الرصيد | بيعدي | لازم يعدي، ومعاه تأكيد إن `Status` لسه ٣، والدفعة زي ما هي، ومفيش صفوف جديدة، والرصيد لسه **−٣٠٠** (يعني مفيش تصحيح تلقائي) |
| **T6** | `Recording_a_payment_while_the_rejection_runs_leaves_one_outcome` (SQL Server): دفعة ورفض في نفس اللحظة على نفس التوريد | الاتنين بينجحوا والرصيد **−٣٠٠** | واحد بس بينجح: يا الرفض اتمنع والدفعة اتسجلت، يا الدفعة اتمنعت والتوريد اترفض. ممنوع الاتنين |
| **T7** | `A_cash_receipt_with_a_payment_is_refused_too` (لو القاعدة على كل الأنواع): توريد نقدي وعليه دفعة ← رفض | بينجح | مرفوض. الحالة دي مابتعملش رصيد سالب (الدفعة مستبعدة أصلًا)، فالمنع فيها أشد من الخطر المالي، وهو قرارك |
| **T8** | `Rejecting_a_credit_receipt_without_a_payment_writes_no_cash` (SQL Server): رفض آجل بدون دفعة | بيعدي | لازم يعدي: المخزون يرجع، مفيش حركة كاش، والرصيد مايتأثرش |

**قاعدة الحكم:** T1 وT6 وT7 هما اللي لازم يفشلوا على `a87adce` ويثبتوا الخسارة. T2 وT3 وT4 وT5 وT8 حراس انحدار، لازم يعدّوا قبل وبعد. والفلوس والقفل مايتقفلوش من in-memory: T1 وT6 وT8 لازم يتشغلوا على SQL Server حقيقي (scratch)، لأن in-memory مش دليل.

---

## ٧) حاجات لقيتها في الكود، غير اللي في السجل

| # | اللي في السجل | اللي في الكود |
|---|---|---|
| ١ | «الشاشة بتقول المورد عليه ٣٠٠ بدل إن له» | مفيش شاشة بتقول كده. `balanceLabel` بتحوّل أي سالب لـ«مدفوع مقدمًا ٣٠٠» (`admin-supplier-payments.tsx:28-30`)، والإجمالي في نفس الصفحة «إجمالي المدفوع مقدمًا: ٣٠٠» (`:32-34`)، وصفحة الموردين بتطبع الإجمالي خام: «المستحق على الموردين بكل الفترات: −٣٠٠» (`admin-suppliers.tsx:149`). الاتنين مش صح، بس الجملة اللي بتظهرلك مختلفة عن اللي في السجل، وده بيفرق في إصلاح «الاتجاه الصحيح» اللي طلبته |
| ٢ | الرفض بيكتب حركة كاش | للتوريد الآجل الرفض **مابيكتبش** حركة كاش أصلًا (`StockReceipt.cs:210-211` و`:244-245`: رد الكاش لـ`PaidInCash` بس). لكن الشاشة بتفتح «تعود النقدية إلى الخزينة المفتوحة حاليًا» كاختيار افتراضي لكل توريد (`admin-products.tsx:194`, `:262-268`)، وبتطلب شيفت مفتوح قبل الرفض طالما الاختيار الافتراضي (رد الكاش) هو المختار (`:212-214`). فالتوريد الآجل بيتسجل عليه `RejectionOutcome = 1` وهو ماردّش كاش، أو `2` (تحميل على الموظف) اللي بيكتب ملاحظة عجز باسم الموظف في التدقيق (`StockReceiptHandler.cs:393-405`) من غير أي عجز حقيقي |
| ٣ | `RejectAsync` بلا transaction ولا قفل | صح، ومهم للقاعدة الجديدة: من غير معاملة مقفولة، الفحص ممكن يتخطاه تسجيل دفعة في نفس اللحظة |

---

## ٨) اللي محتاج منك

1. **«حتى تتم تسويته» معناها إيه بالظبط؟** في النظام النهاردة مفيش طريقة تسوّي دفعة من غير فلوس تتحرك: الطريقة الوحيدة الـappend-only هي عكس الدفعة، والعكس بيرجّع الكاش للدرج أو الخزينة. لو تقصد «عكس الدفعة»، يبقى الرفض يفتح بعد العكس بس. لو تقصد «قيد معاكس من غير فلوس»، ده نوع جديد محتاج تصميم وmigration وموافقتك.
2. **المنع على كل أنواع التوريد ولا الآجل بس؟** كلامك مطلق: «لا يُسمح برفض توريد عليه دفعة مسجلة». هنفذ على المطلق (يعني T7 موجود) إلا لو قلت الآجل بس.
3. **الحالات التاريخية:** بعد ما تشوف أرقام استعلام ١، تختار لكل حالة (أ) أو (ب)، ولا تفضّل (ج٢) كنوع جديد يتعمل مرة واحدة. مفيش تسوية هتتعمل قبل كلمتك.

---

**الملفات اللي اتقرأت، لو عايز تراجع بنفسك:** `SupplierQueries.cs:124-174` · `MoneyLedgerRepository.cs:27-50` · `StockReceiptHandler.cs:344-423` · `StockReceipt.cs:192-277` · `SupplierPaymentsHandler.cs:57-230` · `SupplierPayment.cs:47-108` · `admin-supplier-payments.tsx:27-34, 103, 118, 133` · `admin-suppliers.tsx:149` · `admin-products.tsx:183-219, 258-272`.
