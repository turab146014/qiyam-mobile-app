# Security note: old OTP flow and its replacement

## The old flow (Appwrite), and why it was unsafe
- **The OTP code was created on the phone** (`utils/auth/generateOtp.ts`).
  Code that runs on the phone can be read and changed, so the app itself
  knew the "secret" it was supposed to check.
- **OTP codes were stored in a database table that the app could read.**
  Anyone with the app's public project settings could read valid codes
  and verify emails or reset passwords for other users.
- **Password reset ran through a server function** that the app could call
  with only an email and a code, which made the weak codes above the only
  protection.
- **Sensitive personal data (CNIC)** was collected and stored without a
  clear need.

## What replaced it (Qiyam API)
- Verification and reset codes are **created, sent and checked only on the
  server**. The app never sees a valid code before the user types it.
- Password reset is a 3-step server flow: request code → verify code
  (returns a short-lived reset token) → set the new password.
- Login uses **JWT access tokens (30 minutes) and rotating refresh
  tokens**, stored in the phone's **secure storage** (`expo-secure-store`).
- Changing or resetting the password **invalidates old refresh tokens**.
- **CNIC was removed** from sign-up. Phone is optional.
- All Appwrite code and packages were removed from the app.

## Still to do (backend / admin, not app code)
- **Shut down the old Appwrite project**: delete the OTP table, the old
  functions, and stored user data (including CNIC).
- **Rotate or delete** any Appwrite API keys that existed.
- Check the old project's logs for suspicious OTP or reset activity, if
  needed.