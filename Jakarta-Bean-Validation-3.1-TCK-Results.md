# Compatibility Certification Information
Issue: (https://github.com/jakartaee/validation-spec/issues/281)

- [x] Organization Name ("Organization") and, if applicable, URL:<br/>
  Red Hat, https://www.jboss.org/
- [x] Product Name, Version and download URL (if applicable):<br/>
  Hibernate Validator, 8.0.1.Final, http://hibernate.org/validator/releases/8.0/
- [x] Specification Name, Version and download URL:<br/>
   Jakarta Bean Validation 3.1, https://jakarta.ee/specifications/bean-validation/3.1/
- [x] TCK Version, digital SHA-256 fingerprint and download URL:<br/>
  3.1.0, ed25281dad4ce0f04b040ff910f7cdbf6758bc20609d7d185bb9d8e720cddb17
  https://download.eclipse.org/ee4j/bean-validation/3.1/beanvalidation-tck-dist-3.1.0.zip
- [x] Public URL of TCK Results Summary:<br/>
  https://github.com/jakartaredhat/beanvalidation-tck/wiki/Jakarta-Bean-Validation-3.1-TCK-Results
  Includes both Java SE 17 and 21 runs
- [x] Java runtime used to run the implementation:<br/>
    openjdk version "21.0.1" 2023-10-17 LTS
    OpenJDK Runtime Environment Temurin-21.0.1+12 (build 21.0.1+12-LTS)
    OpenJDK 64-Bit Server VM Temurin-21.0.1+12 (build 21.0.1+12-LTS, mixed mode, sharing)

    openjdk version "17.0.9" 2023-10-17
    OpenJDK Runtime Environment Temurin-17.0.9+9 (build 17.0.9+9)
    OpenJDK 64-Bit Server VM Temurin-17.0.9+9 (build 17.0.9+9, mixed mode, sharing)
- [x] Summary of the information for the certification environment, operating system, cloud, ...:<br/>
  EF CI environment
 Linux basic-2vd69 6.2.9-300.fc38.x86_64 SMP PREEMPT_DYNAMIC Thu Mar 30 22:32:58 UTC 2023 x86_64 GNU/Linux
- [x] By checking this box I acknowledge that the Organization I represent accepts the terms of the [EFTL](https://www.eclipse.org/legal/tck.php).
- [x] By checking this box I attest that all TCK requirements have been met, including any compatibility rules.

# Hibernate Validator 8.0.1.Final + Java SE 21
```bash
+++ TCK Run:
[INFO] Scanning for projects...
[INFO] 
[INFO] -------------------< jakarta.validation:tck-runner >--------------------
[INFO] Building Example Jakarta Validation TCK Runner 3.1.0
[INFO]   from pom-local.xml
...
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running TestSuite
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.
Mar 29, 2024 7:57:56 PM org.hibernate.validator.internal.util.Version <clinit>
INFO: HV000001: Hibernate Validator 8.0.1.Final
...
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 981, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] 
[INFO] --- surefire-report:3.2.5:report-only (generate-test-report) @ tck-runner ---
[INFO] Rendering content with org.apache.maven.skins:maven-default-skin:jar:1.3 skin.
[WARNING] Unable to locate Test Source XRef to link to - DISABLED
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  50.961 s
[INFO] Finished at: 2024-03-29T19:58:26Z
[INFO] ------------------------------------------------------------------------
```
[Full se-21-run.log](https://github.com/jakartaredhat/beanvalidation-tck/files/14808228/se-21-run.log)


# Hibernate Validator 8.0.1.Final + Java SE 17

```bash
+++ TCK Run:
[INFO] Scanning for projects...
[INFO] 
[INFO] -------------------< jakarta.validation:tck-runner >--------------------
[INFO] Building Example Jakarta Validation TCK Runner 3.1.0
[INFO]   from pom-local.xml
...
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running TestSuite
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.
Mar 29, 2024 8:01:26 PM org.hibernate.validator.internal.util.Version <clinit>
INFO: HV000001: Hibernate Validator 8.0.1.Final
Mar 29, 2024 8:01:34 PM 
...
[INFO] Tests run: 981, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 29.89 s -- in TestSuite
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 981, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] 
[INFO] --- surefire-report:3.2.5:report-only (generate-test-report) @ tck-runner ---
[INFO] Rendering content with org.apache.maven.skins:maven-default-skin:jar:1.3 skin.
[WARNING] Unable to locate Test Source XRef to link to - DISABLED
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  51.638 s
[INFO] Finished at: 2024-03-29T20:01:54Z
[INFO] ------------------------------------------------------------------------
```
[Full se-17-run.log](https://github.com/jakartaredhat/beanvalidation-tck/files/14808250/se-17-run.log)

