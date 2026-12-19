# اختبارات الخزينة: الـworkflow كامل، وليه الزر مش ظاهر، وإزاي تتشغّل على `bca136e`

<div class="meta">

**الريبو:** `youssef-elqady/GHOST-2.0` (public) · **التاريخ:** 19 ديسمبر 2026
**الفرع اللي اتقرأ منه الملف:** `land/dec15` @ `a87adce7344f3644a3b0dc23f86697c95f11df53`
**فرع الاختبارات:** `tests/treasury-race-a87adce` @ `bca136e24720340fa2bdef5bf1be29ffe954c4ad`

**نوع المستند:** قراءة فقط. مفيش commit، مفيش branch، مفيش PR، مفيش push، مفيش merge، مفيش تعديل على أي workflow، ومفيش لمسة على `main`. ومفيش تشغيل ولا محاولة تشغيل.

**إزاي اتأكدت:** clone للقراءة فقط في مجلد مؤقت، ومقارنة الـblob hash للملف على الفروع التلاتة، و`git diff` بين الفرعين، وGitHub API للفرع الافتراضي وللـruns السابقة. مفيش أي حاجة في الريبو اتغيّرت.

</div>

## 0) الحكم في سطر

**أيوه، الاختبارات الأربعتاشر تقدر تتشغّل النهاردة من غير ما `main` يتلمس — بشرط واحد: PR من `tests/treasury-race-a87adce` إلى `land/dec15`، وده مش merge.**

وتلات حاجات لازم تبقى واضحة مع الجملة دي:

1. **زر Run workflow مش هيظهر**، ومش عشان حاجة في الملف: قاعدة جيتهاب نفسها. الـ`workflow_dispatch` ما بيشتغلش إلا لو الملف موجود على الفرع الافتراضي، والفرع الافتراضي هنا `main`، و`main` فيه workflow واحد بس (`release-package.yml`). الملف مش على `main` خالص.
2. **النتيجة بتتعلّق على commit الدمج** اللي جيتهاب بيبنيه (`refs/pull/N/merge`)، مش على `bca136e` كـlabel. لكن الكود اللي بيتنفّذ فعلاً هو شجرة `bca136e` بالحرف، طول ما `land/dec15` واقف على `a87adce` — والسبب في القسم ٤.
3. **النتيجة المتوقّعة النهاردة حمرا، وده هو المطلوب.** الاختبارات بتقيس القفل اللي لسه مش موجود، فالفشل هو الإثبات. تشغيل أخضر للـ14 على `a87adce` يبقى علامة خطر، مش نجاح.

---

## 1) ملف الـworkflow كامل، زي ما هو

الملف اللي تحت منقول بالحرف من `land/dec15` @ `a87adce`، **288 سطر**، من غير أي تعديل ولا حذف. نفس الملف بالحرف موجود على `tests/treasury-race-a87adce` @ `bca136e` وعلى `wip/v2-features` @ `e69383c` (الـblob hash واحد للثلاثة: `0b1b2e7199c44bbb1a227117f885fbcae173ab74`)، ومش موجود على `main` أصلًا.

```yaml
name: SQL Server integration tests
# (rerun marker 3)
# (rev 4: also runs on pushes to wip/v2-features)

# Runs the SQL Server integration tests against a throwaway SQL Server container on a GitHub-hosted runner.
# The container, its random password and its databases exist only for this run. No repository secret is used and
# no local or production database is reachable from here.
on:
  pull_request:
    paths:
      - "backend/**"
      - "scripts/ci/**"
      - ".github/workflows/sqlserver-integration-tests.yml"
  push:
    branches:
      - feature/auth03-refresh-tokens
      - wip/v2-features
    paths:
      - "backend/**"
      - "scripts/ci/**"
      - ".github/workflows/sqlserver-integration-tests.yml"
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: sqlserver-it-${{ github.ref }}
  cancel-in-progress: true

env:
  # SQL Server 2025 matches the version installed for GHOST (MSSQL17 in docs/STATE.md). Pinned by tag, not "latest".
  SQL_IMAGE: mcr.microsoft.com/mssql/server:2025-CU11-ubuntu-24.04
  DOTNET_NOLOGO: "1"
  DOTNET_CLI_TELEMETRY_OPTOUT: "1"
  # One coverage configuration for every suite: see docs/qa/COVERAGE-POLICY.md.
  RUNSETTINGS: backend/tests/coverlet.runsettings

jobs:
  sqlserver:
    runs-on: ubuntu-24.04
    timeout-minutes: 40
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: 10.0.x

      - name: Pin the .NET SDK to 10.0 (the runner image also has a newer preview SDK)
        run: |
          set -euo pipefail
          V=$(dotnet --list-sdks | awk '{print $1}' | grep -E '^10\.0\.' | sort -V | tail -1)
          test -n "$V" || { echo ".NET 10 SDK not installed"; exit 1; }
          printf '{"sdk":{"version":"%s","rollForward":"disable"}}\n' "$V" > global.json
          mkdir -p ci-out
          dotnet --version | tee ci-out/dotnet-version.txt
          case "$(dotnet --version)" in 10.0.*) ;; *) echo "Wrong SDK in use"; exit 1;; esac

      - name: Self-test the result checker
        run: python3 scripts/ci/check_sql_results.py --self-test

      - name: Start a temporary SQL Server container
        run: |
          set -euo pipefail
          mkdir -p ci-out
          PW="Aa1!$(openssl rand -hex 16)"
          echo "::add-mask::$PW"
          echo "SQL_PW=$PW" >> "$GITHUB_ENV"
          # One folder shared with the container at the SAME absolute path on both sides, so a test can hand the server
          # a real file (a junk .bak) without writing into the server's own data directory, which does not exist on the
          # runner. World-readable and world-traversable because the server runs as uid 10001 inside the container.
          SHARE_DIR="$RUNNER_TEMP/ghost-sql-share"
          rm -rf "$SHARE_DIR"; mkdir -p "$SHARE_DIR"; chmod 755 "$SHARE_DIR"
          echo "GHOST_SQL_SHARE_DIR=$SHARE_DIR" >> "$GITHUB_ENV"
          # Bound to the runner loopback only: never exposed publicly.
          docker run -d --name ghost-sql -e ACCEPT_EULA=Y -e MSSQL_SA_PASSWORD="$PW" \
            -v "$SHARE_DIR:$SHARE_DIR" \
            -p 127.0.0.1:1433:1433 "$SQL_IMAGE" > /dev/null
          echo "Started container from $SQL_IMAGE with $SHARE_DIR mounted at the same path"

      - name: Wait until SQL Server accepts real connections
        run: |
          set -euo pipefail
          for i in $(seq 1 60); do
            if docker exec -e SQLCMDPASSWORD="$SQL_PW" ghost-sql /opt/mssql-tools18/bin/sqlcmd -C -S localhost -U sa -h -1 -b -Q "SELECT 1" > /dev/null 2>&1; then
              echo "SQL Server ready after about $((i*2)) seconds"; exit 0
            fi
            sleep 2
          done
          echo "SQL Server did not become ready"; docker logs ghost-sql 2>&1 | tail -40; exit 1

      - name: Create the isolated databases
        run: |
          set -euo pipefail
          IT_DB="GHOST_IT_${GITHUB_RUN_ID}_${GITHUB_RUN_ATTEMPT}"
          case "$IT_DB" in GHOST_IT_[0-9]*_[0-9]*) ;; *) echo "Unexpected database name"; exit 1;; esac
          echo "IT_DB=$IT_DB" >> "$GITHUB_ENV"
          q() { docker exec -e SQLCMDPASSWORD="$SQL_PW" ghost-sql /opt/mssql-tools18/bin/sqlcmd -C -S localhost -U sa -b "$@"; }
          # The two test families use different guarded names. Both exist only inside this container.
          echo "AUTH_SRC_DB=${IT_DB}_auth" >> "$GITHUB_ENV"
          # The treasury pool is computed across the whole database, so a test that asserts an absolute pool total needs a
          # database where it is the only writer. Those classes run against this third database, alone.
          echo "POOL_DB=${IT_DB}_pool" >> "$GITHUB_ENV"
          q -Q "CREATE DATABASE [$IT_DB]; CREATE DATABASE [${IT_DB}_auth]; CREATE DATABASE [${IT_DB}_pool];"
          q -h -1 -Q "SET NOCOUNT ON; SELECT name + ' compat=' + CAST(compatibility_level AS varchar(5)) FROM sys.databases WHERE name IN (N'$IT_DB', N'${IT_DB}_auth'); SELECT 'version=' + CAST(SERVERPROPERTY('ProductVersion') AS varchar(40)) + ' edition=' + CAST(SERVERPROPERTY('Edition') AS varchar(60));" | tee ci-out/sqlserver-info.txt

      - name: Install dotnet-ef and build
        run: |
          set -euo pipefail
          dotnet tool install --global dotnet-ef --version "10.0.*"
          echo "$HOME/.dotnet/tools" >> "$GITHUB_PATH"
          dotnet restore backend/GHOST.slnx
          dotnet build backend/GHOST.slnx --configuration Release --no-restore
          grep -hE 'Microsoft.EntityFrameworkCore(.SqlServer)?" Version' backend/src/GHOST.Infrastructure/GHOST.Infrastructure.csproj | tee ci-out/ef-versions.txt

      - name: Apply the real EF Core migrations to every database
        run: |
          set -euo pipefail
          export Authentication__Jwt__Issuer=ci Authentication__Jwt__Audience=ci
          export Authentication__Jwt__SigningKey=0123456789012345678901234567890123456789
          export Authentication__Jwt__AccessTokenLifetimeMinutes=10
          for DB in "$IT_DB" "$AUTH_SRC_DB" "$POOL_DB"; do
            CS="Server=127.0.0.1,1433;Database=$DB;User ID=sa;Password=$SQL_PW;Encrypt=True;TrustServerCertificate=True"
            export ConnectionStrings__DefaultConnection="$CS"
            echo "== migrating $DB with dotnet ef database update"
            dotnet ef database update -p backend/src/GHOST.Infrastructure -s backend/src/GHOST.API --configuration Release --no-build --connection "$CS" 2>&1 \
              | sed "s/$SQL_PW/***/g" | tee -a ci-out/migrations.log
          done
          # The API host refuses the protected catalog name GHOST_AUTH02_IT, so dotnet ef cannot target that name directly.
          # The second database is migrated under an allowed name and then renamed inside the throwaway container.
          docker exec -e SQLCMDPASSWORD="$SQL_PW" ghost-sql /opt/mssql-tools18/bin/sqlcmd -C -S localhost -U sa -b \
            -Q "ALTER DATABASE [$AUTH_SRC_DB] MODIFY NAME = [GHOST_AUTH02_IT]"
          docker exec -e SQLCMDPASSWORD="$SQL_PW" ghost-sql /opt/mssql-tools18/bin/sqlcmd -C -S localhost -U sa -b -h -1 -W \
            -Q "SET NOCOUNT ON; SELECT 'GHOST_AUTH02_IT migrations: ' + CAST(COUNT(1) AS varchar(10)) FROM GHOST_AUTH02_IT.dbo.__EFMigrationsHistory" | tee -a ci-out/migrations.log

      - name: Verify the schema the tests rely on
        run: |
          set -euo pipefail
          q() { docker exec -e SQLCMDPASSWORD="$SQL_PW" ghost-sql /opt/mssql-tools18/bin/sqlcmd -C -S localhost -U sa -b -d "$1" -h -1 -W -Q "SET NOCOUNT ON; $2"; }
          {
            echo "database: $IT_DB"
            echo -n "applied migrations: "; q "$IT_DB" "SELECT COUNT(1) FROM dbo.__EFMigrationsHistory"
            echo -n "sequences: "; q "$IT_DB" "SELECT STRING_AGG(name, ',') FROM sys.sequences"
            echo -n "unique indexes: "; q "$IT_DB" "SELECT COUNT(1) FROM sys.indexes WHERE is_unique = 1 AND is_primary_key = 0"
            echo -n "foreign keys: "; q "$IT_DB" "SELECT COUNT(1) FROM sys.foreign_keys"
            echo -n "triggers: "; q "$IT_DB" "SELECT COUNT(1) FROM sys.triggers"
            echo -n "tables: "; q "$IT_DB" "SELECT COUNT(1) FROM sys.tables"
          } | tee ci-out/schema-check.txt
          grep -q 'InvoiceNumbers' ci-out/schema-check.txt
          grep -q 'InternalBarcodes' ci-out/schema-check.txt

      - name: Run the SQL Server integration tests
        run: |
          set -uo pipefail
          export GHOST_SCRATCH_TEST_CONNECTION_STRING="Server=127.0.0.1,1433;Database=$IT_DB;User ID=sa;Password=$SQL_PW;Encrypt=True;TrustServerCertificate=True"
          export GHOST_AUTH02_TEST_CONNECTION_STRING="Server=127.0.0.1,1433;Database=GHOST_AUTH02_IT;User ID=sa;Password=$SQL_PW;Encrypt=True;TrustServerCertificate=True"
          dotnet test backend/tests/GHOST.SqlServer.Tests/GHOST.SqlServer.Tests.csproj --configuration Release --no-build \
            --filter "FullyQualifiedName!~KnownDefect&FullyQualifiedName!~TreasuryExpenseReversalSqlServerTests&FullyQualifiedName!~ExpenseReversalPolicySqlServerTests" \
            --settings "$RUNSETTINGS" --collect:"XPlat Code Coverage" \
            --logger "trx;LogFileName=sqlserver.trx" --logger "console;verbosity=detailed" --results-directory ci-out/trx 2>&1 | sed "s/$SQL_PW/***/g" | tee ci-out/sql-test-console.log
          exit "${PIPESTATUS[0]}"

      - name: Run the pool-sensitive tests on their own database
        run: |
          set -uo pipefail
          # The treasury pool is one figure for the whole database. These two classes assert it in absolute terms, so
          # they run where nothing else writes a treasury cash-in: their own database, seeded with the same migrations
          # and nothing else. No assertion was changed to make this pass.
          export GHOST_SCRATCH_TEST_CONNECTION_STRING="Server=127.0.0.1,1433;Database=$POOL_DB;User ID=sa;Password=$SQL_PW;Encrypt=True;TrustServerCertificate=True"
          dotnet test backend/tests/GHOST.SqlServer.Tests/GHOST.SqlServer.Tests.csproj --configuration Release --no-build \
            --filter "FullyQualifiedName~TreasuryExpenseReversalSqlServerTests|FullyQualifiedName~ExpenseReversalPolicySqlServerTests" \
            --settings "$RUNSETTINGS" --collect:"XPlat Code Coverage" \
            --logger "trx;LogFileName=sqlserver-pool.trx" --logger "console;verbosity=detailed" \
            --results-directory ci-out/trx 2>&1 | sed "s/$SQL_PW/***/g" | tee ci-out/sql-test-pool-console.log
          exit "${PIPESTATUS[0]}"

      - name: Check that no SQL Server test was skipped
        if: always()
        run: |
          set -o pipefail
          python3 scripts/ci/check_sql_results.py --trx-glob 'ci-out/trx/*.trx' --min-sql 46 --summary ci-out/summary.md | tee -a "$GITHUB_STEP_SUMMARY"

      - name: Coverage of the SQL Server suite
        if: always()
        run: |
          set -euo pipefail
          # Reporting only: no threshold, no exit code that fails this job. The owner's decision on 7 Dec 2026 was a
          # baseline with no minimum that fails a build; docs/qa/COVERAGE-POLICY.md holds the numbers and the proposal.
          python3 scripts/ci/coverage_summary.py \
            --reports 'ci-out/trx/**/coverage.cobertura.xml' \
            --label 'SQL Server integration suite' \
            --json-out ci-out/coverage-summary.json \
            --md-out ci-out/coverage-summary.md \
            --baseline docs/qa/coverage-baseline.json \
            >> "$GITHUB_STEP_SUMMARY" || echo "coverage summary skipped: no coverage file was produced"

      - name: Run KNOWN DEFECT tests (none left after C1 and C2; kept for future findings; does not gate)
        if: always()
        continue-on-error: true
        run: |
          set -uo pipefail
          export GHOST_SCRATCH_TEST_CONNECTION_STRING="Server=127.0.0.1,1433;Database=$IT_DB;User ID=sa;Password=$SQL_PW;Encrypt=True;TrustServerCertificate=True"
          export GHOST_AUTH02_TEST_CONNECTION_STRING="Server=127.0.0.1,1433;Database=GHOST_AUTH02_IT;User ID=sa;Password=$SQL_PW;Encrypt=True;TrustServerCertificate=True"
          dotnet test backend/tests/GHOST.SqlServer.Tests/GHOST.SqlServer.Tests.csproj --configuration Release --no-build \
            --filter "FullyQualifiedName~KnownDefect" --logger "trx;LogFileName=known-defect.trx" --logger "console;verbosity=detailed" \
            --results-directory ci-out/trx-known-defect 2>&1 | sed "s/$SQL_PW/***/g" | tee ci-out/known-defect-console.log
          python3 scripts/ci/check_sql_results.py --trx-glob 'ci-out/trx-known-defect/*.trx' --min-sql 1 --summary ci-out/known-defect-summary.md | tee -a "$GITHUB_STEP_SUMMARY" || true

      - name: Collect SQL Server deadlock reports (diagnostics only)
        if: always()
        run: |
          docker exec -e SQLCMDPASSWORD="$SQL_PW" ghost-sql /opt/mssql-tools18/bin/sqlcmd -C -S localhost -U sa -y 0 -Q "SET NOCOUNT ON; SELECT CAST(event_data AS nvarchar(max)) FROM sys.fn_xe_file_target_read_file(N'/var/opt/mssql/log/system_health*.xel', NULL, NULL, NULL) WHERE object_name = N'xml_deadlock_report'" 2>&1 | sed "s/$SQL_PW/***/g" > ci-out/deadlock-reports.xml || true
          echo "deadlock reports captured: $(grep -c '<deadlock>' ci-out/deadlock-reports.xml || true)"

      - name: Note about the SQL Server edition
        if: always()
        run: |
          cat > ci-out/EDITION-NOTE.md <<'EOF'
          The CI SQL Server is the Developer edition (Enterprise feature set) in a Linux container.
          Passing here proves the code works on SQL Server 2025 Developer. It does NOT prove anything about
          SQL Server Express (size and memory limits, feature limits, service configuration, Windows authentication).
          EOF
          cat ci-out/EDITION-NOTE.md >> "$GITHUB_STEP_SUMMARY"

      - name: Sanitized SQL Server startup log
        if: always()
        run: |
          docker logs ghost-sql 2>&1 | sed "s/$SQL_PW/***/g" > ci-out/sqlserver-startup.log || true
          docker rm -f ghost-sql > /dev/null 2>&1 || true

      - name: Upload results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: sqlserver-integration-results
          path: ci-out/
          if-no-files-found: warn

  unit-tests:
    # Separate job: a SQL Server failure can never skip the unit tests, and the other way around.
    runs-on: ubuntu-24.04
    timeout-minutes: 20
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: 10.0.x
      - name: Pin the .NET SDK to 10.0 (the runner image also has a newer preview SDK)
        run: |
          set -euo pipefail
          V=$(dotnet --list-sdks | awk '{print $1}' | grep -E '^10\.0\.' | sort -V | tail -1)
          test -n "$V" || { echo ".NET 10 SDK not installed"; exit 1; }
          printf '{"sdk":{"version":"%s","rollForward":"disable"}}\n' "$V" > global.json
          mkdir -p ci-out-unit
          dotnet --version | tee ci-out-unit/dotnet-version.txt
          case "$(dotnet --version)" in 10.0.*) ;; *) echo "Wrong SDK in use"; exit 1;; esac

      - name: Unit tests (no database)
        run: |
          dotnet restore backend/GHOST.slnx
          dotnet build backend/GHOST.slnx --configuration Release --no-restore
          dotnet test backend/tests/GHOST.Tests/GHOST.Tests.csproj --configuration Release --no-build \
            --settings "$RUNSETTINGS" --collect:"XPlat Code Coverage" \
            --logger "trx;LogFileName=unit.trx" --results-directory ci-out-unit/trx

      - name: Coverage of the unit suite
        if: always()
        run: |
          set -euo pipefail
          python3 scripts/ci/coverage_summary.py \
            --reports 'ci-out-unit/trx/**/coverage.cobertura.xml' \
            --label 'unit suite' \
            --json-out ci-out-unit/coverage-summary.json \
            --md-out ci-out-unit/coverage-summary.md \
            --baseline docs/qa/coverage-baseline.json \
            >> "$GITHUB_STEP_SUMMARY" || echo "coverage summary skipped: no coverage file was produced"
      - name: Upload unit test results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: unit-test-results
          path: ci-out-unit/
          if-no-files-found: warn
```

---

## 2) الـtriggers زي ما الملف بيقولها بالحرف

| الحدث | الفلترة زي ما هي في الملف | يعني إيه عمليًا |
|---|---|---|
| `pull_request` | `paths`: `backend/**` · `scripts/ci/**` · `.github/workflows/sqlserver-integration-tests.yml` — **ومفيش `branches` خالص** | أي PR من أي فرع لأي فرع أساس بيتشغّل، بشرط إن الـPR يغيّر ملف جوّه المسارات دي. PR الاختبارات بيغيّر ملفين تحت `backend/tests/GHOST.SqlServer.Tests/` → بيطابق. |
| `push` | `branches`: `feature/auth03-refresh-tokens` · `wip/v2-features` + نفس الـ`paths` | push على الفرعين دول بس. `tests/treasury-race-a87adce` و`land/dec15` **مش في القائمة**، فمفيش تشغيل عند الـpush عليهم. |
| `workflow_dispatch` | بدون أي `inputs` | الزر اليدوي. بيظهر بس لو الملف موجود على الفرع الافتراضي — تفاصيله في القسم ٣. |

**حاجات تانية في الملف بتغيّر سلوك التشغيل:**

- `permissions: contents: read` — التشغيل ما بيقدرش يكتب على الريبو.
- `concurrency: group: sqlserver-it-${{ github.ref }}` مع `cancel-in-progress: true` — أي push جديد على نفس الـref بيلغي التشغيل اللي شغّال.
- `SQL_IMAGE` مثبّت بالـtag: `mcr.microsoft.com/mssql/server:2025-CU11-ubuntu-24.04` — يعني **SQL Server 2025 Developer في كونتينر لينكس**، مش Express ومش ويندوز.
- الـjob التاني `unit-tests` منفصل عن الـSQL، عشان فشل واحد ما يخفيش التاني.

**الخلاصة العملية:** من غير تعديل الملف، الطريق الوحيد اللي بيشغّله هو `pull_request`. الـpush مش متاح على الفرعين اللي يهمّوه، والـmanual مش متاح من غير `main`.

---

## 3) ليه زر Run workflow مش ظاهر — بالحرف

مش مشكلة في الملف ولا في الصلاحيات ولا في تفعيل Actions. دي قاعدة جيتهاب مكتوبة عندهم:

> "To trigger the `workflow_dispatch` event, your workflow must be in the default branch."
> — [docs.github.com — Manually running a workflow](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-workflow-runs/manually-running-a-workflow)

والوضع عندنا:

| السؤال | الإجابة من الريبو |
|---|---|
| الفرع الافتراضي | `main` (من GitHub API: `default_branch: main`) |
| ملفات الـworkflows على `main` | `release-package.yml` — **وبس** |
| الملف على `main` | مش موجود (raw بيرجع 404) |

فالنتيجة: تبويب Actions ما بيعرضش "SQL Server integration tests" كـworkflow قابل للتشغيل اليدوي، لأن جيتهاب ما بيعتبرش الـ`workflow_dispatch` مفعّل غير لما الملف يبقى على `main`. **ونفس القاعدة بتمنع التشغيل من الـAPI** (`POST /actions/workflows/{id}/dispatches`) لنفس السبب: الـworkflow مش موجود على الفرع الافتراضي.

يعني الطريق اليدوي بيتطلب إن الملف يوصل `main` — وده بالظبط اللي ممنوع. عشان كده الزر ده مش خيار، والقسم اللي بعده هو البديل الوحيد اللي بيشتغل من غير لمس `main`.

---

## 4) PR من `tests/treasury-race-a87adce` إلى `land/dec15`: بيشغّل ولا لأ؟

**أيوه، بيشغّل الاختبارات، ومش بيعمل merge.** ده مش استنتاج نظري: نفس المسار اشتغل في الريبو ده نفسه يوم 16 ديسمبر.

**الدليل من الريبو:**

| الحاجة | القيمة |
|---|---|
| PR | #37 — `agent/payroll-salary-month` → `land/dec15` |
| الـrun | [49723619297](https://github.com/youssef-elqady/GHOST-2.0/actions/runs/49723619297) |
| الحدث | `pull_request` |
| النتيجة | `success` — الـjobين (`sqlserver` و`unit-tests`) خلّصوا خضر |
| حالة الـPR | **لسه مفتوح لحد النهاردة**: `state: open` و`merged: false` — عمره ما اتعمل له merge |
| التوقيت | الـPR اتعمل 05:06:24 والـrun بدأ 05:06:29 — خمس ثواني |

يعني `pull_request` على فرع جوّه نفس الريبو، وأساسه `land/dec15`، بيشغّل الـworkflow فعلاً — والتشغيل جه من **فتح الـPR نفسه** مش من merge. والـPR ده قعد مفتوح تلات أيام من غير merge، والـrun بتاعه نجح. الاختبارات اشتغلت من غير merge، وده حصل بالفعل في الريبو ده، مش كلام نظري.

**ليه PR بتاعنا هيطابق الفلتر:**

- الـPR بيغيّر ملفين بس، تحت `backend/tests/GHOST.SqlServer.Tests/` → `backend/**` بيطابق.
- `pull_request` في الملف **مالهاش فلتر `branches`**، فأي أساس مقبول، و`land/dec15` مقبول.
- مفيش تعارض: `land/dec15` (`a87adce`) أب مباشر لـ`bca136e` — `git merge-base` بيرجّع `a87adce` نفسه.

**الـSHA اللي النتيجة بتتعلّق عليه — الجزء اللي هيسأل عليه:**

جيتهاب في أحداث `pull_request` **مابيشغّلش الـhead commit على طول**. بيبني commit دمج وهمي اسمه `refs/pull/<رقم>/merge` (أساس + فرع)، وبيشغّل عليه:

- `GITHUB_SHA` جوّه التشغيل = **commit الدمج** ده، مش `bca136e`.
- `actions/checkout@v4` من غير `ref` بياخد نفس الـcommit.
- قائمة Actions بتعرض الـrun على head الفرع (`bca136e`)، لكن الـcheck والـartifact مربوطين بالـrun ده، والـrun نفسه شغّال على الدمج.

**فهل الاختبارات بتختبر `bca136e` فعلاً؟ أيوه — بالسبب ده:**

الدمج بين `a87adce` (الأساس) و`bca136e` (الفرع) مش بيضيف ولا بيغيّر حاجة، لأن `a87adce` جوّه تاريخ `bca136e` أصلًا. فشجرة الدمج = شجرة `bca136e` بالحرف (`c882421c7748dc0ad7d3c0091f903b9d53f9dbe7`). الكود اللي بيتصرّف ويتشغّل هو كود `bca136e`، مش خليط.

**التحفظ الوحيد:** لو `land/dec15` اتحرّك قبل ما تعمل الـPR، الدمج هيبقى فيه الكوميتات الجديدة كمان، والنتيجة مش هتبقى على `bca136e` لوحده. عشان كده الترتيب الصح: **شغّل الـPR وهو واقف على `a87adce`**، ومتشغّلش تاني بعد ما الأساس يتحرّك من غير ما تعيد الحساب.

**والفرق اللي الـPR بيحمله (من `git diff --stat`):**

```
.../TreasuryFailureInjectionSqlServerTests.cs      | 350 ++++++++++
.../TreasuryPoolRaceSqlServerTests.cs              | 772 ++++++++++++++++++++++
2 files changed, 1122 insertions(+)
```

صفر تغيير في كود المنتج، صفر تغيير في أي workflow، صفر حذف. ملفين اختبارات بس.

---

## 5) تشغيل على `bca136e` تحديدًا من غير `main`

**أيوه ممكن، والطريق هو الـPR.** بس بفرق واحد لازم يبقى صريح: هتاخد **نتيجة صحيحة على كود `bca136e`**، مش **نتيجة مكتوبة على `bca136e` كـSHA**. التسمية على الـSHA نفسه بتتطلب push trigger على الفرع، وده تعديل في ملف الـworkflow — مرفوض دلوقتي.

### الطريق الأول (الموصى به): PR، مش merge

1. افتح الريبو على جيتهاب → **Pull requests** → **New pull request**.
2. **base:** `land/dec15` · **compare:** `tests/treasury-race-a87adce`.
3. اتأكد إن الصفحة بتقول قابلة للدمج، وإن **Files changed = 2** (ملفات اختبارات بس). لو ظهر أي ملف تاني، قف.
4. **Create pull request**. متلمسش "Merge pull request"، ومتفعّلش auto-merge.
5. الـrun بيبدأ لوحده في خلال ثواني: **Actions** → "SQL Server integration tests" → آخر run، هتلاقي `event: pull_request` والفرع `tests/treasury-race-a87adce`.
6. استنى. المرجع: run الـPR #37 خلّص في دقيقتين و19 ثانية. الـrace tests بتضيف لحد 3 ثواني انتظار لكل واحد (11 اختبار)، فالوقت المتوقع من 3 لـ6 دقايق.
7. افتح صفحة الـrun → **Summary** فيه جدول كل اختبار SQL ونتيجته. تفاصيل القبول في القسم ٦.
8. لما تخلص: **Close pull request** من غير merge. القفل مش بيمسح الفرع، ومش بيغيّر أي commit، ومش بيأثر على `land/dec15`.
9. لو عايز تشغيل تاني على نفس الكود: **Re-run all jobs** من صفحة الـrun. مش محتاج PR جديد.

**اللي بيتغيّر في الريبو بالطريق ده:** فرع الـPR نفسه (اللي موجود أصلًا)، وسجل PR (مقفول، من غير دمج). **اللي مبيتغيّرش:** `main`، `land/dec15`، `bca136e`، أي ملف workflow، وأي كود منتج.

### الطريق التاني: تشغيل محلي على جهازك — صفر تغيير في الريبو

ده الطريق الوحيد اللي مابيلمسش الريبو خالص. وميزته إنه لو اشتغل على SQL Server **Express** بتاع جهازك، بقى دليل على النسخة اللي بتهمك، مش على Developer بس.

محتاج: .NET 10 SDK، وSQL Server على الجهاز، ونسخة من الكود على `bca136e` في worktree منفصل (عشان ما تحرّكش الفرع اللي شغّال عليه).

```powershell
git -C E:\GHOST-dev fetch origin tests/treasury-race-a87adce
git -C E:\GHOST-dev worktree add E:\GHOST\GHOST-TREASURY bca136e24720340fa2bdef5bf1be29ffe954c4ad
```

بعد كده، من جوّه `E:\GHOST\GHOST-TREASURY`، سطر واحد في كل مرة (الـPowerShell عندك قديم ومابيقبلش `&&`):

```powershell
$env:GHOST_SCRATCH_TEST_CONNECTION_STRING = "Server=.;Database=GHOST_IT_TREASURY_1;Integrated Security=True;Encrypt=True;TrustServerCertificate=True"
dotnet ef database update -p backend/src/GHOST.Infrastructure -s backend/src/GHOST.API --connection "Server=.;Database=GHOST_IT_TREASURY_1;Integrated Security=True;Encrypt=True;TrustServerCertificate=True"
dotnet test backend/tests/GHOST.SqlServer.Tests/GHOST.SqlServer.Tests.csproj --filter "FullyQualifiedName~TreasuryPoolRaceSqlServerTests|FullyQualifiedName~TreasuryFailureInjectionSqlServerTests"
```

تحفظين على الطريق ده: **بيعمل قاعدة جديدة باسم `GHOST_IT_...` على جهازك**، والاسم لازم يطابق `GHOST_(SCRATCH|IT)_*` وإلا الـsuite بيرفض ويقف. وده قرارك، مش قرار حد تاني — وأنا ماعملتهوش.

### البدائل التانية، وأثر كل واحد

| البديل | بيشغّل الاختبارات؟ | بيتغيّر إيه | الحكم |
|---|---|---|---|
| إضافة `tests/treasury-race-a87adce` لـ`push.branches` في الملف | أيوه عند أي push | **ملف الـworkflow** + push | مرفوض دلوقتي — تعديل workflow |
| دمج الملف في `main` عشان الزر يظهر | أيوه | **`main`** | مرفوض — `main` ممنوع |
| force-push لـ`bca136e` على `wip/v2-features` (الفرع الوحيد في قائمة الـpush) | أيوه | `wip/v2-features` بيتكتب من الأول (مش fast-forward) + push لكود لسه ما اتقبلش | مش أنصح — بيكسر الفرع المتفق عليه |
| تشغيل محلي | أيوه | قاعدة scratch على جهازك بس | شغّال، ومحتاج موافقتك على القاعدة |

---

## 6) الـartifacts: بتظهر فين، وتقبل/ترفض على إيه

**بتظهر فين:** صفحة الـrun → تحت **Artifacts**، اسمين:

| الـartifact | جواه إيه |
|---|---|
| `sqlserver-integration-results` | مجلد `ci-out/`: `trx/sqlserver.trx` و`trx/sqlserver-pool.trx` (نتائج مفصّلة لكل اختبار)، `sql-test-console.log` و`sql-test-pool-console.log`، `summary.md`، `coverage-summary.md/json`، `schema-check.txt`، `sqlserver-info.txt`، `migrations.log`، `dotnet-version.txt`، `deadlock-reports.xml`، `EDITION-NOTE.md`، `sqlserver-startup.log` |
| `unit-test-results` | مجلد `ci-out-unit/`: `unit.trx` والـcoverage |

**وأهم من التنزيل:** نفس الملخص بيتكتب على صفحة الـrun نفسها في **Step summary** — جدول فيه Total/Passed/Failed/Skipped، وتحته سطر لكل اختبار SQL باسمه ونتيجته. يعني مش محتاج تنزّل حاجة عشان تعرف النتيجة.

ملاحظتين على الملف نفسه: الـupload شغّال بـ`if: always()` فبيتنفّذ حتى لو الاختبارات فشلت. لكن خطوة **"Run the pool-sensitive tests on their own database"** مالهاش `if: always()`، فلو الخطوة الأساسية فشلت (وده المتوقع) الخطوة دي بتتخطى و`sqlserver-pool.trx` مش هيبقى موجود — الملخص هيغطي المجموعة الأساسية بس.

**تقبل ولا ترفض — على الجدول ده:**

| تبص على إيه | تقبل | ترفض |
|---|---|---|
| عمود **Skipped** في جدول الـSQL | صفر | أي رقم غير صفر — الاختبار ما اشتغلش، وده فشل مش نجاح (البوابة نفسها بترفضه) |
| الـ**14 اسم** | كلهم ظاهرين في الجدول | اسم غايب، أو `NotExecuted` |
| **رسالة الفشل** | رسالة الـinvariant نفسها، زي `the drawer held 1000 and 1400 was taken out of it` | Exception، أو `A shift is already open`، أو timeout، أو خطأ compile |
| **اختبارات تانية** | كلها `Passed` | أي فشل في كلاس مش من الـ14 — معناه الشجرة مش نضيفة والنتيجة مش بتاعة الاختبارات |
| **عدد اختبارات الـSQL** | ≥ 46 (بوابة الملف: `--min-sql 46`) وزيادة 14 عن آخر run | أقل من 46 |
| **الـ14 عدّوا خضر** | — | **ده رفض.** على `a87adce` القفل مش موجود، فالنجاح معناه إن الاختبار مش بيثبت العيب |
| **الزمن** | كل race بيقف عند 3 ثواني كتير | run بيعلّق أو بيعدّي الـ40 دقيقة (سقف الـjob) |

الجدول ده هو اللي بيتحكم: بوابة الملف بترفض أي اختبار SQL مش `Passed`، وبترفض أي skip، وبترفض العدد أقل من 46. وأي فشل في اختبار مش SQL كمان بيفشّل البوابة.

**الاختبارات الأربعتاشر اللي تدوّر عليهم بالاسم في الجدول:**

| # | الكلاس | الاختبار |
|---|---|---|
| 1 | `TreasuryPoolRaceSqlServerTests` | `T1_two_owner_collections_racing_on_a_closed_drawer_never_take_more_than_it_held` |
| 2 | `TreasuryPoolRaceSqlServerTests` | `T2_two_expenses_racing_from_the_treasury_never_take_more_than_the_drawer_held` |
| 3 | `TreasuryPoolRaceSqlServerTests` | `T3_two_collections_racing_on_treasury_cash_ins_never_take_more_than_the_pool_held` |
| 4 | `TreasuryPoolRaceSqlServerTests` | `T8_two_collections_racing_on_the_open_drawer_never_make_it_negative` |
| 5 | `TreasuryPoolRaceSqlServerTests` | `T11_two_stock_receipts_paid_from_the_treasury_never_take_more_than_the_drawer_held` |
| 6 | `TreasuryPoolRaceSqlServerTests` | `T11b_two_receipts_on_two_different_closed_drawers_never_take_more_than_the_pool_held` |
| 7 | `TreasuryPoolRaceSqlServerTests` | `TP2_two_supplier_payments_racing_from_the_treasury_never_take_more_than_the_drawer_held` |
| 8 | `TreasuryPoolRaceSqlServerTests` | `TP3_two_payable_settlements_racing_from_the_treasury_never_take_more_than_the_drawer_held` |
| 9 | `TreasuryPoolRaceSqlServerTests` | `TP7_two_cash_ins_with_the_same_key_write_one_row_and_answer_the_same_snapshot` |
| 10 | `TreasuryPoolRaceSqlServerTests` | `TP8_two_refunds_racing_with_no_shift_open_never_pay_back_more_than_the_pool_held` |
| 11 | `TreasuryPoolRaceSqlServerTests` | `TP9_two_reversals_of_one_expense_put_the_money_back_once` |
| 12 | `TreasuryFailureInjectionSqlServerTests` | `T6_a_collection_larger_than_the_pool_writes_nothing_and_leaves_the_lock_free` |
| 13 | `TreasuryFailureInjectionSqlServerTests` | `T6b_a_failure_after_the_first_real_write_leaves_no_partial_rows_and_frees_the_lock` |
| 14 | `TreasuryFailureInjectionSqlServerTests` | `TP5_a_rejected_treasury_paid_receipt_leaves_no_orphan_cash_in_when_the_save_fails` |

---

## 7) التشغيل ده هيثبت إيه، ومش هيثبت إيه

**هيثبت:**

- إن الـ14 اختبار بيتصرّفوا (compile) وبيشتغلوا فعلاً على **SQL Server حقيقي**، مع الـmigrations الحقيقية لـ`a87adce`، على قاعدة معزولة مالهاش علاقة بأي حاجة عندك.
- هل العيب بيتكرر **حتمًا** بالـrendezvous على الكود الحالي — يعني هل الـbaseline حمرا فعلًا، ولا الاختبار بيدّي أخضر كدب.
- إن الـfailure injection بيسيب صفر صفوف جزئية على الكود الحالي ولا لأ.
- إن باقي مجموعة الـSQL لسه خضرا، والـunit suite ما اتأثرش.

**مش هيثبت:**

- **SQL Server Express** ولا ويندوز. الـCI نسخة Developer في كونتينر لينكس، والملف نفسه بيطبع الملاحظة دي في `EDITION-NOTE.md` كل run.
- **إن الإصلاح شغّال.** `bca136e` اختبارات بس، مفيش سطر إصلاح فيه. الأخضر مش هيجي غير بعد المرحلة الأولى.
- **إن تصميم القفل في خطة المرحلة الأولى صح.** الاختبار بيثبت العيب، مش إن الحل المقترح هو الحل الصح.
- **سلوك تحت حمل حقيقي.** كل اختبار طلبين بس، بشكل متعمّد ومُرتّب. عشرة طلبات متزامنة مسألة تانية.
- **الثبات (flakiness).** ده أول تشغيل في تاريخ الاختبارات دي؛ run واحد مش بيقول إنها مستقرة.
- **أي حاجة في الواجهة**، ولا التقارير، ولا الباكدج اللي بيتثبّت على جهاز.
- **إن ده بوابة إصدار.** ده baseline لعيب محدد، و"production ready" لسه كلمة ممنوعة.

**وسطر أخير مهم:** طول ما `land/dec15` واقف على `a87adce`، النتيجة بتاعة `bca136e` بالحرف. أول ما الأساس يتحرّك، الـPR بيبقى بيختبر حاجة تانية، والنتيجة القديمة ما تصلحش دليل على الجديد — نفس قاعدة الـSHA اللي عندك.
