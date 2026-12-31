# Smart Campus Parking - Exercise 8 Submission

## Student Details

- **Student:** Ayman Serhan (אימן סרחאן)
- **ID:** 212814354
- **Submission Type:** Individual
- **GitHub Repository:** https://github.com/Aymanserhan7/Ex8_SmartCampusParking- **Course:** 61756 - Software Engineering Methods, Braude College of Engineering, Karmiel

## Build & Verify (No MySQL Needed for Domain Tests)
1. Open `ex8/pom.xml` in IntelliJ IDEA Ultimate (BellSoft Liberica Full JDK 25) and run **Sync All Maven Projects** (`Ctrl + Shift + O`).
2. Run `ParkingDomainPatternsTest` directly from IntelliJ (or `mvn test -pl parking-server -am "-Dtest=ParkingDomainPatternsTest" "-Dsurefire.failIfNoSpecifiedTests=false"`) -> **6/6 GREEN** in-memory.
3. Verify existing suites remain GREEN (`OcsfPlusFrameworkTest`, `ParkingClientServiceTest`, `ParkingBoardControllerTest`).

4. To run all four required suites from the project root, use `mvn test "-Dtest=ParkingDomainPatternsTest,OcsfPlusFrameworkTest,ParkingClientServiceTest,ParkingBoardControllerTest" "-Dsurefire.failIfNoSpecifiedTests=false"`.

## Verification Checklist
- [x] `AvailableState` & `ReservedState` (`test01`) - PASSED
- [x] `StandardZoneStrategy` & `PeakHoursPricingStrategy` (`test02`) - PASSED
- [x] `AuditLogReservationDecorator` (`test03`) - PASSED
- [x] `QuotaValidationDecorator` (`test04`) - PASSED
- [x] AI-assisted `test05_maintenanceSpotAndQuotaReleaseRecovery` - PASSED
- [x] `SpotEventPublisher` & `AuditSpotObserver` (`test06`) - PASSED
