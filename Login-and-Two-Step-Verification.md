# Login and Two-Step Verification

Every staff sign-in is two steps: a password, then a one-time email code (OTP), unless the
browser is already marked as a trusted device. This page covers the login flow, lockouts,
"remember this device," password reset, and session lifetime. For who can do what once
signed in, see [[Roles-and-Permissions]]; for the underlying request-level protections, see
[[Security-Model]].

## Using it

**Signing in:**
1. Go to `/login`, enter your email and password.
2. If the password is correct and this browser isn't already trusted, a 6-digit code is
   emailed to your address. Enter it on the next screen — it expires after 10 minutes.
3. Optionally tick **Remember this device** before submitting the code. If you do, this
   browser skips the code step for 14 days on future logins from the same account.
4. On success you're signed in and redirected to the dashboard (or, for an Event Organiser,
   straight to `/my-events`).

**If you get locked out:** five wrong passwords, or five wrong verification codes, locks the
account for 15 minutes. The login screen tells you the account is locked — just wait, or ask
an admin to unlock you early from **Users** (see [[User-Management]]).

**Forgotten password:**
1. On the login page, choose **Forgot password**, enter your email.
2. You'll always see the same "check your email" response, whether or not that email has an
   account — this is deliberate, so the page can't be used to find out who has an account.
3. If an account exists, a reset link arrives, valid for 1 hour and usable once. Follow it,
   choose a new password meeting the strength rule (8+ characters, upper, lower, digit,
   symbol). This also signs you out everywhere else and clears any lockouts.

**Managing trusted devices:** go to **My Account** (`/account`) to see every device you've
told the system to remember, with when it was last used, and revoke any you don't recognise
— useful if you ticked "remember" on a shared or public computer by mistake.

**Local development:** `DISABLE_OTP=true` in `.env.local` skips the code step entirely so you
don't need working email to develop locally. It is refused outright if the app detects a
production environment.

## How it works

The full flow is implemented in `src/auth.ts` (`authorizeCredentials`, the NextAuth
Credentials provider) plus `src/lib/actions/auth.ts` (self-service password reset). The
Edge-safe half of the config used by `middleware.ts` lives in `src/auth.config.ts` — see
[[Security-Model]] for the Edge/Node split.

**Two-step flow in detail.** The credentials form is submitted twice under the hood: once in
`mode: "password"`, once in `mode: "otp"`. On the password step, a correct password causes
the server to generate, HMAC-hash, and store a 6-digit code (10-minute expiry) and email it —
then deliberately *reject* the sign-in attempt with a distinguishable error so the client
knows to show the code-entry screen. The client resubmits with `mode: "otp"` and the code;
only a valid, unexpired, unused code completes the sign-in. The code itself is generated with
rejection-sampling over a CSPRNG so every 6-digit value is equally likely, and it's compared
using a timing-safe comparison rather than `===`. Consuming an OTP is atomic — a database
update conditioned on the exact code still being present — so two near-simultaneous
submissions of the same correct code can't both succeed and mint two sessions.

**Trusted devices.** Ticking "remember this device" after a successful code entry writes an
opaque, random token into an httpOnly cookie and stores only its HMAC in the database
against your user, with a 14-day expiry. On a later password-only sign-in, if that cookie is
present, valid, unexpired, and belongs to the account being signed into, the code step is
skipped entirely. Trust survives an ordinary sign-out (that's the point — "remember" should
mean the next normal login skips the code too), but a password reset or an admin-forced
password change clears all trusted devices for that account immediately. Trust can also be
revoked per-device from **My Account**.

**Lockouts.** Failed password attempts and failed code attempts are tracked and locked out
independently (5 attempts → 15-minute lock each), both stored in the database rather than in
memory, so they're correct no matter how many app instances are running. A lock is always
surfaced as "account locked," even if, for example, an outstanding code has since expired —
the lock check runs before the expiry check. A password-locked account cannot bypass the
lock by using a leftover unexpired code from before the lock, and an OTP-brute-force lock
survives a fresh, correct password resubmission (the code lockout isn't reset just because
the password step was retried).

**Password reset.** Reset requests are rate-limited per target email and per requesting IP,
using the same database-backed limiter as login. The response is identical whether or not
the email belongs to an account, and a deliberate small random delay is added to the "no such
account" and "already have an active reset link" paths so they can't be distinguished from
each other by response timing. The reset token itself is single-use and time-boxed, consumed
atomically so two submissions of the same link can't both succeed.

**Session lifetime.** A sign-in issues a JWT-based session. Every request re-validates the
token server-side against the database: a deleted, archived, or now-locked account, or one
whose sessions were force-invalidated (by a password change, forced reset, or explicit
sign-out), has its session killed immediately even though the JWT itself hasn't expired.
Non-"remembered" sessions get a 4-hour hard cap plus an idle timeout (default 60 minutes,
configurable by an admin in Settings); "remembered" sessions instead get a 7-day sliding idle
window with no separate hard cap.

## Configuration

| Variable | Purpose |
|---|---|
| `AUTH_SECRET` (or legacy `NEXTAUTH_SECRET`) | Signs sessions and is used to HMAC verification codes and trusted-device tokens. |
| `AUTH_URL` (or legacy `NEXTAUTH_URL`) | Public app URL; must match the real origin in production or sign-in redirects and reset links break. |
| `GMAIL_USER` / `GMAIL_APP_PASSWORD` | SMTP credentials the verification-code and password-reset emails are sent through. |
| `DISABLE_OTP` | Local-development-only flag to skip the email code step. Refused if the app detects it's running in production. |
| `SESSION_IDLE_TIMEOUT_MINUTES` (in-app Settings, not an env var) | How long a non-"remembered" session may sit idle before expiring; defaults to 60 minutes if unset. |
