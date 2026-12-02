# Issues faced and lessons learned

Real problems from the lab, and what each one taught me.

## 1. Failed logins never locked the account
- **Problem:** Wrong passwords only slowed down the sign-in. The account never locked.
- **Cause:** The Default Domain Policy has no lockout threshold by default.
- **Fix:** Set the Account Lockout Policy to 3 invalid attempts, then ran `gpupdate /force`.
- **Lesson:** Check the policy before assuming a lockout will happen.

## 2. PowerShell cmdlet not recognised
- **Problem:** `Get-ADPrincipalGroupMembership` returned "term is not recognised".
- **Cause:** A typo in the cmdlet name.
- **Fix:** Retyped it correctly. Tab completion avoids the mistake.
- **Lesson:** Read the first line of an error before looking for complicated causes.

<img src="images/lesson-powershell-typo.png" width="700" alt="PowerShell cmdlet typo error">

## 3. New password rejected at first sign-in
- **Problem:** After a forced password change, Windows refused the new password.
- **Cause:** The password did not meet the domain's length and complexity rules.
- **Fix:** Chose a longer password with upper and lower case, a number and a symbol.
- **Lesson:** Tell users the password rules before they hit the error.

<img src="images/003-password-rejected.png" width="600" alt="Password does not meet complexity requirements">

## 4. Group changes did not apply straight away
- **Problem:** A newly added group member could not use the resource.
- **Cause:** Group membership is read at sign-in.
- **Fix:** Sign out and in again.
- **Lesson:** Tell the user to re-login after a group change.

## 5. Share permission was Read-only
- **Problem:** HR members could open the HR share but not create files.
- **Cause:** The share permission for HR-Files was Read. Effective access is the stricter of share and NTFS permissions.
- **Fix:** Changed the share permission to Change (not Full Control). NTFS stays at Modify.
- **Lesson:** Check both share and NTFS permissions.

<img src="images/010-share-permissions-before.png" width="520" alt="Share permission set to Read">

## 6. Saved query in ADUC returned nothing
- **Problem:** The "Locked users" saved query was empty while PowerShell reported a locked account.
- **Fix used:** `Search-ADAccount -LockedOut` as the main method.
- **Lesson:** Know the command line as a reliable second method.

## 7. Entra sign-in error from a trailing dot
- **Problem:** Entra showed "redirect URI does not match" when signing in as the agent.
- **Cause:** The address was typed as `entra.microsoft.com.` with a dot on the end.
- **Fix:** Typed `entra.microsoft.com` without the dot.
- **Lesson:** Check the exact address before looking for account problems.

<img src="images/lesson-entra-redirect-error.png" width="500" alt="Entra redirect URI error">

## 8. "No role assignments found"
- **Problem:** The Helpdesk Administrator assignments page said none were found.
- **Cause:** The search box only filters people who already have the role, and nobody had it yet.
- **Fix:** Cleared the search and used Add assignments.
- **Lesson:** An empty list can mean "nothing assigned yet".

## 9. `%logonserver%` printed as text
- **Problem:** `echo %logonserver%` in PowerShell printed `%logonserver%` instead of the server name.
- **Cause:** `%variable%` works in Command Prompt. PowerShell uses `$env:` variables.
- **Fix:** Run `$env:LOGONSERVER` in PowerShell, or use Command Prompt.
- **Lesson:** Know which shell you are in.

<img src="images/011-whoami-domain-user.png" width="650" alt="whoami and echo logonserver in PowerShell">
