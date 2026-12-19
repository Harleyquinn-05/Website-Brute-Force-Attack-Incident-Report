# Brute-Force Attack Remediation

## Selected Control: Limit Failed Login Attempts

Configure the administrative authentication system to temporarily lock an account after a defined threshold of consecutive unsuccessful login attempts (for example, five failures), with a defined lockout duration.

## Why This Helps
A failed-login threshold restricts how many password guesses can be made in a short period. It therefore makes brute-force password guessing less effective and can help prevent repeated attempts against administrative accounts.

## Implementation Notes
- Apply the policy to administrative accounts.
- Set a reasonable threshold and lockout duration.
- Ensure the policy does not unnecessarily prevent legitimate users from recovering access.

The selected remediation for this activity is limiting login attempts. Replacing default credentials is also important, but is not the primary control documented here.
