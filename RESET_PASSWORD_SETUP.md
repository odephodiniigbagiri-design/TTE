# Reset password: set up in 5 steps

## 1. Upload these files (same level as classroom.html)
- reset-password.html  (new)
- classroom.html       (updated: "Forgot your password?" now opens the new page)
- sw.js                (updated)

## 2. Tell Supabase where the page lives
Supabase dashboard, Authentication, URL Configuration:
- **Site URL**: your live site address, for example `https://your-site.vercel.app` (no slash at the end).
- **Redirect URLs**: add `https://your-site.vercel.app/reset-password.html`

## 3. Use the TTE email
Authentication, Email Templates, **Reset Password**:
- Subject: `Reset your TTE password`
- Body: open `email-reset-password.html`, copy everything under the first comment, paste, Save.

This version sends a link that is only used when the trainee presses "Save new password" on the page,
so email security scanners and WhatsApp previews cannot use the link up before the trainee does.

## 4. Set up real email sending (important)
Supabase's built-in email sender is for testing only: it sends very few emails per hour and may land in spam.
Project Settings, Authentication, **SMTP Settings**: switch on "Enable Custom SMTP" and enter the details of a
sending service (for example Brevo, Resend, Mailgun or a Gmail address with an app password).
Without this, many trainees asking at once will see "Too many requests".

## 5. Test it
1. Open `classroom.html`, tap **Forgot your password?** (your email is carried over).
2. Open the email, tap **Choose a new password**, type the new password twice, Save.
3. Sign in with the new password.

## If something goes wrong
- "This link has expired": links work once and expire (Authentication, Email, "OTP expiry"). Request a new one.
- "Redirect URL not allowed" or the link goes to the wrong page: recheck step 2.
- No email arrives: check spam, then step 4.
- Works for trainees and for the admin account in the same way.
