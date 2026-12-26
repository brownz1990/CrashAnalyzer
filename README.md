# Crash History Analyzer
Android starter app for descriptive statistics on historical multiplier data from an HTTPS JSON endpoint you own or are authorized to use.

Important:
- No official 1xBet Crash API connection is included.
- Do not scrape or bypass 1xBet login/security controls; do not share account passwords, cookies, or tokens.
- This app does not predict the next crash or provide betting advice.
- Expected JSON: `[1.2,2.1,1.0]` or `{"data":[1.2,2.1,1.0]}`. For objects, a numeric `multiplier` field is accepted.
- Build using Android Studio, JDK 17, Gradle 8.9, Android Gradle Plugin 8.7.3.
