Our goal is for this application to eventually serve physical therapists (PT), student researchers, and patients alike. Our security practices are layed out as follows.

# Data Collection
The MWSA collects the following information from each actors within our system:

| Actor | Datum | Rationale |
| ----  | ---- | ----------- |
| System | api key | This is used to permit access to an API deployment |
| User  | First and last name | This is used to help admin users (main PTs) distinguish between members of their team. |
| User  | email | This is used as a secondary user identifier outside of their universally unique identifier (UUID), and is used in conjunction with time-based one-time-passwords (TOTPs) to confirm a users identity. |
| User | password | This is the primary way a user confirms their identity and ability to access the web application. See password requirements for more information |
| User | 3rd-party identity | (TODO) This app will eventually support SSO and SAML 2.0, and as such will need to store identification information supplied by each provider. |
| User | role | This is used to determine what resources a user has access to and which parts of the application they can use |
| User | one time password | This is used to confirm (soft) destructive actions, and is stored in Vault. Secrets are generated use SHA1 and stored as Base32 strings. |
| User | session information | This is used to determine when to re-prompt for user authentication and includes only relational session and refresh token data |

# Password Requirements
As per NIST[^1], all passwords have the following requirements:
- must be atleast 8 characters in length
- must not be a common word -> currently supports the 3000 most popular english words
- must not be a service identifier (eg mobilityscooterwebapp)
- must not contain sequential patterns (eg aaa, 1234, current minimum sequence length is 3 to be denied to include double ss)
- must not contain the username (email in the case of our app)

All passwords and API keys are encrypted and salted with pgcrypto[^2].

# Row Level Security
All tables that are accessed by the `User` have Row Level Security (RLS)[^3] enabled by default and is enforced using the `user_id` foreign key. No patient data is present at this time, but for further use `Users` will only be allowed to access patients assigned to them via their `Unit`, of which they must be invited to by a main PT. Authenticated users assume the postgres role `authenticated_user`, and anonymous users assume the `anonymous_user` role via middleware in the Backend API, which is restricted to only have access to certain parts of the `auth` schema. Deletion is disabled for both roles, and can only be simulated by setting the `deleted_at` field on a row.

# Rate Limiting
Each route has a redis-backed ratelimiter that employs a combination of ip addresses, UUIDs and `User` emails to achieve functional ratelimting. 

[^1]: https://pages.nist.gov/800-63-3/sp800-63b.html#sec5
[^2]: https://www.postgresql.org/docs/current/pgcrypto.html
[^3]: https://www.postgresql.org/docs/current/ddl-rowsecurity.html