# Kiswahili with Hamed — implementation status
The included Android UI is an offline prototype. The SQL schema is a starting point only; it is not connected to the UI and has not been deployed or tested.
## Launch requirements
1. Create a Supabase project and review/apply supabase/schema.sql. Configure secure server-side account creation, teacher approval, administrator roles and subscription expiry.
2. Never place a Supabase service-role key in an Android app.
3. Integrate a licensed payment gateway using server-side payment verification and webhook signatures. Phone number 0116825766 is a contact/payment reference, not an automatic gateway.
4. Implement premium messaging eligibility and live video using an approved provider.
5. Provide privacy policy, terms, teacher verification, account deletion, moderation and support.
6. Test real sign-up, payment, subscription expiry, premium entitlement and Android installation before public launch.
## APK
The included GitHub Actions workflow produces an unsigned-for-release debug APK. It is for private testing, not Google Play publication.
