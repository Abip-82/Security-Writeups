# Pre-Account Takeover via OAuth + Persistent session + Complete takeover afterwards on target.com

Status: Fixed 
Target: Redacted.com  
Severity: High (P2)

## TL;DR

Found a pre-account takeover vulnerability on target.com involving improper OAuth account linking and the application's failure to verify email ownership during account registration. An attacker can pre-register an account using someone else's email address and an attacker-controlled password. When the legitimate owner later signs in using Google OAuth, the application links their Google identity to the attacker's already existing account instead of properly handling the conflict. The most interesting part is that the attacker's original authenticated session remains valid even after the victim successfully signs in. This effectively allows both parties to access the same account simultaneously, with the attacker retaining persistent access without the victim necessarily knowing about it. This writeup covers how the issue works, how I found it, and how I chained it with insecure email change to achieve complete account takeover along with its impact and other details.

## Background

Pre-account takeover is a type of account takeover vulnerability where an attacker gains control over an account before its legitimate owner even creates or activates it.
This commonly happens when an application allows users to register accounts without verifying email ownership and later improperly handles account linking during authentication.
In this case, target.com allows users to register using an arbitrary email address without requiring email verification before accessing the account. This creates an opportunity for an attacker to register an account using a victim's email address and set their own password.
The problem arises when the legitimate owner eventually attempts to sign in using an OAuth provider such as Google. Instead of detecting that an account with the same email already exists and handling the situation securely, the application links the incoming OAuth identity to the previously created account.
An important security principle here is that an application should never assume that an existing account is controlled by its legitimate owner simply because an incoming OAuth identity has the same email address. Account linking and email ownership verification must be handled carefully.

## Discovery

I was testing the authentication flow of target.com and noticed that the application allowed account registration without verifying ownership of the email address being used.
This immediately caught my attention because I started thinking about what would happen if someone registered an account using another person's email address and that person later attempted to sign in using Google. I tested this scenario using two separate browser sessions, one acting as the attacker and the other as the legitimate victim.

First, I registered an account using an email address belonging to my test victim account and set an attacker-controlled password. To my surprise, the application allowed me to log in without verifying the email address.

I kept the attacker's session active and switched to the victim's browser. I then attempted to sign in using Google with the same email address.

Instead of properly handling the existing unverified account, the application allowed the victim to enter the account that had already been registered by the attacker.

Now, the interesting part: I switched back to the attacker's original browser session and refreshed the page. The session was STILL VALID.

This meant that the victim's successful OAuth authentication did not invalidate the attacker's existing session. Both the attacker and victim were now authenticated into the exact same account.

I tested this further by accessing authenticated functionality from the attacker's session and confirmed that the session was not revoked after the victim logged in.

Even more interestingly, the victim was still required to verify the email address, but doing so did not invalidate the attacker's existing session either.

At this point, it was clear that this was not just an account-linking issue but a pre-account takeover vulnerability that resulted in persistent and complete account compromise.

## Proof of Concept

The issue can be reproduced using two separate browser sessions:

1. As the attacker, navigate to target.com and register an account using an email address belonging to the victim (e.g. victim@gmail.com). Set an attacker-controlled password.
2. Notice that the application allows account creation and login without requiring email ownership verification.
3. Keep the attacker's browser session logged in.
4. As the victim, open another browser session and attempt to sign in using Google OAuth with the same email address.
5. Observe that the victim is allowed to access the account that was previously registered by the attacker.
6. Switch back to the attacker's original browser session and refresh the page or access an authenticated endpoint.
7. Notice that the attacker's session is STILL VALID. The attacker can continue accessing the same account and its authenticated functionalities.
8. Even after the victim completes email verification, the attacker's existing session remains active.
9. Now it is just a waiting game for attacker. When ever the attacker wants, for example, if victim purchases a subscription, attacker could just change victim email to attacker controlled email and lock victim out of his own account completely. This is because the email changing feature did not impose proper verification like confirming the change via verification codes or link sent to the victim inbox.

## Impact

An attacker can pre-register accounts using email addresses belonging to legitimate users and retain persistent access even after those users authenticate through Google OAuth.

This creates the potential for:

- **Full Account Takeover:** The attacker retains authenticated access to an account even after the legitimate owner successfully signs in.
- **Privacy Violations:** The attacker can access information available through the victim's authenticated account, including messages, account settings, billing and other private information.
- **Account Manipulation:** Since the attacker originally registered the account and knows the password they configured, they can perform sensitive account changes, including changing the password and associated email address.
- **Complete Account Lockout:** An attacker can change the account's email address to an attacker-controlled address and change its password, locking the legitimate owner out entirely. Imagine a scenario where the victim has purchased a subscription or accumulated valuable account data. The attacker can simply take over the account at any point and deny the legitimate owner access to it.
- **Stealthy Persistence:** The victim can successfully authenticate and use the account without necessarily realizing that the attacker still has an active session. This makes the issue particularly concerning because the attacker does not need to maintain continuous interaction with the victim.
- **Scalable Exploitation:** An attacker could pre-register accounts using a collection of email addresses obtained from publicly available or leaked sources and simply wait for legitimate users to activate those accounts through OAuth.

The most concerning aspect is that the victim's successful authentication does not resolve the underlying issue. The attacker can simply remain logged in and choose when to abuse the account.

## Timeline

Vulnerability discovered: December 5, 2026
Vulnerability reported: December 5, 2026  
Vulnerability fixed: December 8, 2026
Writeup published: December 14, 2026

## Remediation

1. Require users to verify ownership of their email addresses before allowing accounts to be treated as fully registered.
2. Implement secure account-linking logic for OAuth authentication. Do not blindly associate OAuth identities with existing accounts based solely on matching email addresses.
3. Ensure that email ownership and OAuth identity verification are properly validated before linking accounts.
4. Invalidate existing sessions or require appropriate account-recovery procedures when resolving an account ownership conflict.
5. Notify users when a new OAuth identity is linked to their account and provide a mechanism to review and revoke linked authentication methods.
6. Additionally, impose proper verification to sensitive changes like email address change via verification codes or links sent to inbox of account owner.

## Lessons / Takeaways

This finding taught me to look beyond the usual authentication flow and consider what happens when multiple authentication mechanisms interact with each other.

A registration flow might appear perfectly normal when tested in isolation, and OAuth login might work as expected too. However, combining the two can expose unexpected account ownership and session management issues.

It also reinforced the importance of testing scenarios involving multiple users and simultaneous sessions. Sometimes, the most interesting vulnerabilities are not about bypassing authentication entirely but about how an application handles account ownership and trust.
