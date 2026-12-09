# Sempi-Edu Android starter

A native Android prototype built with Kotlin and Jetpack Compose.

## Open the project
1. Install Android Studio (current stable version).
2. Open this folder in Android Studio.
3. Allow Gradle sync to complete.
4. Run the `app` configuration on an emulator or Android phone.

## Included prototype screens
- Home screen
- P1–P7 class selector
- Subject selector
- Sample multiple-choice quiz
- Simulated learning rewards (UGX 10 per correct answer)
- Demo wallet
- Parent dashboard

## Important: prototype only
The wallet and rewards are simulated local app state. There is no real deposit, mobile-money connection, bank integration, withdrawal, account login, cloud database, or real-money cashback. Do not collect real payments or promise cash rewards using this prototype.

Before a public launch, add:
- Secure backend and database
- Parent identity/account verification and guardian consent
- Child-safe accounts and privacy controls
- Server-side question/score validation and anti-cheat protections
- A legally reviewed rewards model and transparent cashback limits
- A licensed payment provider for Uganda (for example, an appropriate mobile-money aggregator)
- Auditable wallet ledger, reconciliation, refunds and fraud controls
- Curriculum review by qualified Ugandan primary educators

The sample questions are illustrative and are not a complete or officially approved Uganda curriculum question bank.


## Sempi-Edu reward and commission rules (product decision)
- Child reward target: UGX 10 per correct answer.
- App owner commission target: 10% of each successful parent deposit.
- Proposed deposit split: 90% remains allocated to the child's learning/reward funds; 10% is the owner's commission.
- These are product requirements only in this starter. The prototype does not implement real-money deposits, commission settlement, cash withdrawals, or a server-enforced reward budget.


## Phone-only cloud build (GitHub Actions)
The `.github/workflows/android-build.yml` workflow builds a debug APK in GitHub Actions. Upload the extracted project files to a GitHub repository on the `main` branch, then open the repository's Actions tab and run **Build Sempi-Edu APK**. Download the `sempi-edu-debug-apk` artifact from the completed run and extract the APK on the phone.
