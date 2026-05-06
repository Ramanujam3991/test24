# test24
Before I commit, please do the following checks and fixes:

1. COMMIT MESSAGE
   The current commit message is "PSNG-7582-revert-trade-upload-fix" which is 
   wrong — this is a Veracode remediation, not a revert. Change it to:
   "PSNG-8264 fix Veracode CWE-73 path traversal in FileUtils and TradeService 
    + bump commons-lang3 to 3.18.0 and commons-configuration2 to 2.11.0"

2. GRADLE-WRAPPER.PROPERTIES
   This file is in the changeset but I didn't ask for a Gradle wrapper change. 
   Show me the diff and explain why it changed. If it's not required for the 
   Veracode fix, revert it — I want this PR scoped to security remediation only. 
   If it IS required (e.g. needed for JDK 21 compatibility with a plugin), 
   leave it but tell me why.

3. VERIFY DEPENDENCY OVERRIDES ACTUALLY RESOLVED
   Run these and show me the output:
     ./gradlew :customer-portal-api-service:dependencyInsight --dependency commons-lang3
     ./gradlew :customer-portal-api-service:dependencyInsight --dependency commons-configuration2
   Confirm the resolved versions are 3.18.0 and 2.11.0 respectively. If Spring 
   Boot's BOM is pinning an older version and overriding our constraint, fix it 
   using a proper resolution strategy or constraints block — not just an 
   implementation() line that gets ignored.

4. LOCAL BUILD + TEST
   Run `./gradlew clean build` and confirm:
     - Compilation succeeds
     - All SafePathResolverTest cases pass
     - No existing tests broke from the TradeService change
   If anything fails, fix it and re-run until green. Show me the final test 
   summary.

5. SCOPE CHECK
   List every file in the changeset and confirm each one is necessary for the 
   Veracode fix. Anything unrelated should be reverted.

Do not commit yet — just report back with the results and any fixes you made. 
I'll review and commit manually.
