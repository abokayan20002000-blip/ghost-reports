# قفل تسوية الخزينة: المسار الكامل، وهل الخطر حقيقي

**المرجع:** `youssef-elqady/GHOST-2.0` @ `a87adce7344f3644a3b0dc23f86697c95f11df53`
**التاريخ:** 18 ديسمبر 2026 · **نوع العمل:** تحليل وقراءة كود فقط

**حدود الجلسة:** الريبو اتعمل له clone، واتعمل `git checkout` على الـSHA ده في detached HEAD. `git status --short` فاضي، ومفيش branch ولا commit ولا push ولا ملف اتغيّر. التحليل كله من الكود المقروء. **مفيش تشغيل** على SQL Server في الجلسة دي، فالفرق بين "مثبت من الكود" و"محتاج تشغيل على الجهاز" مكتوب صريح في القسم ٣ والقسم ٦.

---

## 0) الحكم في سطر

**القفل مش موجود. والخطر حقيقي، بس نطاقه أضيق من "مفيش حماية".**

اللي بيحصل فعلًا في `a87adce`:

| جزء المسار | محمي؟ | بماذا |
|---|---|---|
| الدرج المفتوح (شيفت مفتوح) | **محمي** | `RowVersion` على صف `Shifts` + فحص `ExpectedCash` جوّه الدومين |
| نفس مفتاح الـidempotency (طلبين متطابقين) | **محمي** | unique index على `TreasuryDraws.IdempotencyKey` |
| شيفت **مقفول** (تسوية أو تحصيل بعد الساعات) | **مش محمي** | مفيش أي حاجة |
| `TreasuryCashIn` (استرداد أو دين محصّل، مفيش شيفت) | **مش محمي** | مفيش أي حاجة |

يعني الجملة اللي وصلتك صح، لكن الحاجة اللي بتهمه مش "القفل" في حد ذاته: الحاجة اللي بتهمه إن **فحص الرصيد** (الحارس اللي بيقول الفلوس دي موجودة ولا لأ) مش متسلسل مع الكتابة في الجزء اللي بيتخصم من شيفت مقفول أو من cash-in. النتيجة المحتملة: **فلوس تخرج أكتر من اللي في الخزنة، وما حدش يشوف الفرق في أي تقرير**.

---

## 1) المسار الكامل: من الـendpoint للـSQL

### 1.1 الخريطة

أربعة أبواب بتوصل لنفس الدالة `TreasuryHandler.SettleAsync`، وبابين تانيين للتحصيل والـcash-in:

```
POST /api/expenses               (Source = Treasury)  → ExpensesController.Record
POST /api/supplier-payments      (Source = Treasury)  → SupplierPaymentsController.Record
POST /api/admin-payables/{id}/settle                  → AdminPayablesController.Settle
POST /api/stock-receipts         (PaidFromTreasury)   → StockReceiptsController.Create
POST /api/treasury/collect                            → TreasuryController.Collect
POST /api/treasury/cash-in                            → TreasuryController.CashIn
        │
        ▼
ExpensesHandler.RecordAsync / SupplierPaymentsHandler.RecordAsync /
AdminPayablesHandler.SettleAsync / StockReceiptHandler.CreateAsync   → TreasuryHandler.SettleAsync
TreasuryController.Collect / CashIn         → TreasuryHandler.CollectAsync / RecordCashInAsync
        │
        ▼
TreasuryHandler.GetPoolAsync
  ├─ IShiftRepository.GetOpenShiftsWithCashAsync     (SELECT على Shifts + CashTransactions)
  ├─ ITreasuryRepository.GetLatestClosedShiftCashAsync  (SELECT شيفت + SELECT SUM على DrawParts)
  └─ ITreasuryRepository.GetCashInBalancesAsync      (SELECT كل الـcash-ins + SELECT SUM مجمّع)
        │
        ▼
TreasuryPoolCalculator.Compute → فحص Amount > PoolTotal → TreasuryPoolCalculator.Allocate
        │
        ▼
TreasuryDraw.Create + AddPart / AddCashInPart
+ (لو الجزء من درج مفتوح) Shift.RecordCash → صف CashTransactions جديد + ExpectedCash يتغيّر
+ IAuditTrail.Record
        │
        ▼
IUnitOfWork.SaveChangesAsync   (المستدعي بيفضل هو اللي بيحفظ في مسار التسوية، والـhandler بيحفظ بنفسه في التحصيل والـcash-in)
```

المفتاح اللي لازم يتشاف: **`TreasuryHandler` نفسه مفيهوش `IWriteTransaction`**. بياخد أربع تبعيات بس (`IShiftRepository`, `ITreasuryRepository`, `IUnitOfWork`, `IAuditTrail`)، ومفيش transaction صريحة جوّاه، ومفيش applock، ومفيش UPDLOCK. باب توريد المخزون هو الوحيد اللي بيوصل له ومعاه transaction، لكن القفل فيها على مفتاح الإيصال مش على مفتاح الخزينة (`StockReceiptHandler.cs:190` و`209`)، فبتحمي الدرج المفتوح وتسيب الجزء المقفل مكشوف زي ما هو.

### 1.2 الـendpoints

<p class="cap" dir="ltr"><code>backend/src/GHOST.API/Controllers/TreasuryController.cs:10-78</code></p>

```csharp
/// <summary>The venue's one treasury and the owner's collections from it. Admin only: staff never see these amounts.</summary>
[ApiController]
[Authorize(Policy = AuthorizationPolicies.AdminOnly)]
[Route("api/treasury")]
public sealed class TreasuryController : ControllerBase
{
    private readonly TreasuryHandler _handler;
    private readonly ICurrentUser _currentUser;

    public TreasuryController(TreasuryHandler handler, ICurrentUser currentUser)
    {
        _handler = handler;
        _currentUser = currentUser;
    }

    public sealed record CollectRequest(decimal? Amount, string? Reason, string? IdempotencyKey);

    /// <summary>The reason the money moved, from the owner's fixed list: 1 = a debt collected, 2 = a refund paid back.</summary>
    public sealed record CashInRequest(decimal? Amount, int? Purpose, string? IdempotencyKey);

    /// <summary>What the owner can collect right now.</summary>
    [HttpGet("pool")]
    public async Task<IActionResult> Pool(CancellationToken cancellationToken)
    {
        var result = await _handler.GetPoolAsync(cancellationToken);
        return result.IsSuccess ? Ok(result.Value) : BadRequest(new { error = result.Error });
    }

    /// <summary>
    /// Cash the Admin brings into the treasury with no shift open. The reason is from his fixed list, never free text.
    /// A refund (2) is recorded by the refund itself, against the invoice it pays back, so this endpoint takes a debt
    /// collected (1) only - money leaving the treasury always has something it is paying back.
    /// </summary>
    [HttpPost("cash-in")]
    public async Task<IActionResult> CashIn([FromBody] CashInRequest request, CancellationToken cancellationToken)
    {
        if (_currentUser.UserId is not { } actorId) return Unauthorized();

        if (request.Amount is not { } amount)
            return RequestField.Missing("amount");
        if (request.Purpose is not { } purpose)
            return RequestField.Missing("purpose");
        if (purpose != (int)GHOST.Domain.Entities.TreasuryCashPurpose.DebtCollection)
            return BadRequest(new { error = "Only a collected debt can be entered here. A refund is recorded from the invoice it pays back." });

        var result = await _handler.RecordCashInAsync(
            new RecordTreasuryCashInCommand(actorId, amount, GHOST.Domain.Entities.TreasuryCashPurpose.DebtCollection, null, request.IdempotencyKey),
            cancellationToken);
        return result.IsSuccess
            ? StatusCode(StatusCodes.Status201Created, result.Value)
            : BadRequest(new { error = result.Error });
    }

    [HttpPost("collect")]
    public async Task<IActionResult> Collect([FromBody] CollectRequest request, CancellationToken cancellationToken)
    {
        var actorId = _currentUser.UserId;
        if (actorId is null) return Unauthorized();

        if (request.Amount is not { } amount)
            return RequestField.Missing("amount");

        var result = await _handler.CollectAsync(
            new CollectFromTreasuryCommand(actorId.Value, amount, request.Reason, request.IdempotencyKey),
            cancellationToken);
        return result.IsSuccess
            ? StatusCode(StatusCodes.Status201Created, result.Value)
            : BadRequest(new { error = result.Error });
    }
```

<p class="cap" dir="ltr"><code>backend/src/GHOST.API/Controllers/ExpensesController.cs:16-105</code></p>

```csharp
[ApiController]
[Authorize(Policy = AuthorizationPolicies.AdminOnly)]
[Route("api/expenses")]
public sealed class ExpensesController : ControllerBase
{
    private readonly ExpensesHandler _handler;
    private readonly IExpenseQueries _queries;
    private readonly ICurrentUser _currentUser;

    public ExpensesController(ExpensesHandler handler, IExpenseQueries queries, ICurrentUser currentUser)
    {
        _handler = handler;
        _queries = queries;
        _currentUser = currentUser;
    }

    public sealed record RecordExpenseRequest(
        string Category,
        decimal? Amount,
        DateTimeOffset? PaidAt,
        MoneySource? Source,
        Guid? StaffUserId,
        string? Note,
        string? IdempotencyKey,
        int CoveredMonths = 1,
        bool? OverApprovedAcknowledged = null,
        string? SalaryMonth = null);

    public sealed record ReverseExpenseRequest(string? Reason);

    /// <summary>The salary month a payment settles, as yyyy-MM. Null when the caller left it out.</summary>
    private static DateOnly? SalaryMonthOf(string? month)
        => string.IsNullOrWhiteSpace(month) || !DateOnly.TryParseExact(month.Trim() + "-01", "yyyy-MM-dd", out var parsed)
            ? null
            : parsed;

    [HttpGet]
    public async Task<IActionResult> List(
        [FromQuery] DateTimeOffset? from,
        [FromQuery] DateTimeOffset? to,
        CancellationToken cancellationToken)
    {
        var end = to ?? GhostClock.UtcNow;
        var start = from ?? new DateTimeOffset(end.Year, end.Month, 1, 0, 0, 0, end.Offset);
        if (end <= start)
            return BadRequest(new { error = "The end of the range must be after its start." });

        return Ok(await _queries.ListAsync(start, end, cancellationToken));
    }

    [HttpGet("categories")]
    public async Task<IActionResult> Categories(CancellationToken cancellationToken)
        => Ok(await _queries.GetCategoriesAsync(cancellationToken));

    [HttpPost]
    public async Task<IActionResult> Record([FromBody] RecordExpenseRequest request, CancellationToken cancellationToken)
    {
        if (_currentUser.UserId is not { } actorId)
            return Unauthorized();

        if (request.Amount is not { } amount)
            return RequestField.Missing("amount");
        // Where the money came from decides whether the drawer moves at all, and 0 is not one of the three answers:
        // an omitted source used to record an expense that no drawer and no treasury had paid.
        if (request.Source is not { } source)
            return RequestField.Missing("source");

        var result = await _handler.RecordAsync(
            new RecordExpenseEntryCommand(
                actorId,
                request.Category,
                amount,
                request.PaidAt ?? GhostClock.UtcNow,
                source,
                request.StaffUserId,
                request.Note,
                request.IdempotencyKey,
                request.CoveredMonths,
                request.OverApprovedAcknowledged == true,
                SalaryMonthOf(request.SalaryMonth)),
            cancellationToken);

        if (result.IsSuccess)
            return StatusCode(StatusCodes.Status201Created, result.Value);
        // A caller that skipped the confirmation gets a code it can act on, not just a sentence: the screen opens the
        // warning with the numbers it already holds and resends with the flag.
        if (result.Error == SalaryPayPolicy.OverApprovedMessage)
            return BadRequest(new { error = result.Error, code = "SalaryOverApproved" });
        return BadRequest(new { error = result.Error });
    }
```

### 1.3 الـhandler: التسوية

<p class="cap" dir="ltr"><code>backend/src/GHOST.Application/Cash/TreasuryHandler.cs:89-122</code></p>

```csharp
/// <summary>
/// The owner collects cash from the venue's one treasury (admin only; the caller checks the role).
/// While a shift is open the pool is that drawer's expected cash, and the collection leaves it as an
/// OwnerCollection cash entry. With no shift open the pool is the latest closed shift's counted cash
/// minus earlier collections from it. Money that came into the treasury outside a drawer - a debt
/// collected, or a refund paid back - is part of the same pool and can be collected or spent from it.
/// The whole collection is refused when the pool is short.
/// </summary>
public sealed class TreasuryHandler
{
    private readonly IShiftRepository _shifts;
    private readonly ITreasuryRepository _treasury;
    private readonly IUnitOfWork _unitOfWork;
    private readonly IAuditTrail _auditTrail;

    public TreasuryHandler(IShiftRepository shifts, ITreasuryRepository treasury, IUnitOfWork unitOfWork, IAuditTrail auditTrail)
    {
        _shifts = shifts;
        _treasury = treasury;
        _unitOfWork = unitOfWork;
        _auditTrail = auditTrail;
    }

    public async Task<Result<TreasuryPool>> GetPoolAsync(CancellationToken cancellationToken = default)
    {
        var open = await _shifts.GetOpenShiftsWithCashAsync(cancellationToken);
        if (open.Count > 1)
            return Result<TreasuryPool>.Failure("More than one shift is open. Close the extra shift first.");

        var closed = open.Count == 1 ? null : await _treasury.GetLatestClosedShiftCashAsync(cancellationToken);
        var cashIns = await _treasury.GetCashInBalancesAsync(cancellationToken);

        return Result<TreasuryPool>.Success(TreasuryPoolCalculator.Compute(open, closed, cashIns));
    }
```

<p class="cap" dir="ltr"><code>backend/src/GHOST.Application/Cash/TreasuryHandler.cs:203-292</code></p>

```csharp
    public async Task<Result<TreasurySettlementSnapshot>> SettleAsync(
        TreasurySettlementCommand command,
        CancellationToken cancellationToken = default)
    {
        if (command.ActorUserId == Guid.Empty)
            return Result<TreasurySettlementSnapshot>.Failure("The acting user is required.");
        if (command.SourceId == Guid.Empty || string.IsNullOrWhiteSpace(command.SourceType))
            return Result<TreasurySettlementSnapshot>.Failure("The settlement source is required.");

        var key = string.IsNullOrWhiteSpace(command.IdempotencyKey) ? null : $"settle:{command.IdempotencyKey.Trim()}";
        if (key is not null)
        {
            var existing = await _treasury.FindDrawByIdempotencyKeyAsync(key, cancellationToken);
            if (existing is not null)
            {
                if (existing.Amount != command.Amount)
                    return Result<TreasurySettlementSnapshot>.Failure("This idempotency key was already used for a different cash movement.");
                return Result<TreasurySettlementSnapshot>.Success(new TreasurySettlementSnapshot(existing.Id, null, null));
            }
        }

        TreasuryDraw draw;
        try
        {
            draw = TreasuryDraw.Create(command.ActorUserId, command.Amount, command.Reason, key);
        }
        catch (BusinessRuleValidationException exception)
        {
            return Result<TreasurySettlementSnapshot>.Failure(exception.Message);
        }

        var pool = await GetPoolAsync(cancellationToken);
        if (!pool.IsSuccess)
            return Result<TreasurySettlementSnapshot>.Failure(pool.Error!);
        if (command.Amount > pool.Value!.PoolTotal)
            return Result<TreasurySettlementSnapshot>.Failure("The treasury does not hold enough cash for this payment.");

        var allocation = TreasuryPoolCalculator.Allocate(pool.Value, command.Amount);
        if (allocation.Count == 0 || allocation.Sum(part => part.Amount) != command.Amount)
            return Result<TreasurySettlementSnapshot>.Failure("The treasury does not hold enough cash for this payment.");

        try
        {
            Guid? cashId = null;
            Guid? shiftId = null;
            foreach (var part in allocation)
            {
                if (part.CashInId is { } cashInId)
                {
                    draw.AddCashInPart(cashInId, part.Amount);
                    continue;
                }

                if (part.ShiftId is not { } partShiftId)
                    return Result<TreasurySettlementSnapshot>.Failure("The treasury does not hold enough cash for this payment.");

                if (!part.ShiftWasOpen)
                {
                    draw.AddPart(partShiftId, part.Amount, shiftWasOpen: false);
                    continue;
                }

                var shift = await _shifts.GetWithCashAsync(partShiftId, cancellationToken);
                if (shift is null)
                    return Result<TreasurySettlementSnapshot>.Failure("Shift was not found.");

                var movement = shift.RecordCash(
                    command.CashType, CashDirection.Out, part.Amount,
                    command.ActorUserId, draw.Reason, command.Category,
                    beneficiaryUserId: command.BeneficiaryUserId,
                    sourceType: command.SourceType, sourceId: command.SourceId,
                    idempotencyKey: key is null ? null : $"{key}:cash:{draw.Parts.Count}");
                cashId ??= movement.Id;
                shiftId ??= shift.Id;
                draw.AddPart(shift.Id, part.Amount, shiftWasOpen: true);
            }

            await _treasury.AddDrawAsync(draw, cancellationToken);
            _auditTrail.Record(
                command.ActorUserId, "Treasury.Settled", "TreasuryDraw", draw.Id.ToString(),
                JsonSerializer.Serialize(new { amount = draw.Amount, reason = draw.Reason, cashType = command.CashType.ToString(), sourceType = command.SourceType, sourceId = command.SourceId, parts = draw.Parts.Select(p => new { p.ShiftId, p.CashInId, p.Amount, p.ShiftWasOpen }) }));
            // The caller saves: the settlement and its business row (expense / supplier payment) commit atomically.

            return Result<TreasurySettlementSnapshot>.Success(new TreasurySettlementSnapshot(draw.Id, cashId, shiftId));
        }
        catch (BusinessRuleValidationException exception)
        {
            return Result<TreasurySettlementSnapshot>.Failure(exception.Message);
        }
    }
```

### 1.4 الـhandler: التحصيل

<p class="cap" dir="ltr"><code>backend/src/GHOST.Application/Cash/TreasuryHandler.cs:294-386</code></p>

```csharp
    public async Task<Result<TreasuryCollectionSnapshot>> CollectAsync(
        CollectFromTreasuryCommand command,
        CancellationToken cancellationToken = default)
    {
        if (command.ActorUserId == Guid.Empty)
            return Result<TreasuryCollectionSnapshot>.Failure("The collecting user is required.");

        var key = string.IsNullOrWhiteSpace(command.IdempotencyKey) ? null : command.IdempotencyKey.Trim();
        if (key is not null)
        {
            var existing = await _treasury.FindDrawByIdempotencyKeyAsync(key, cancellationToken);
            if (existing is not null)
            {
                if (existing.Amount != command.Amount)
                    return Result<TreasuryCollectionSnapshot>.Failure("This idempotency key was already used for a different cash movement.");
                var poolNow = await GetPoolAsync(cancellationToken);
                return Result<TreasuryCollectionSnapshot>.Success(new TreasuryCollectionSnapshot(
                    existing.Id, existing.Amount, poolNow.IsSuccess ? poolNow.Value!.PoolTotal : 0m));
            }
        }

        TreasuryDraw draw;
        try
        {
            draw = TreasuryDraw.Create(command.ActorUserId, command.Amount, command.Reason ?? string.Empty, key);
        }
        catch (BusinessRuleValidationException exception)
        {
            return Result<TreasuryCollectionSnapshot>.Failure(exception.Message);
        }

        var pool = await GetPoolAsync(cancellationToken);
        if (!pool.IsSuccess)
            return Result<TreasuryCollectionSnapshot>.Failure(pool.Error!);

        if (command.Amount > pool.Value!.PoolTotal)
            return Result<TreasuryCollectionSnapshot>.Failure("The treasury does not hold enough cash for this collection.");

        var allocation = TreasuryPoolCalculator.Allocate(pool.Value, command.Amount);
        if (allocation.Count == 0 || allocation.Sum(part => part.Amount) != command.Amount)
            return Result<TreasuryCollectionSnapshot>.Failure("The treasury does not hold enough cash for this collection.");

        try
        {
            var index = 0;
            foreach (var part in allocation)
            {
                index++;
                if (part.CashInId is { } cashInId)
                {
                    draw.AddCashInPart(cashInId, part.Amount);
                    continue;
                }

                if (part.ShiftId is not { } partShiftId)
                    return Result<TreasuryCollectionSnapshot>.Failure("The treasury does not hold enough cash for this collection.");

                if (!part.ShiftWasOpen)
                {
                    draw.AddPart(partShiftId, part.Amount, shiftWasOpen: false);
                    continue;
                }

                var shift = await _shifts.GetWithCashAsync(partShiftId, cancellationToken);
                if (shift is null)
                    return Result<TreasuryCollectionSnapshot>.Failure("Shift was not found.");

                shift.RecordCash(
                    CashTransactionType.OwnerCollection, CashDirection.Out, part.Amount,
                    command.ActorUserId, draw.Reason, "OwnerCollection",
                    sourceType: "TreasuryDraw", sourceId: draw.Id,
                    idempotencyKey: key is null ? null : $"treasury:{key}:{index}");
                draw.AddPart(shift.Id, part.Amount, shiftWasOpen: true);
            }

            await _treasury.AddDrawAsync(draw, cancellationToken);
            _auditTrail.Record(
                command.ActorUserId, "Treasury.OwnerCollected", "TreasuryDraw", draw.Id.ToString(),
                JsonSerializer.Serialize(new { amount = draw.Amount, reason = draw.Reason, parts = draw.Parts.Select(p => new { p.ShiftId, p.CashInId, p.Amount, p.ShiftWasOpen }) }));
            await _unitOfWork.SaveChangesAsync(cancellationToken);

            return Result<TreasuryCollectionSnapshot>.Success(new TreasuryCollectionSnapshot(
                draw.Id, draw.Amount, pool.Value.PoolTotal - draw.Amount));
        }
        catch (BusinessRuleValidationException exception)
        {
            return Result<TreasuryCollectionSnapshot>.Failure(exception.Message);
        }
        catch (PersistenceConflictException exception)
        {
            return Result<TreasuryCollectionSnapshot>.Failure(exception.Message);
        }
    }
```

### 1.5 الـhandler: الـcash-in (والاسترداد)

<p class="cap" dir="ltr"><code>backend/src/GHOST.Application/Cash/TreasuryHandler.cs:146-198</code></p>

```csharp
    public async Task<Result<TreasuryCashInSnapshot>> RecordCashInAsync(
        RecordTreasuryCashInCommand command,
        CancellationToken cancellationToken = default)
    {
        if (command.ActorUserId == Guid.Empty)
            return Result<TreasuryCashInSnapshot>.Failure("The acting user is required.");

        var key = string.IsNullOrWhiteSpace(command.IdempotencyKey) ? null : command.IdempotencyKey.Trim();
        if (key is not null && await _treasury.FindCashInByIdempotencyKeyAsync(key, cancellationToken) is { } already)
        {
            if (already.Amount != command.Amount || already.Purpose != command.Purpose)
                return Result<TreasuryCashInSnapshot>.Failure("This idempotency key was already used for a different cash movement.");
            return Result<TreasuryCashInSnapshot>.Success(Snapshot(already));
        }

        TreasuryCashIn cashIn;
        try
        {
            // A named source wins over the debt link: a reversal points at the movement it gives back.
            var (sourceType, sourceId) = command.SourceId is { } linked
                ? (command.SourceType, (Guid?)linked)
                : (command.ManualDebtId is null ? null : nameof(ManualDebt), command.ManualDebtId);
            cashIn = TreasuryCashIn.Create(
                command.Amount,
                command.Purpose,
                command.ActorUserId,
                sourceType,
                sourceId,
                key);
        }
        catch (BusinessRuleValidationException exception)
        {
            return Result<TreasuryCashInSnapshot>.Failure(exception.Message);
        }

        // A refund is paid out of cash the venue really holds: the pool must cover it before anything is written.
        if (cashIn.IsOutflow)
        {
            var pool = await GetPoolAsync(cancellationToken);
            if (!pool.IsSuccess)
                return Result<TreasuryCashInSnapshot>.Failure(pool.Error!);
            if (command.Amount > pool.Value!.PoolTotal)
                return Result<TreasuryCashInSnapshot>.Failure("The treasury does not hold enough cash for this refund.");
        }

        await _treasury.AddCashInAsync(cashIn, cancellationToken);
        _auditTrail.Record(
            command.ActorUserId, "Treasury.CashIn", "TreasuryCashIn", cashIn.Id.ToString(),
            JsonSerializer.Serialize(new { cashIn.Amount, purpose = cashIn.Purpose.ToString(), cashIn.SourceType, cashIn.SourceId }));
        await _unitOfWork.SaveChangesAsync(cancellationToken);

        return Result<TreasuryCashInSnapshot>.Success(Snapshot(cashIn));
    }
```

### 1.6 حساب الرصيد وتوزيعه

<p class="cap" dir="ltr"><code>backend/src/GHOST.Application/Cash/TreasuryPool.cs:24-93</code></p>

```csharp
public static class TreasuryPoolCalculator
{
    public static TreasuryPool Compute(
        IReadOnlyList<Shift> openShifts,
        ClosedShiftCashSnapshot? latestClosed,
        IReadOnlyList<TreasuryCashInBalance> cashIns)
    {
        var openShift = openShifts.Count == 1 ? openShifts[0] : null;
        var openDrawer = openShift?.ExpectedCash ?? 0m;

        var uncollected = new List<UncollectedClosedShift>();
        var closedLeft = 0m;
        if (openShift is null && latestClosed is not null)
        {
            var left = Math.Max(0m, latestClosed.ActualCash - latestClosed.AlreadyCollected);
            closedLeft = left;
            uncollected.Add(new UncollectedClosedShift(latestClosed.ShiftId, latestClosed.ActualCash, latestClosed.AlreadyCollected, left));
        }

        var cashInTotal = cashIns.Sum(cashIn => cashIn.SignedRemaining);
        var total = openDrawer + closedLeft + cashInTotal;

        return new TreasuryPool(
            total < 0m ? 0m : total,
            openShift?.Id,
            openDrawer,
            uncollected,
            cashIns);
    }

    /// <summary>
    /// Splits an amount leaving the treasury across what really holds it: the open drawer first, then a closed shift's
    /// counted cash, then the money that came in outside a drawer, oldest first. An empty or short result means the pool
    /// cannot cover the amount and the caller must refuse before anything is written.
    /// </summary>
    public static IReadOnlyList<TreasuryAllocation> Allocate(TreasuryPool pool, decimal amount)
    {
        var left = amount;
        var parts = new List<TreasuryAllocation>();
        if (left <= 0m)
            return parts;

        if (pool.OpenShiftId is { } openShiftId && pool.OpenDrawerCash > 0m)
        {
            var take = Math.Min(left, pool.OpenDrawerCash);
            parts.Add(new TreasuryAllocation(openShiftId, null, true, take));
            left -= take;
        }

        foreach (var closed in pool.UncollectedClosedShifts)
        {
            if (left <= 0m) break;
            var take = Math.Min(left, closed.Uncollected);
            if (take <= 0m) continue;
            parts.Add(new TreasuryAllocation(closed.ShiftId, null, false, take));
            left -= take;
        }

        foreach (var cashIn in pool.UnspentCashIns.OrderBy(c => c.CreatedAt).ThenBy(c => c.Id))
        {
            if (left <= 0m) break;
            if (cashIn.Purpose == TreasuryCashPurpose.Refund) continue;
            if (cashIn.Remaining <= 0m) continue;
            var take = Math.Min(left, cashIn.Remaining);
            parts.Add(new TreasuryAllocation(null, cashIn.Id, false, take));
            left -= take;
        }

        return parts;
    }
```

### 1.7 الـrepository: القراءات اللي الحارس بيقف عليها

<p class="cap" dir="ltr"><code>backend/src/GHOST.Infrastructure/Persistence/Repositories/TreasuryRepository.cs:14-58</code></p>

```csharp
    public async Task<ClosedShiftCashSnapshot?> GetLatestClosedShiftCashAsync(CancellationToken cancellationToken = default)
    {
        var shift = await _db.Shifts.AsNoTracking()
            .Where(s => s.Status == ShiftStatus.Closed && s.ActualCash != null && s.ClosedAt != null)
            .OrderByDescending(s => s.ClosedAt)
            .Select(s => new { s.Id, ActualCash = s.ActualCash!.Value, ClosedAt = s.ClosedAt!.Value })
            .FirstOrDefaultAsync(cancellationToken);
        if (shift is null) return null;

        // Only what left the drawer after the shift closed: a draw made while it was still open already lowered its
        // expected cash, so counting it here too would take it off the pool twice.
        var collected = await _db.Set<TreasuryDrawPart>().AsNoTracking()
            .Where(p => p.ShiftId == shift.Id && !p.ShiftWasOpen)
            .SumAsync(p => (decimal?)p.Amount, cancellationToken) ?? 0m;
        return new ClosedShiftCashSnapshot(shift.Id, shift.ActualCash, shift.ClosedAt, collected);
    }

    public async Task AddDrawAsync(TreasuryDraw draw, CancellationToken cancellationToken = default)
        => await _db.Set<TreasuryDraw>().AddAsync(draw, cancellationToken);

    public Task<TreasuryDraw?> FindDrawByIdempotencyKeyAsync(string key, CancellationToken cancellationToken = default)
        => _db.Set<TreasuryDraw>().Include(d => d.Parts).FirstOrDefaultAsync(d => d.IdempotencyKey == key, cancellationToken);

    public async Task<IReadOnlyList<TreasuryDraw>> ListDrawsAsync(CancellationToken cancellationToken = default)
        => await _db.Set<TreasuryDraw>().AsNoTracking().Include(d => d.Parts)
            .OrderByDescending(d => d.CreatedAt).Take(200).ToListAsync(cancellationToken);

    public async Task<IReadOnlyList<TreasuryCashInBalance>> GetCashInBalancesAsync(CancellationToken cancellationToken = default)
    {
        var cashIns = await _db.Set<TreasuryCashIn>().AsNoTracking()
            .Select(c => new { c.Id, c.Purpose, c.Amount, c.CreatedAt })
            .ToListAsync(cancellationToken);

        // What already left through an owner collection, per cash-in. A refund is never drawn: it has already gone out.
        var drawn = await _db.Set<TreasuryDrawPart>().AsNoTracking()
            .Where(p => p.CashInId != null)
            .GroupBy(p => p.CashInId!.Value)
            .Select(g => new { CashInId = g.Key, Amount = g.Sum(p => p.Amount) })
            .ToListAsync(cancellationToken);
        var drawnById = drawn.ToDictionary(x => x.CashInId, x => x.Amount);

        return cashIns
            .Select(c => new TreasuryCashInBalance(c.Id, c.Purpose, c.Amount, drawnById.GetValueOrDefault(c.Id), c.CreatedAt))
            .ToList();
    }
```

<p class="cap" dir="ltr"><code>backend/src/GHOST.Infrastructure/Persistence/Repositories/ShiftRepository.cs:17-33</code></p>

```csharp
    public Task<Shift?> GetWithCashAsync(
        Guid shiftId,
        CancellationToken cancellationToken = default)
    {
        return _dbContext.Shifts
            .Include(shift => shift.CashTransactions)
            .FirstOrDefaultAsync(shift => shift.Id == shiftId, cancellationToken);
    }

    public async Task<IReadOnlyList<Shift>> GetOpenShiftsWithCashAsync(CancellationToken cancellationToken = default)
    {
        return await _dbContext.Shifts
            .Include(shift => shift.CashTransactions)
            .Where(shift => shift.Status == GHOST.Domain.Enums.ShiftStatus.Open)
            .Take(2)
            .ToListAsync(cancellationToken);
    }
```

### 1.8 الكتابة في الدومين

<p class="cap" dir="ltr"><code>backend/src/GHOST.Domain/Entities/Shift.cs:93-138</code></p>

```csharp
    public CashTransaction RecordCash(
        CashTransactionType type,
        CashDirection direction,
        decimal amount,
        Guid createdById,
        string? reason = null,
        string? category = null,
        Guid? beneficiaryUserId = null,
        string? sourceType = null,
        Guid? sourceId = null,
        string? idempotencyKey = null)
    {
        if (Status != ShiftStatus.Open)
            throw new BusinessRuleValidationException("Cannot record cash on a closed shift.");

        if (type == CashTransactionType.OpeningBalance)
            throw new BusinessRuleValidationException("The opening balance is recorded when the shift opens.");

        var key = string.IsNullOrWhiteSpace(idempotencyKey) ? null : idempotencyKey.Trim();
        if (key is not null)
        {
            var existing = _cashTransactions.FirstOrDefault(item => item.IdempotencyKey == key);
            if (existing is not null)
            {
                if (existing.Type != type || existing.Direction != direction || existing.Amount != amount)
                    throw new BusinessRuleValidationException(
                        "This idempotency key was already used for a different cash movement.");

                return existing;
            }
        }

        var entry = CashTransaction.Create(
            Id, type, direction, amount, createdById, reason, category,
            beneficiaryUserId, sourceType, sourceId, key, GhostClock.UtcNow);

        var newExpected = ExpectedCash + entry.SignedAmount;
        if (newExpected < 0)
            throw new BusinessRuleValidationException(
                "The drawer does not hold enough cash for this movement.");

        _cashTransactions.Add(entry);
        ExpectedCash = newExpected;
        MarkAsUpdated();
        return entry;
    }
```

<p class="cap" dir="ltr"><code>backend/src/GHOST.Domain/Entities/TreasuryDraw.cs:28-66</code></p>

```csharp
    public static TreasuryDraw Create(Guid collectedById, decimal amount, string reason, string? idempotencyKey)
    {
        if (collectedById == Guid.Empty)
            throw new BusinessRuleValidationException("The collecting user is required.");
        if (amount <= 0)
            throw new BusinessRuleValidationException("Collected amount must be greater than zero.");
        if (decimal.Round(amount, 2) != amount)
            throw new BusinessRuleValidationException("Cash amount cannot have more than two decimal places.");
        if (string.IsNullOrWhiteSpace(reason))
            throw new BusinessRuleValidationException("A reason is required for OwnerCollection.");
        reason = reason.Trim();
        if (reason.Length > MaxReasonLength)
            throw new BusinessRuleValidationException($"Reason cannot exceed {MaxReasonLength} characters.");

        return new TreasuryDraw
        {
            Amount = amount,
            Reason = reason,
            CollectedById = collectedById,
            IdempotencyKey = string.IsNullOrWhiteSpace(idempotencyKey) ? null : idempotencyKey.Trim()
        };
    }

    public void AddPart(Guid shiftId, decimal amount, bool shiftWasOpen)
    {
        if (amount <= 0)
            throw new BusinessRuleValidationException("Collected amount must be greater than zero.");
        _parts.Add(new TreasuryDrawPart(Id, shiftId, amount, shiftWasOpen));
    }

    /// <summary>A part taken out of money that came into the treasury outside any drawer (owner, 11 Dec 2026).</summary>
    public void AddCashInPart(Guid cashInId, decimal amount)
    {
        if (cashInId == Guid.Empty)
            throw new BusinessRuleValidationException("The treasury cash-in is required.");
        if (amount <= 0)
            throw new BusinessRuleValidationException("Collected amount must be greater than zero.");
        _parts.Add(new TreasuryDrawPart(Id, cashInId, amount));
    }
```

### 1.9 الحفظ، والحمايات الوحيدة اللي موجودة

<p class="cap" dir="ltr"><code>backend/src/GHOST.Infrastructure/Persistence/UnitOfWork.cs:17-36</code></p>

```csharp
    public async Task<int> SaveChangesAsync(
        CancellationToken cancellationToken = default)
    {
        try
        {
            return await _dbContext.SaveChangesAsync(cancellationToken);
        }
        catch (DbUpdateConcurrencyException exception)
        {
            throw new PersistenceConflictException(
                "The data changed during this operation. Reload it and try again.",
                exception);
        }
        catch (DbUpdateException exception) when (IsUniqueConstraintViolation(exception))
        {
            throw new PersistenceConflictException(
                "This operation conflicts with an existing record. Refresh the data and try again.",
                exception);
        }
    }
```

<p class="cap" dir="ltr"><code>backend/src/GHOST.Infrastructure/Persistence/Configurations/TreasuryDrawConfiguration.cs:12-30</code></p>

```csharp
        builder.ToTable("TreasuryDraws", table =>
            table.HasCheckConstraint("CK_TreasuryDraws_Amount", "[Amount] > 0"));

        builder.HasKey(x => x.Id);
        builder.Property(x => x.Id).ValueGeneratedNever();
        builder.Property(x => x.Amount).IsRequired().HasColumnType("decimal(18,2)");
        builder.Property(x => x.Reason).IsRequired().HasMaxLength(TreasuryDraw.MaxReasonLength);
        builder.Property(x => x.IdempotencyKey).HasMaxLength(64);
        builder.Property(x => x.CreatedAt).IsRequired();
        builder.Property(x => x.UpdatedAt);

        builder.HasOne<ApplicationUser>().WithMany().HasForeignKey(x => x.CollectedById).OnDelete(DeleteBehavior.Restrict);

        builder.HasMany(x => x.Parts).WithOne().HasForeignKey(p => p.DrawId).OnDelete(DeleteBehavior.Restrict);
        builder.Navigation(x => x.Parts).UsePropertyAccessMode(PropertyAccessMode.Field);

        builder.HasIndex(x => x.IdempotencyKey).IsUnique().HasFilter("[IdempotencyKey] IS NOT NULL")
            .HasDatabaseName("UX_TreasuryDraws_IdempotencyKey");
    }
```

<p class="cap" dir="ltr"><code>backend/src/GHOST.Infrastructure/Persistence/Configurations/ShiftConfiguration.cs:60-64</code></p>

```csharp
        builder.Property(s => s.UpdatedAt);

        // SQL Server rowversion for optimistic concurrency.
        builder.Property<byte[]>("RowVersion")
            .IsRowVersion();
```

### 1.10 الـSQL اللي بيتصدر

الـLINQ في القسم 1.7 بيتحول لخمس جمل، والشكل ده مستخرج من الـLINQ نفسه، **مش مسجّل من سيرفر** في الجلسة دي:

```sql
-- 1) الشيفتات المفتوحة (GetOpenShiftsWithCashAsync)
SELECT TOP(2) s.*, c.*
FROM [Shifts] AS s LEFT JOIN [CashTransactions] AS c ON c.[ShiftId] = s.[Id]
WHERE s.[Status] = 1;                       -- Open
-- مفيش UPDLOCK، مفيش HOLDLOCK، مفيش hint. READ COMMITTED الافتراضي.

-- 2) آخر شيفت مقفول (GetLatestClosedShiftCashAsync)
SELECT TOP(1) s.[Id], s.[ActualCash], s.[ClosedAt]
FROM [Shifts] AS s
WHERE s.[Status] = 2 AND s.[ActualCash] IS NOT NULL AND s.[ClosedAt] IS NOT NULL
ORDER BY s.[ClosedAt] DESC;

-- 3) اللي اتاخد من الشيفت ده بعد القفل (نفس الدالة)
SELECT SUM(p.[Amount]) FROM [TreasuryDrawParts] AS p
WHERE p.[ShiftId] = @id AND p.[ShiftWasOpen] = 0;

-- 4) أرصدة الـcash-in (GetCashInBalancesAsync)
SELECT c.[Id], c.[Purpose], c.[Amount], c.[CreatedAt] FROM [TreasuryCashIns] AS c;
SELECT p.[CashInId], SUM(p.[Amount]) FROM [TreasuryDrawParts] AS p
WHERE p.[CashInId] IS NOT NULL GROUP BY p.[CashInId];

-- 5) الكتابة: واحد INSERT في [TreasuryDraws]، وواحد لكل [TreasuryDrawParts]،
--    و(لو الجزء من درج مفتوح) INSERT في [CashTransactions] + UPDATE [Shifts] ... WHERE [RowVersion] = @original
```

ملاحظة مهمة على الجملة 2 و3: الحارس بيقرأ رقمين في **جملتين منفصلتين** مش في لقطة واحدة، فمش بس إن قارئين بيتسابقوا، القارئ الواحد ممكن يشوف `ActualCash` قبل تحصيل و`AlreadyCollected` بعده. ده بيوسّع النافذة، مش بس بيخليها موجودة.

---

## 2) كل عملية على المسار ممكن concurrency يأثر عليها

| # | العملية | الموضع | طلبين في نفس اللحظة |
|---|---|---|---|
| 1 | قراءة الشيفتات المفتوحة | `ShiftRepository.cs:26` | الاتنين بيقروا نفس الصفوف. مفيش قفل، مفيش نسخة ثابتة |
| 2 | قراءة آخر شيفت مقفول + المحصّل منه | `TreasuryRepository.cs:14-29` | الاتنين بيقروا نفس `ActualCash` ونفس `AlreadyCollected` |
| 3 | قراءة أرصدة الـcash-in | `TreasuryRepository.cs:41-58` | نفس الشيء: نفس `Amount` ونفس `Drawn` |
| 4 | فحص `Amount > PoolTotal` | `TreasuryHandler.cs:237` و`329` | الفحص بيتم على أرقام قديمة، فهو **check-then-act** خالص |
| 5 | `Allocate` | `TreasuryPool.cs:59-93` | الاتنين بيوزعوا على نفس المصدر، وكل واحد فاكر إن المصدر لسه كامل |
| 6 | فحص مفتاح الـidempotency | `TreasuryHandler.cs:215` و`304` | الاتنين `null`، وبعدين الاتنين بيحاولوا يكتبوا. الـunique index بيمنع التكرار، بس اللي بيخسر بياخد استثناء مش نتيجة أصلية |
| 7 | `draw.AddPart(shiftId, ..., shiftWasOpen: false)` | `TreasuryHandler.cs:261` و`353` | **INSERT بس، مفيش صف بيتحدّث**. صفر حماية: مفيش RowVersion ولا قفل على الشيفت المقفول |
| 8 | `draw.AddCashInPart(...)` | `TreasuryHandler.cs:252` و`344` | نفس الشيء: `TreasuryCashIn` مش بيتحدّث، فمفيش حماية |
| 9 | `shift.RecordCash(...)` على درج مفتوح | `TreasuryHandler.cs:269` و`361` | الاتنين بيغيّروا `ExpectedCash` على نفس الصف، والـ`RowVersion` بيوقف التاني (`Shift.cs:136` + `ShiftConfiguration.cs:62-64`) |
| 10 | `SaveChangesAsync` | `UnitOfWork.cs:17-36` | `SaveChanges` واحد = transaction ضمنية واحدة: الـdraw وأجزاؤه كلهم أو مفيش حاجة منهم. بيمنع "نص draw"، **مش بيمنع draw تاني** |
| 11 | صف الـaudit | `TreasuryHandler.cs:281` و`370` | جوّه نفس الحفظ، مفيش تسلسل |
| 12 | فحص "أكتر من شيفت مفتوح" | `TreasuryHandler.cs:114-116` | فحص قراءة بس، لو الفتح نفسه اتسابق ممكن يوصل للرفض، وده رفض آمن |
| 13 | استرداد بلا شيفت (refund) | `TreasuryHandler.cs:181-189` | فحص الرصيد ثم INSERT: نفس ثقب #4/#8. استردادين ٨٠٠ على رصيد ١٠٠٠ الاتنين بيعدّوا |
| 14 | عكس مصروف دُفع من الخزينة | `ExpensesHandler.cs:209` و`268-279` | محمي بـunique index على (`ShiftId`, `IdempotencyKey`) + `catch` في `ExpensesHandler.cs:300`. مش من عيلة الثقب اللي فوق |
| 15 | تسجيل التعارض للعميل | `SalesController.cs:143`، `StockReceiptsController.cs:124`، `AdminPayablesHandler.cs:157`، `TreasuryHandler.cs:382` | `PersistenceConflictException` متلقطة في الأربعة دول بس. على `/api/expenses` و`/api/supplier-payments` و`/api/treasury/cash-in` مفيش لقطة، فالنتيجة **500** |
| 16 | تسوية من باب توريد المخزون | `StockReceiptHandler.cs:190` و`268` | الـtransaction موجودة والقفل على مفتاح الإيصال. إيصالين **مختلفين** بيدفعوا من الخزينة في نفس اللحظة بيدخلوا الاتنين، ونفس فحص الرصيد بيتكرر على قراءة قديمة |
| 17 | استرداد عند رفض إيصال دُفع من الخزينة | `StockReceiptHandler.cs:381` | `RejectAsync` مفيهاش `BeginAsync` خالص: الـcash-in بيتضاف من غير transaction ولا قفل، ونفس فحص الرصيد في `TreasuryHandler.cs:181-189` |

الخلاصة من الجدول: العمليات 1، 2، 3، 4، 5، 7، 8، 13، 17 هي الثقب. العمليات 6 و9 و16 محميتان جزئيًا (16 بالقفل بتاع الإيصال، وده مش بيحمي رصيد الخزينة)، والـ10 بيمنع الكتابة الناقصة بس.

---

## 3) السيناريو: طلبين، الترتيب بينهم، وحالة الفلوس

### 3.1 السيناريو اللي بيثبت الخطر (تحصيل بعد الساعات)

**الوضع الابتدائي:** آخر شيفت اتقفل بـ`ActualCash = 1000`، مفيش تحصيل سابق، مفيش شيفت مفتوح، مفيش cash-in.

**الطلب A:** `POST /api/treasury/collect` بجسم `{ "amount": 700, "reason": "تحصيل", "idempotencyKey": "kA" }`
**الطلب B:** نفس الطلب بالحرف، بس `idempotencyKey = "kB"` (دبّل كليك، أو تاب تاني، أو إعادة إرسال بعد رد بطيء).

| الوقت | الطلب A | الطلب B | حالة قاعدة البيانات |
|---|---|---|---|
| t0 | — | — | شيفت مقفول `ActualCash = 1000`، صفر `TreasuryDrawParts`، مفيش شيفت مفتوح |
| t1 | `GetOpenShiftsWithCashAsync` → صفر صفوف | `GetOpenShiftsWithCashAsync` → صفر صفوف | زي ما هي |
| t2 | `GetLatestClosedShiftCashAsync` → `ActualCash = 1000`, `AlreadyCollected = 0` | نفس القراءة بالحرف: `1000`, `0` | زي ما هي |
| t3 | `PoolTotal = 1000`، و`700 > 1000` غير صحيح → يعدّي | نفس الشيء: `PoolTotal = 1000` → يعدّي | زي ما هي |
| t4 | `FindDrawByIdempotencyKeyAsync("kA")` → `null` | `FindDrawByIdempotencyKeyAsync("kB")` → `null` | زي ما هي |
| t5 | `TreasuryDraw.Create` + `AddPart(shiftId, 700, shiftWasOpen: false)` + `AddDrawAsync` + `SaveChanges` → **commit** | — | صف draw بـ700 + جزء 700 على الشيفت المقفول |
| t6 | — | نفس الكتابة بمفتاح مختلف → **commit** | صف draw تاني بـ700 + جزء 700 على **نفس** الشيفت |
| t7 | الرد: نجاح، 700 اتحصّلوا | الرد: نجاح، 700 اتحصّلوا | مجموع الأجزاء على الشيفت = **1400** |

**حالة الفلوس بعد الطلبين:**

- الكاش اللي خرج من الخزنة: **1400**.
- الكاش اللي كان فيها: **1000**.
- الفرق: **400** مش مسجّل في أي مكان. مش دين على حد، مش عجز شيفت، مش سطر في تقرير. صاحب المكان خد 400 جنيه مش بتوعه.
- والأسوأ: الشاشة بعدها بتقرأ `AlreadyCollected = 1400`، و`TreasuryPoolCalculator.Compute` بيحسب `Math.Max(0m, 1000 - 1400) = 0` (`TreasuryPool.cs:38`)، فالـpool بيقول **صفر** وكل حاجة شكلها متظبطة. `Math.Max` هنا مش خطأ في حد ذاته، بس هو اللي بيحوّل السحب الزيادة لحالة مسكوت عنها بدل ما تبان.

### 3.2 نفس الشكل بثلاث صور تانية

| الصورة | الوضع الابتدائي | الطلبان | النتيجة |
|---|---|---|---|
| مرتبات بعد الساعات | شيفت مقفول بـ1000 | مصروف مرتبات 700 من الخزينة + مصروف مرتبات 700 من الخزينة (مفتاحين) | 1400 مدفوعين من 1000 |
| تحصيل من cash-in | cash-in دين محصّل 800، مفيش شيفت | تحصيلان 700 | `Remaining = 800 - 1400 = -600`، والـpool بيتقص لصفر |
| استرداد بلا شيفت | pool = 1000 | استردادان 800 | 1600 اترجعوا من 1000 |

### 3.3 الصورة اللي **مش** فيها خطر (ولازم تتقال، لأنها بتحدد حجم الإصلاح)

نفس السباق على **درج مفتوح**: شيفت مفتوح بـ`ExpectedCash = 1000`، طلبان كل واحد 700 من الخزينة.

- الاتنين بيقروا `ExpectedCash = 1000` ويعدّوا الفحص.
- الاتنين بينادوا `shift.RecordCash(...)` → كل واحد بيغيّر `ExpectedCash` في الـDbContext بتاعه لـ300 ويعلّم الصف كـUpdated.
- الطلب الأول بيحفظ: `UPDATE [Shifts] SET [ExpectedCash] = 300 ... WHERE [Id] = @id AND [RowVersion] = @r1` → صف واحد اتأثر → commit.
- الطلب التاني بيحفظ: نفس الـUPDATE بنفس `@r1` → **صفر صفوف** → `DbUpdateConcurrencyException` → `UnitOfWork.cs:24-29` بيحوّلها `PersistenceConflictException`.
- النتيجة: الفلوس **سليمة** (700 بس اللي خرجوا)، لكن اللي خسر بياخد رد مختلف حسب الباب: على `/api/treasury/collect` بيرجع 400 برسالة `The data changed during this operation. Reload it and try again.` (`TreasuryHandler.cs:382-385`)، وعلى `/api/admin-payables/{id}/settle` رسالة مفهومة (`AdminPayablesHandler.cs:157-165`)، لكن على `/api/expenses` و`/api/supplier-payments` الاستثناء مش متلقط في أي مستوى، فالرد **500**.

يعني: الـ`RowVersion` أنقذ الحالة دي بالغلط، مش بالتصميم. ومش بينفع في الحالتين التانيين لأن مفيش صف بيتحدّث فيهم أصلًا.

### 3.4 هل الخطر "مثبت من الكود" ولا محتاج تشغيل؟

**مثبت من الكود إن النافذة موجودة**، والسبب ثلاث حقائق كل واحدة كافية لوحدها:

1. الحارس (سطر 4 في الجدول) بيقرأ رصيد، وبعدين بيكتب، ومفيش أي حاجة بتمنع حد تاني يقرأ ويكتب في النص. مفيش قفل، ولا transaction، ولا عزل أعلى من READ COMMITTED.
2. الكتابة في الحالتين المكشوفين **INSERT فقط** (سطور 7 و8 في الجدول)، ومفيش صف بيتحدّث، فمفيش `RowVersion` ولا قفل صف بيدخل في اللعبة.
3. مفيش أي آلية في قاعدة البيانات بتحمي الرصيد. الـconstraints الموجودة كلها على شكل الصف مش على مجموعه: `CK_TreasuryDraws_Amount` (المبلغ > 0)، `CK_TreasuryDrawParts_Amount` (الجزء > 0)، `CK_TreasuryDrawParts_Source` (مصدر واحد بالظبط). ومفيش trigger على `TreasuryDraws` أو `TreasuryDrawParts` (الـtriggers في الريبو كلها append-only على `CashTransactions` و`StockMovements` و`AuditLogs`).

**اللي محتاج تشغيل** هو التكرار والاحتمال، مش الوجود: إيه نسبة حصوله على الجهاز، وهل الـinterleaving ده بيقع فعلًا تحت 6 مستخدمين. الاختبار في القسم 6 (T1) بيحوّل ده من استنتاج لبرهان.

**وفي حاجة واحدة لازم أكون صريح فيها:** مقدرتش أقيس من الكود لو SQL Server بيعيد ترتيب التنفيذ بشكل يقلل النافذة، لأن ده بيتوقف على الـplan والـtiming. اللي أقدر أقوله إن مفيش أي قيد في الكود أو في الـschema بيمنع النتيجة، والقرار الصح هنا مش "نستنى نشوفها بتحصل"، لأن أول مرة تحصل مش هتتفضح: الأرقام بتتظبط على صفر.

---

## 4) المقارنة المباشرة مع `SaleHandler` و`StockReceiptHandler`

### 4.1 اللي بيعملوه

<p class="cap" dir="ltr"><code>backend/src/GHOST.Application/Sales/SaleHandler.cs:336-376</code></p>

```csharp
        // One explicit transaction for the write. Lock order (docs/design/DEADLOCK-1205-DESIGN-AR.md): key, Shift, Products by Id.
        // It is rolled back on every exit that did not commit. A deadlock (1205) is retried by the caller around this WHOLE method.
        await _tx.BeginAsync(cancellationToken);
        try
        {
            return await CheckoutLockedAsync(command, customerName, cancellationToken);
        }
        finally
        {
            await _tx.RollbackAsync();
        }
    }

    private async Task<Result<SaleDto>> CheckoutLockedAsync(
        CheckoutCommand command,
        string? customerName,
        CancellationToken cancellationToken)
    {
        var key = string.IsNullOrWhiteSpace(command.IdempotencyKey) ? null : command.IdempotencyKey.Trim();
        if (key is not null)
        {
            if (await _tx.AcquireKeyLockAsync(IdempotencyLockNames.Sale(key), cancellationToken) == KeyLockResult.TimedOut)
                return Result<SaleDto>.Failure("Another request with the same idempotency key is still running. Wait a moment and send the same request again with the same idempotency key.");

            // Same key again returns the original invoice instead of charging twice (FR-54). Checked AFTER the key lock, so a request
            // that waited for the first one sees its committed invoice and writes nothing.
            var existing = await _sales.GetByIdempotencyKeyAsync(key, cancellationToken);
            if (existing is not null)
            {
                return SameCheckout(existing, command)
                    ? Result<SaleDto>.Success(ToDto(existing))
                    : Result<SaleDto>.Failure("This idempotency key was already used for a different invoice.");
            }
        }

        await _tx.LockShiftAsync(command.ShiftId, cancellationToken);
        // The shift row alone: the drawer's balance lives on the row (ExpectedCash), so loading its whole cash ledger under
        // the lock was reading more than the write needs, and the read grows with the length of the shift.
        var shift = await _shifts.GetAsync(command.ShiftId, cancellationToken);
        if (shift is null)
            return Result<SaleDto>.Failure("Shift was not found.");
```

<p class="cap" dir="ltr"><code>backend/src/GHOST.Application/Inventory/StockReceiptHandler.cs:190-232</code></p>

```csharp
        await _tx.BeginAsync(cancellationToken);
        try
        {
            return await CreateLockedAsync(command, cancellationToken);
        }
        finally
        {
            await _tx.RollbackAsync();
        }
    }

    private async Task<Result<ReceiptDto>> CreateLockedAsync(
        CreateReceiptCommand command,
        CancellationToken cancellationToken)
    {
        var key = CleanKey(command.IdempotencyKey);

        if (key is not null)
        {
            if (await _tx.AcquireKeyLockAsync(IdempotencyLockNames.StockReceipt(command.ActorUserId, key), cancellationToken) == KeyLockResult.TimedOut)
                return Result<ReceiptDto>.Failure("Another request with the same idempotency key is still running. Wait a moment and send the same request again with the same idempotency key.");

            // Same key again (retry after a timeout, double tap) returns the original receipt: no second stock increase, no second cash movement.
            // Checked AFTER the key lock, so a request that waited sees the committed receipt and writes nothing.
            var existing = await _receipts.GetByIdempotencyKeyAsync(command.ActorUserId, key, cancellationToken);
            if (existing is not null)
            {
                return SameReceipt(existing, command)
                    ? Result<ReceiptDto>.Success(ToDto(existing))
                    : Result<ReceiptDto>.Failure("This idempotency key was already used for a different receipt.");
            }
        }

        await _tx.LockShiftAsync(command.ShiftId, cancellationToken);
        var shift = await _shifts.GetWithCashAsync(command.ShiftId, cancellationToken);
        if (shift is null)
            return Result<ReceiptDto>.Failure("Shift was not found.");

        var ids = command.Lines.Select(l => l.ProductId).Distinct().ToList();
        await _tx.LockProductsAsync(ids, cancellationToken);
        var products = (await _products.GetManyAsync(ids, cancellationToken)).ToDictionary(p => p.Id);
        if (products.Count != ids.Count)
            return Result<ReceiptDto>.Failure("A product on the receipt was not found.");
```

<p class="cap" dir="ltr"><code>backend/src/GHOST.Infrastructure/Persistence/SqlWriteTransaction.cs:24-76</code></p>

```csharp
    public async Task BeginAsync(CancellationToken cancellationToken = default)
    {
        if (_transaction is not null)
            throw new InvalidOperationException("A write transaction is already open on this context.");
        _transaction = await _db.Database.BeginTransactionAsync(IsolationLevel.ReadCommitted, cancellationToken);
    }

    public async Task<KeyLockResult> AcquireKeyLockAsync(string resource, CancellationToken cancellationToken = default)
    {
        EnsureOpen();
        var command = _db.Database.GetDbConnection().CreateCommand();
        await using var _ = command as IAsyncDisposable;
        command.Transaction = _transaction!.GetDbTransaction();
        command.CommandText =
            "DECLARE @r int; EXEC @r = sp_getapplock @Resource = @resource, @LockMode = 'Exclusive', @LockOwner = 'Transaction', @LockTimeout = @timeout; SELECT @r;";
        var resourceParameter = command.CreateParameter();
        resourceParameter.ParameterName = "@resource";
        resourceParameter.Value = resource;
        command.Parameters.Add(resourceParameter);
        var timeoutParameter = command.CreateParameter();
        timeoutParameter.ParameterName = "@timeout";
        timeoutParameter.Value = KeyLockTimeoutMilliseconds;
        command.Parameters.Add(timeoutParameter);

        var scalar = await command.ExecuteScalarAsync(cancellationToken);
        return Interpret(Convert.ToInt32(scalar, CultureInfo.InvariantCulture));
    }

    /// <summary>Every sp_getapplock return code is handled explicitly. -3 is a return code, not a SqlException.</summary>
    public static KeyLockResult Interpret(int returnCode) => returnCode switch
    {
        0 or 1 => KeyLockResult.Acquired,          // granted now / granted after waiting
        -1 => KeyLockResult.TimedOut,              // timeout: nothing was written
        -3 => throw new RetryableDeadlockException("The application lock request was chosen as a deadlock victim (sp_getapplock -3)."),
        -2 => throw new OperationCanceledException("The application lock request was canceled (sp_getapplock -2)."),
        _ => throw new InvalidOperationException($"sp_getapplock failed with code {returnCode}."),
    };

    public async Task LockShiftAsync(Guid shiftId, CancellationToken cancellationToken = default)
    {
        EnsureOpen();
        await _db.Database.ExecuteSqlRawAsync(
            "SELECT [Id] FROM [dbo].[Shifts] WITH (UPDLOCK, ROWLOCK) WHERE [Id] = {0}", new object[] { shiftId }, cancellationToken);
    }

    public async Task LockProductsAsync(IReadOnlyCollection<Guid> productIds, CancellationToken cancellationToken = default)
    {
        EnsureOpen();
        // One statement per row so the order is the order of this loop, not whatever plan the optimizer picks for IN (...).
        foreach (var id in productIds.Distinct().OrderBy(i => i))
            await _db.Database.ExecuteSqlRawAsync(
                "SELECT [Id] FROM [dbo].[Products] WITH (UPDLOCK, ROWLOCK) WHERE [Id] = {0}", new object[] { id }, cancellationToken);
    }
```

<p class="cap" dir="ltr"><code>backend/src/GHOST.API/Controllers/SalesController.cs:136-146</code></p>

```csharp
        // The whole checkout runs again (new scope, new DbContext, new transaction, same key) only if SQL Server picks it as a deadlock victim.
        GHOST.Application.Common.Result.Result<SaleDto> result;
        try
        {
            result = await _retry.RunAsync<SaleHandler, GHOST.Application.Common.Result.Result<SaleDto>>(
                "Sale.Checkout", request.IdempotencyKey, (handler, ct) => handler.CheckoutCashAsync(command, ct), cancellationToken);
        }
        catch (GHOST.Application.Common.Exceptions.PersistenceConflictException exception)
        {
            return Conflict(new { error = exception.Message });
        }
```

### 4.2 الفرق في جدول

| القدرة | البيع | توريد المخزون | الخزينة |
|---|---|---|---|
| transaction صريحة حوالين الفحص والكتابة | ✅ `SaleHandler.cs:338` | ✅ `StockReceiptHandler.cs:190` | ❌ |
| applock على مفتاح الـidempotency (10 ثواني) | ✅ `SaleHandler.cs:357` | ✅ `StockReceiptHandler.cs:209` | ❌ |
| إعادة فحص المفتاح **بعد** القفل | ✅ `SaleHandler.cs:362` | ✅ `StockReceiptHandler.cs:214` | ❌ (بيفحص قبل القفل، ومفيش قفل) |
| UPDLOCK على صف الشيفت قبل قراءة الرصيد | ✅ `SaleHandler.cs:371` | ✅ `StockReceiptHandler.cs:223` | ❌ |
| قفل المنتجات بترتيب ثابت | ✅ `SaleHandler.cs:407` | ✅ `StockReceiptHandler.cs:229` | لا ينطبق |
| retry لـ1205 حوالين العملية كلها | ✅ `SalesController.cs:140` | ✅ `StockReceiptsController.cs` | ❌ |
| تعارض → 409 برسالة | ✅ `SalesController.cs:143-146` | ✅ `StockReceiptsController.cs:124` | ❌ → 500 |
| فهرس unique كخط أخير | ✅ `UX_Sales_IdempotencyKey` | ✅ `UX_StockReceipts_CreatedById_IdempotencyKey` | ✅ `UX_TreasuryDraws_IdempotencyKey` (للمفتاح بس) |
| RowVersion على الصف اللي بيتغيّر | ✅ `Sale` | ✅ `StockReceipt` | ✅ على `Shift` (الدرج المفتوح بس) |

### 4.3 اللي البيع والتوريد بياخدوه من `SqlWriteTransaction` والخزينة لأ

1. **الفحص والكتابة بيبقوا وحدة واحدة.** `BeginAsync` بتفتح transaction، والـcommit مش بيحصل غير في الآخر. في الخزينة، الفحص بيحصل في الـDbContext وفي دماغ الـhandler، والكتابة بتحصل في `SaveChanges` بعديها، ومفيش أي شيء بيربط الاتنين ببعض.
2. **المفتاح المكرر بيستنى بدل ما يفشل.** الـapplock بيخلي الطلب التاني يستنى 10 ثواني، وبعد ما يدخل بيلاقي الفاتورة/الإيصال الأصلي ويرجّعه (`SaleHandler.cs:360-368`). في الخزينة، الطلب التاني بيدخل فورًا، وبيتصادم على الـunique index، وبياخد `PersistenceConflictException`، وعلى `/api/expenses` ده **500** مش نتيجة أصلية. يعني الـidempotency في الخزينة "بتمنع التكرار" لكن مش "بترجّع نفس النتيجة".
3. **قراءة الرصيد بتحصل تحت القفل.** `LockShiftAsync` بياخد `UPDLOCK, ROWLOCK` على صف الشيفت **قبل** ما `GetAsync` يقرأ، فالقراءة مش بتتسابق مع كاتب تاني. الخزينة بتقرأ بره أي قفل، والـ`RowVersion` بيشتغل بعد ما تكون قررت ووزّعت وكتبت.
4. **الفشل بيتم إعادته بدل ما يضيع.** `DeadlockRetryRunner` بيعيد العملية كلها بنفس المفتاح لو SQL Server اختارها ضحية (1205). مسار الخزينة مش ملفوف بالـrunner، فأي deadlock فيه = 500 من غير إعادة.

### 4.4 اللي هما هيخسروه لو شالوا `SqlWriteTransaction`

- **البيع:** طلبين بنفس المفتاح في نفس اللحظة = فاتورتان. وفحص المخزون والدرج بيبقى check-then-act، يعني بيعتين على آخر وحدة مخزون الاتنين بيعدّوا. والفرق إن البيع عنده `RowVersion` على `Sale` و`Product` بيوقف جزء من ده، لكن مش بيرجّع نتيجة صحيحة.
- **التوريد:** إيصالين بنفس المفتاح = مخزون مضاعف وحركة نقدية مضاعفة. والفحص على رصيد الدرج بيبقى بلا حماية.
- **الخزينة:** هي بالظبط في الحالة دي النهاردة، والفرق الوحيد إن اللي بيتكرر مش فاتورة ولا مخزون، **فلوس نقدية بتخرج من درج واحد**.

---

## 5) هل الكلام اللي وصل قبل كده كان صح؟

**الجملة:** "قفل تسوية الخزينة مش موجود".

**الحكم: صح حرفيًا، وناقص عمليًا.**

اللي أكده الكود:

- مفيش `IWriteTransaction` في `TreasuryHandler` ولا في `ExpensesHandler` ولا في `SupplierPaymentsHandler` ولا في `AdminPayablesHandler`. الوحيد اللي عنده واحدة من أبواب الخزينة هو `StockReceiptHandler`، وقفله على مفتاح الإيصال مش على رصيد الخزينة.
- مفيش `sp_getapplock` في أي ملف تحت `Cash/`، ولا في أي commit في تاريخ الملفات: `git log -S "AcquireKeyLock" -- backend/src/GHOST.Application/Cash/` بيرجع فاضي. يعني القفل مش موجود دلوقتي **وما كانش موجود قبل كده**، فده مش انحدار من تعديل قديم.
- `Program.cs:95-96` بيسجّل `IWriteTransaction` و`IDeadlockRetryRunner`، و`Program.cs:124` بيسجّل `TreasuryHandler` من غير أي واحد منهم.
- مفيش trigger ولا constraint بيحمي مجموع الأجزاء مقابل رصيد المصدر.

اللي الجملة **فاتها**، وده اللي يستاهل تصحيح مش تبرير:

1. **إن الحماية موجودة في جزء من المسار.** `RowVersion` على `Shifts` (`ShiftConfiguration.cs:62-64`) + فحص `ExpectedCash` في `Shift.RecordCash` (`Shift.cs:129-132`) بيحموا الدرج المفتوح فعليًا. اللي بيقرا الكود بسرعة بيشوف "مفيش قفل" ويفتكر إن كل حاجة مكشوفة، وده مش دقيق.
2. **إن الفرق بين الشيفت المفتوح والمقفول هو كل الحكاية.** الحماية بالـ`RowVersion` بتبان بس لما يكون فيه صف بيتحدّث. بعد الساعات، الجزء بيبقى `INSERT` في `TreasuryDrawParts` وخلاص، فالحماية بتختفي بالكامل من غير ما يتغيّر سطر واحد في الـhandler.
3. **إن الحارس الحقيقي هو فحص الرصيد مش القفل.** الجملة ركّزت على "القفل" (وسيلة) وسابت "الفلوس ممكن تخرج أكتر من اللي موجود" (النتيجة). والنتيجة هي اللي تهمه.

**الصياغة اللي أنصح ترجعله بالحرف:** "مسار تسوية الخزينة مفيهوش قفل ولا transaction، والحماية الوحيدة فيه هي `RowVersion` على الشيفت المفتوح وفهرس الـidempotency. الحالتان اللي فيهم الخزينة بتتخصم من شيفت مقفول أو من cash-in بعد الساعات مكشوفتان: طلبان متزامنان ممكن يخرجوا من نفس الرصيد مرتين، والفرق بيختفي من الشاشة لأن الرصيد بيتقص لصفر."

كلمة أخيرة على المسؤولية: أنا اللي نقلت التحليل الأول كأنه حقيقة مؤكدة، والتحليل ده هو اللي بيحدد الشكل الصح للتصحيح. اللي كان ناقص مش معلومة غلط، كان **نطاق** ناقص: الجملة وصفت الغياب، وما وصفتش الجزء اللي محمي ولا الجزء اللي مكشوف.

---

## 6) الإصلاح المقترح، والاختبارات اللي محتاجها

### 6.1 شكل الإصلاح

الفكرة: الحارس والكتابة يتنفذوا جوّه قفل واحد ومعاملة واحدة، والقفل يتاخد **قبل** قراءة الرصيد، ويتمسك لحد الـcommit بتاع سطر العمل نفسه.

1. **مورد قفل واحد للخزينة.** إضافة `IdempotencyLockNames.Treasury` → `"ghost:treasury:pool"` جوّه `IWriteTransaction.cs:49-59`، بنفس `Digest` الموجود. مورد واحد مش مورد لكل شيفت، لأن العمليات دي أدمن، مراتها قليلة في اليوم، والتسلسل بينها مش مشكلة. (البديل: مورد لكل مصدر، أوسع وأدق، ومش مستحق دلوقتي.)
2. **المعاملة تبدأ من اللي بيملك الحفظ.** في مسار التسوية المستدعي هو اللي بيحفظ (`ExpensesHandler.cs:193-194`)، فالمعاملة تبدأ في `RecordAsync` قبل النداء على `SettleAsync` وتُعمَّل commit بعد `SaveChanges`، عشان المصروف والـdraw يفضلوا في نفس الـtransaction زي ما هما دلوقتي. نفس الشيء في `SupplierPaymentsHandler.cs:101-139` و`AdminPayablesHandler.cs:104-140`. وفي `StockReceiptHandler.cs:268` المعاملة موجودة بالفعل، فاللي بيتضاف هو قفل الخزينة جوّاها قبل النداء على `SettleAsync`، وفي `RejectAsync` (`StockReceiptHandler.cs:344`) لازم تبدأ معاملة الأول لأنها مالهاش واحدة.
3. **الخزينة تحفظ بنفسها في مسار التحصيل والـcash-in.** `CollectAsync` و`RecordCashInAsync` بيعملوا `SaveChanges` بنفسهم (`TreasuryHandler.cs:373` و`195`)، فالمعاملة والقفل جوّاهم.
4. **ترتيب الأقفال:** treasury applock → `LockShiftAsync` للشيفت اللي بيتخصم منه (مفتوح أو مقفول، الصف موجود في الحالتين) → الكتابة. مفيش دورة مع مسار البيع، لأن البيع بياخد الشيفت بس ومش بياخد قفل الخزينة، فالترتيب الكلي يفضل خطي. ده لازم يتقاس على SQL Server مش يتفترض.
5. **خط تاني دفاعي:** `LockShiftAsync` على الشيفت المقفول كمان (UPDLOCK على الصف)، عشان لو القفل التطبيقي فشل لأي سبب، الصف نفسه يبقى نقطة تسلسل. ده مش بديل عن الـapplock، ده شبكة تحته.
6. **الاستثناءات تتحول لرد واحد مفهوم.** `catch (PersistenceConflictException)` → `409` + رسالة على `/api/expenses` و`/api/supplier-payments` و`/api/treasury/cash-in` (اللي بياخدوا 500 دلوقتي)، وتوحيد الـ400 اللي بيرجع من `/api/treasury/collect` و`/api/admin-payables/{id}/settle` على نفس الـ409، وسطر عربي مقابل في `frontend/lib/server-messages.ts` زي ما اتعمل لرسايل البيع.
7. **الـdeadlock:** إما لفت مسار الخزينة بالـ`DeadlockRetryRunner` (نفس المفتاح، نفس الشكل)، أو على الأقل تسجيل واضح. الأفضل الأول، لأن الإصلاح بيضيف قفل، والقفل بيضيف احتمال deadlock.

**الأثر على السلوك العادي:** صفر أرقام. نفس الرسائل، نفس المبالغ، نفس التوزيع. اللي بيتغيّر حاجة واحدة: الطلب اللي بيوصل في نفس اللحظة بيتأخر جزء من الثانية أو بياخد 409 بدل ما ينجح غلط.

**الأثر على الأداء:** مهمل. العمليات دي أدمن فقط، والسباق نفسه نادر، والـapplock بيرجع فورًا لما مفيش منافس.

**تكلفة الإصلاح:** من غير migration، من غير تغيير schema، من غير تغيير أي قاعدة أعمال. تقديري: يوم ونص لتلات أيام عمل للكود، ونص يوم للاختبارات على SQL Server.

### 6.2 الاختبارات المطلوبة (SQL Server حقيقي، بنمط `ScratchDb`)

كلها لازم تتعمل على قاعدة scratch حقيقية، لأن الـin-memory provider مفيهوش transactions أصلًا (ده مكتوب في تعليق `AtomicPaymentSqlServerTests.cs:14-15`)، والاختبارات الموجودة للخزينة كلها متسلسلة.

| # | الاختبار | قبل الإصلاح | بعده |
|---|---|---|---|
| T1 | تحصيلان متزامنان 700 على شيفت مقفول بـ1000 (`Task.WhenAll` على contextين) | **لازم يفشل**: مجموع الأجزاء 1400 | واحد ينجح، `SUM(parts) ≤ 1000`، والـpool ≥ 0 |
| T2 | تسويتان متزامنتان (مرتبات) بعد الساعات | لازم يفشل بنفس الشكل | نفس التأكيد |
| T3 | تحصيلان متزامنان على cash-in واحد بـ800 | لازم يفشل: `Remaining` سالب | `SUM(parts) ≤ 800` |
| T4 | نفس المفتاح، طلبان متزامنان | واحد بينجح والتاني 500 (أو استثناء) | draw واحد، والاتنين بيرجعوا نفس الـ`DrawId` |
| T5 | نفس المفتاح بالتسلسل | بينجح (موجود في الذاكرة، محتاج إثبات على SQL Server) | نفس النتيجة الأصلية |
| T6 | rollback: تسوية بتفشل بعد القفل (مبلغ أكبر من المتاح) | مفيش كتابة، بس مفيش إثبات | مفيش draw، مفيش CashTransaction، مفيش audit، والقفل اتحرر (تتحقق منه بجلسة تانية) |
| T7 | lock timeout: جلسة ماسكة `ghost:treasury:pool` | لا ينطبق | رد "جرّب تاني بنفس المفتاح"، مفيش كتابة، والصفوف زي ما هي |
| T8 | تسويتان متزامنتان على درج مفتوح | التاني بيفشل (RowVersion) بس بـ500 | التاني 409 برسالة، و`ExpectedCash` مش سالب |
| T9 | عكس مصروف خزينة مرتين مع بعض | استرداد واحد (بفضل الـindex) | يفضل استرداد واحد |
| T11 | إيصالان مختلفان بيدفعوا من الخزينة في نفس اللحظة (بعد الساعات) | لازم يفشل: مجموع التسويتين > رصيد الشيفت المقفول | واحد ينجح، والتاني 409، والرصيد مش سالب |
| T10 | انحدار | — | الـ34 اختبار خزينة الموجودين + `SC04`/`SC05`/`SC10` + قياس عدد الـdeadlocks قبل وبعد |

شرط قبول أساسي: **T1 و T2 و T3 لازم تفشل على الكود الحالي قبل الإصلاح**. لو عدّت على `a87adce` يبقى الاختبار بيقيس حاجة تانية، وده اللي بيمنع "اختبار أخضر بيثبت لا شيء".

---

## 7) النطاق اللي محتاج موافقتك

مفيش حاجة اتنفذت. اللي مطلوب موافقتك عليه بالظبط:

**ملفات تتعدّل (٧):**

1. `backend/src/GHOST.Application/Abstractions/Persistence/IWriteTransaction.cs`، سطر واحد في `IdempotencyLockNames` (مورد `Treasury`).
2. `backend/src/GHOST.Application/Expenses/ExpensesHandler.cs`، لفّ `RecordAsync` في معاملة + قفل الخزينة لما `Source == Treasury`.
3. `backend/src/GHOST.Application/Suppliers/SupplierPaymentsHandler.cs`، نفس اللف لما `Source == Treasury`.
4. `backend/src/GHOST.Application/Payables/AdminPayablesHandler.cs`، نفس اللف.
5. `backend/src/GHOST.Application/Cash/TreasuryHandler.cs`، المعاملة والقفل جوّه `CollectAsync` و`RecordCashInAsync`، و`LockShiftAsync` للشيفت المقفول.
6. `backend/src/GHOST.Application/Inventory/StockReceiptHandler.cs`: قفل الخزينة في `CreateAsync`، ومعاملة في `RejectAsync`.
7. `ExpensesController` و`SupplierPaymentsController` (إضافة `catch`)، و`TreasuryController` و`AdminPayablesController` (توحيد الرد)، + سطر في `frontend/lib/server-messages.ts`: تحويل `PersistenceConflictException` لـ409 برسالة عربية.

**ملفات جديدة (٢):** `backend/tests/GHOST.SqlServer.Tests/TreasuryRaceSqlServerTests.cs` (T1-T9)، وملف اختبارات وحدة للقفل الجديد (إن الـhandler بياخده في الحالتين الصح والغلط).

**مش داخل النطاق، ومش هيتعمل من غير طلب منفصل:**

- أي migration أو تغيير schema أو فهرس جديد.
- أي تغيير في أرقام أو قواعد أو رسائل موجودة.
- لفت مسار الخزينة بالـ`DeadlockRetryRunner` (مستحق، بس منفصل لأنه بيغيّر شكل الأعطال).
- أي لمس للـ13 قرار المفتوح أو لمسألة `MoneySource.Treasury` نفسها (`docs/qa/KNOWN-GAP-EXPENSE-SOURCES-AR.md`)، ودي مسألة تانية خالص: هل المصروف أصلًا مسموح يدفع من الخزينة.

**اللي محتاج منك قرار واحد:** هل توافق على النطاق ده كما هو، ولا تحب أفصل الجزء اللي بيمنع الخسارة (applock + معاملة + T1-T3) عن الجزء التجميلي (409 + الرسائل + T6-T9) وتشوف الأول لوحده؟

---

## ملحق أ: الملفات اللي اتقرأت

| الملف | الأسطر |
|---|---|
| `backend/src/GHOST.API/Controllers/TreasuryController.cs` | كل الملف (79) |
| `backend/src/GHOST.API/Controllers/ExpensesController.cs` | 1-106 |
| `backend/src/GHOST.API/Controllers/SalesController.cs` | 95-155 |
| `backend/src/GHOST.Application/Cash/TreasuryHandler.cs` | كل الملف (387) |
| `backend/src/GHOST.Application/Cash/TreasuryPool.cs` | كل الملف (94) |
| `backend/src/GHOST.Application/Expenses/ExpensesHandler.cs` | 20-300 |
| `backend/src/GHOST.Application/Suppliers/SupplierPaymentsHandler.cs` | 95-140 |
| `backend/src/GHOST.Application/Payables/AdminPayablesHandler.cs` | 55-130 |
| `backend/src/GHOST.Application/Sales/SaleHandler.cs` | 330-440 |
| `backend/src/GHOST.Application/Inventory/StockReceiptHandler.cs` | 190-250 |
| `backend/src/GHOST.Application/Abstractions/Persistence/IWriteTransaction.cs` | كل الملف (59) |
| `backend/src/GHOST.Infrastructure/Persistence/SqlWriteTransaction.cs` | كل الملف (108) |
| `backend/src/GHOST.Infrastructure/Persistence/UnitOfWork.cs` | كل الملف (82) |
| `backend/src/GHOST.Infrastructure/Persistence/Repositories/TreasuryRepository.cs` | كل الملف (80) |
| `backend/src/GHOST.Infrastructure/Persistence/Repositories/ShiftRepository.cs` | كل الملف (86) |
| `backend/src/GHOST.Infrastructure/Persistence/Configurations/TreasuryDrawConfiguration.cs` | كل الملف (54) |
| `backend/src/GHOST.Infrastructure/Persistence/Configurations/ShiftConfiguration.cs` | 55-70 |
| `backend/src/GHOST.Domain/Entities/Shift.cs` | 76-138 |
| `backend/src/GHOST.Domain/Entities/TreasuryDraw.cs` | 1-90 |
| `backend/src/GHOST.API/Program.cs` | 80-130 |
| `backend/tests/GHOST.Tests/Cash/TreasuryTests.cs` | أسماء الاختبارات (15 اختبار) |
| `backend/tests/GHOST.Tests/Cash/TreasuryCashInTests.cs` | أسماء الاختبارات (10 اختبار) |
| `backend/tests/GHOST.SqlServer.Tests/AtomicPaymentSqlServerTests.cs` | كل الملف (123) |
| `backend/tests/GHOST.SqlServer.Tests/TreasuryExpenseReversalSqlServerTests.cs` | أسماء الاختبارات (3) |
| `docs/qa/KNOWN-GAP-EXPENSE-SOURCES-AR.md` | 1-40 |
| `docs/design/DEADLOCK-1205-DESIGN-AR.md` | القسم 3 والقرارات |

## ملحق ب: حدود التحليل

1. **مفيش تشغيل.** كل اللي فوق من قراءة الكود، ومن شكل الـSQL المستخرج من الـLINQ. مفيش استعلام اتسجل من سيرفر، ومفيش اختبار سباق اتشغّل.
2. **مفيش قياس تكرار.** مش عارف النافذة بتقع كام مرة على الجهاز. اللي أعرفه إن مفيش حاجة بتمنعها، وإن أول مرة تقع مش هتبان في الأرقام.
3. **الـin-memory tests.** 34 اختبار خزينة في `GHOST.Tests` (15 في `TreasuryTests` + 10 في `TreasuryCashInTests` + 9 في `StockReceiptTreasuryTests`) بيشتغلوا على provider مفيهوش transactions، فمش بيقدروا يثبتوا أي حاجة عن التزامن أو الـrollback. الاختبارات اللي على SQL Server للخزينة (3 في `TreasuryExpenseReversalSqlServerTests`) كلها متسلسلة، ومفيش فيهم ولا واحد `Task.WhenAll`.
4. **`Math.Max` في `TreasuryPool.cs:38`.** تعاملت معاها كسلوك مقصود (الرصيد ما يبقاش سالب على الشاشة) مش كخطأ. لكنها هي السبب إن السحب الزيادة بيختفي بدل ما يبان، وده جزء من الخطر مش تفصيلة.
