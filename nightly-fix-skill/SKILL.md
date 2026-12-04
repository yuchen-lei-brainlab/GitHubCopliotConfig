---
name: nightly-fix
description: Build the relevant solution, run the `nightly` code-quality pipeline on a package, fix findings, rebuild, and collect verified fixes in a Perforce changelist. Use when asked to make a package "nightly clean".
---

# Nightly Fix Skill

Before proceeding, read and follow `COMMON.md` in this skill's directory. When using the repository source directly, read `..\nightly-common\COMMON.md` instead. If the file is missing, stop and report the installation problem.

For `pt updateclient`, exclude clobber warnings before evaluating update blockers; report them, preserve the files, and continue to the baseline build as specified in `COMMON.md`. This includes files opened by another user or changelist. Require exit code `0` and no actual update errors. This exception does not waive build errors or nightly-check findings.

## Input
A package path relative to `C:\perforce\AnmaTest`, e.g. `BOLDMRIMapping/logic`
→ working folder `C:\perforce\AnmaTest\BOLDMRIMapping\logic`.

## What `nightly` does (defined in the PowerShell profile)
```
nightly [-startStep N]
  checkout   -> p4 edit ...\*.h ...\*.cpp
  steps (index 0..4), each followed by prompt "Continue to next step? (y/n/r)":
    0 clang    -> Py $CLIENT_ROOT\tools\CodeQualityCheckTools\ClangTidy\clang-tidy.py -config anma
    1 iwyu     -> execIwyu
    2 checkstd -> removeBak; $CLIENT_ROOT\tools\checkstandards\bin\checkStandards.exe .
    3 dox      -> braindox --html --omitextrapages --notransitionguides .
    4 lint     -> bm . -c VC143LintRelease
  format     -> $CLIENT_ROOT\tools\bm\bin\formatcpp.exe .
  revert     -> p4 revert -a   (reverts unchanged files)
  prints "Everything is fine."
```
`y` = next step, `r` = repeat the current step, `n` = stop.

## Requirements
- Every nightly command runs in a **new Developer PowerShell window** (see "Running a step" below). Do not run long steps in the agent terminal, because it times out ("A task was canceled").
- The new window loads the user profile, so `nightly`, `clang`, `iwyu`, `checkstd`, `dox`, `lint`, `format`, `checkout`, `revert`, `Py`, `Say` and `$CLIENT_ROOT` are defined.

## Running a step (new Developer PowerShell window)
Define this helper once in the agent terminal. It opens a new Developer PowerShell window for one step, writes all output to a log file, and writes a `.done` marker file at the end:
```powershell
function Invoke-NightlyStep([string]$Step, [string]$Dir) {
    $vs   = & "${env:ProgramFiles(x86)}\Microsoft Visual Studio\Installer\vswhere.exe" -latest -property installationPath
    $logs = "$env:TEMP\nightly"; New-Item -ItemType Directory -Force $logs | Out-Null
    $log  = "$logs\$Step.log"; $done = "$log.done"
    Remove-Item $log, $done -ErrorAction SilentlyContinue
    $cmd = "& '$vs\Common7\Tools\Launch-VsDevShell.ps1' -Arch amd64 -SkipAutomaticLocation | Out-Null; " +
           ". `$PROFILE; Set-Location '$Dir'; & $Step *>&1 | Tee-Object -FilePath '$log'; " +
           "Set-Content '$done' `$LASTEXITCODE"
    Start-Process powershell.exe -ArgumentList '-ExecutionPolicy', 'Bypass', '-Command', $cmd
    return $log
}
```
Usage:
1. Start the step: `$log = Invoke-NightlyStep clang C:\perforce\AnmaTest\BOLDMRIMapping\logic`.
2. Poll with short commands until `"$log.done"` exists: `Test-Path "$log.done"`, waiting with `Start-Sleep 30` between checks. Never wait in a single long command.
3. Read the result, including `FAILED` findings: `Select-String -Path $log -Pattern 'warning|error|FAILED' | Select-Object -First 100`. Inspect the complete relevant findings, not only the first 100 matches.

Python per step: `clang` fails with `ModuleNotFoundError: No module named 'utils'` under the Cygwin Python set by the profile, because Cygwin treats `C:/...` paths as relative. For `clang`, add `` `$global:PythonExe='C:\Program Files\Python313\python.exe'; `` after `. `$PROFILE;` in `$cmd`. `iwyu` needs the default Cygwin Python, so leave the variable unchanged for it.

Reading results: `lint` is clean when it ends with `OK` and shows no `Warning`, `Error` or `Info` lines with a number.

The window closes automatically when the step finishes; its log and `.done` marker remain available.

## Procedure
The interactive prompt cannot be answered reliably from the agent terminal. Run the same functions one at a time and make each y/r decision yourself. This produces the same result as `nightly`.

1. `Set-Location C:\perforce\AnmaTest\<package>` (for example `C:\perforce\AnmaTest\BOLDMRIMapping\logic`).
2. Select and build the relevant solution as specified in `COMMON.md`. If the initial build fails or cannot be verified, stop immediately.
3. Prepare the package files without creating a changelist yet:
   - First save the files that are already open in the default changelist: `$pre = p4 opened -c default | % { ($_ -split '#')[0] }`.
   - Run `checkout` in the package folder (quick, so the agent terminal is fine).
   - Record the newly opened package files separately from `$pre`. Leave existing opens and the newly opened files in their current changelists until the final build passes. Track any additional approved files opened for this task separately; do not include pre-existing opens without the user's approval.
4. For each step in this order: `clang`, `iwyu`, `checkstd`, `dox`, `lint`:
   1. Run the step in a new Developer PowerShell window with `Invoke-NightlyStep <step> <folder>`. Poll until it finishes, then read the log.
   2. Review the output for errors, warnings and `FAILED` findings that belong to this package's files, independently of the exit code. For IWYU, read the processed per-file findings and follow the wrapper guidance in `COMMON.md`. Ignore reported writable-file clobber warnings for unrelated files; do not fix or treat them as findings. For clang-tidy, also check the check name in brackets, for example `[modernize-use-nodiscard]`.
   3. **If any error, warning or applicable `FAILED` finding remains (this is the "r" answer):**
      - Fix the source code at the root cause. Do not silence it with `NOLINT` or by changing settings unless a real fix is impossible. If it is impossible, explain why.
      - Follow the existing code style. C++20.
      - Track every modified or newly created file and each fix for the eventual changelist description. Open any additional approved existing files for edit in the default changelist, but do not move or add files to the new changelist before the final build passes.
      - Run the **same step again** and repeat until it reports no errors, warnings or applicable `FAILED` findings.
   4. **If the output is clean (this is the "y" answer):** go to the next step.
5. Review the include grouping of every changed C++ file as described in `COMMON.md`. Run `Invoke-NightlyStep format <folder>` and wait for it to finish; inspect the log and exit status, and treat failure as a blocker. Review the include grouping again, then run `& "$CLIENT_ROOT\tools\bm\bin\formatcpp.exe" --verify <folder>` and require exit code `0`. If a separator or corresponding header needs correcting, fix it and repeat this step. Include any approved changed files outside the package in the formatting and verification scope.
6. Final verification: run all five steps again with `Invoke-NightlyStep`, one after another. After the final IWYU run finishes, run the applicable Formatting and Keywords checks as specified in `COMMON.md`. If any step requires a fix, go back to step 4 for that check, then repeat **both** steps 5 and 6 on the resulting files. Continue only when formatting, include grouping, and every check pass on the final state with no subsequent source edits.
7. Rebuild the same solution or solutions as in step 2, following `COMMON.md`. If a build fails or cannot be verified, stop and report the blocker; leave the edits and opened files in place and do not create or populate a changelist.
8. After the final build succeeds, if there are changed files, create one **empty** changelist. Remove the `Files:` section, otherwise every file in the default changelist is moved into it:
   ```powershell
   $spec = (p4 change -o) -join "`n" -replace '(?s)\nFiles:.*$','' -replace '<enter description here>','CHANGED: <package> nightly fixes'
   $cl = ((($spec | p4 change -i) -split ' ')[1])
   ```
   Move only the tracked, changed files opened for this task into `$cl` using `p4 reopen -c $cl <file>`; use `p4 add -c $cl <file>` for newly created files. Do not move unrelated or pre-existing opens without approval. Update the description with one short line per fix; it must start with `CHANGED:` and mention `clang-tidy` if those findings were fixed. Follow the test-review description rule in `COMMON.md`. Check every Perforce command for success and verify the changelist contents and description; report any failure as blocked. Revert only unchanged files opened by this task, not unrelated opens. If no files changed, do not create an empty changelist.
9. Report the initial and final build results, the changelist number and final description if created, and the files that were changed. Do **not** submit the changelist.

## Notes
- Keep fixes minimal and only inside the package folder. Shared headers from other packages may be affected. Ask before changing them.
- IWYU fixes are add/remove `#include` changes.
- `checkstd` runs `removeBak` first. Never commit `.bak` files.
