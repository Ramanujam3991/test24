# test24

I'm taking over Veracode remediation for customer-portal-api (Spring Boot, JDK 21).
Please fix the issues below. Read the referenced files first, then apply fixes 
and explain each change.

==== SAST: CWE-73 External Control of File Name or Path ====
Three findings, all from java.nio.file.Path.of() being called with untrusted 
input that was only HTML-escaped (HtmlUtils.htmlEscape is NOT a path sanitizer):

1. customer-portal-api-service .../FileUtils.java line 177  (Issue 0000741)
2. customer-portal-api-service .../FileUtils.java line 212  (Issue 0000740)
3. customer-portal-api-service .../TradeService.java line 162 (Issue 0000709)

Required fix pattern for each:
- Add a centralized validator, e.g. SafePathResolver.resolve(String userInput, Path baseDir)
- Strip path separators and null bytes; reject input containing "..", "/", "\", ":"
- Use Files.getNameCount / Path.normalize() and verify the resolved real path 
  startsWith() an allow-listed base directory (use toRealPath() or toAbsolutePath().normalize())
- Reject anything failing the check with IllegalArgumentException — do not silently sanitize
- Replace the existing HtmlUtils.htmlEscape call in this flow; it's the wrong tool 
  and Veracode's taint analysis will keep flagging it
- Add unit tests covering: traversal ("../etc/passwd"), absolute paths, null bytes, 
  symlink escape, and a valid filename

Make the validator reusable so all three call sites use it. Show me the diff for 
each file plus the new validator class and tests.

==== SCA: dependency upgrades ====
1. org.apache.commons:commons-lang3  -> upgrade to 3.18.0 (CVE-2025-48924, DoS via 
   ClassUtils.getClass StackOverflowError). Check if it's a direct dep or transitive; 
   if transitive, add an explicit override in build.gradle.
2. org.apache.commons:commons-configuration2  -> upgrade to the latest patched 
   version (CVE-2025-46392, uncontrolled resource consumption). Find current version 
   first via `./gradlew dependencyInsight --dependency commons-configuration2` and 
   recommend the minimum safe version.

==== Deliverables ====
- Patch for FileUtils.java (lines 177 & 212)
- Patch for TradeService.java (line 162)
- New SafePathResolver utility + JUnit 5 tests
- build.gradle dependency updates with comments referencing the CVE IDs
- A short summary I can paste into the Veracode mitigation comment for each issue ID 
  (0000741, 0000740, 0000709) explaining the fix

Do NOT add @SuppressWarnings or Veracode mitigation annotations to bypass — these 
need real code fixes since they're projected High severity.
