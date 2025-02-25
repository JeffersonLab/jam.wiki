# Overview
The operations directives for each facility requires operators to consult the JLab Authorization Manager (JAM) app at the beginning of each shift. 
 Further, changes made to authorization during an operations period are expected to be communicated to operations staff directly.  However, for defense in depth, additional automated notification mechanisms are in place.  When various events occur in the app logbook entries and emails are used to notify users.  This page summarizes how this works for the four roles: Authorization Watchers, Verification Teams, Facility Managers, and Admins.

# Logbook Entries
An elog entry is created whenever a new Authorization is posted.  The ways in which this can happen include:
 - An authorizer (generally a Facility Director or designated deputy/backup) posts a new authorization
 - A new authorization is automatically posted with reduced permissions
     - due to an authorizer's operation permission expiration
     - due to a verifier's explicit control verification downgrade
     - due to a verifier's control verification expiration

An authorization has an elog entry automatically generated upon being posted.  The log entry includes a screenshot of the authorization.  The logbook the entry is associated with is determined based on the Facility (configurable).

# Email

**Whom is notified when authorizer posts a new authorization?**

|                                    | Watcher | Verifier | Manager   | Admin |  
|------------------------------------|---------|----------|-----------|-------|
| Authorizer posts new authorization | X       |          |           |       |


**Whom is notified when an automated authorization permission reduction is posted?**
  
|                                                                | Watcher | Verifier | Manager   | Admin |         
|----------------------------------------------------------------|---------|----------|-----------|-------|                    
| Operation authorization expired                                | X       |          | X         | X     |
| Operation authorization revoked due to verification downgrade  | X       |          | X         | X     |
| Operation authorization revoked due to verification expiration | X       | X        | X         | X     |
| Operation authorization revoked due to component downgrade     | X       | X        | X         | X     |

**Whom is notified of an upcoming authorization permission reduction due to expiration?**
|                                                                            | Watcher | Verifier | Manager   | Admin |         
|----------------------------------------------------------------------------|---------|----------|-----------|-------|                    
| Upcoming operation authorization expiration                                |         |          | X         | X     |
| Upcoming operation authorization revocation due to verification expiration |         | X        | X         | X     |

- **Note A**: Watchers and Manager notifications are limited to their associated Facility and Watchers are further limited to associated Operations Type
- **Note B**: Verifier notifications are limited to their associated verifications
- **Note C**: Downgrades, expirations, and upcoming expirations of verifications that do not reduce the current authorization do NOT generate an email.
- **Note D**: Upcoming Expiration Notifications are only sent once: 1 week from the expiration date (at midnight of the 7th preceding day). Notably, users are NOT spammed every night with a reminder.
- **Note E**: Expiration is handled lazily: an expiration check is performed on every request to the app Authorization page.  This guarantees that the correct status is returned in the response, but it is non-optimal performance wise as the check is frequently executed.  A more performant, yet more complicated (read: buggy) approach requires starting and managing timers for each and every item that can expire.  Alternatively if we could fix the time of day of all items that expire to be the same this could be optimized to a single fixed scheduled timer (but I don't think we can restrict time of day of expirations).  The midnight scheduled expiration email check is related, but insufficient for replacing the per-request expiration check given arbitrary expiration time-of-day.

## Authorization Watchers
Generally watchers are the facility operators, which may differ by facility and operations type (RF vs BEAM).

Watchers receive an email when authorization changes or are about to change (expire) including:
- When any operations authorization is posted, which includes:
  * When an authorizer saves a new facility operations authorization
  * When any operations authorization expires
  * When any operations authorization is revoked due to a credited control verification explicit downgrade
  * When any operations authorization is revoked due to a credited control verification expiration
  * When any operations authorization is revoked due to a credited control component readiness signoff downgrade
- When any operations authorization is about to expire (1 week in advance), and includes:
  * Authorizer facility operations authorization expiration is upcoming
  * Verifier control verification expiration is upcoming (this isn't included at the moment, see Note C)

**Note A**: Hard coded for mccops right now, will be configurable going forward to allow any specified JLab user (or group account like mccops) to be assigned based on Facility and Operations Type.

**Note B**: to avoid a flurry of emails the check sends a single email if possible which includes a list of all the notifications.   Check is performed each time someone views the authorization in the web app, plus a scheduled check is run each night (Midnight).

**Note C**: to avoid a ton of emails it's best to AVOID letting control verifications expire.  Historically mccops isn't notified of upcoming control verification expirations explicitly since it's indirectly covered by authorization postings.  At the moment we don't ensure authorization expirations come before verification expirations (https://github.com/JeffersonLab/jam/issues/6).  If we did, then this would be a mute point.  Though to be fair, it'll be difficult to guarantee a verifier doesn't go in an change an expiration such that it expires before an operations authorization expiration.  In that case, we could automatically adjust the operations expiration as well I suppose.

## Verification Teams
Receive an email when verifications they are responsible for are downgraded or about to expire including:
 - When a verification they are responsible for expires
 - When a verification they are responsible for is about to expire (1 week in advance)
 - When a verification they are responsible for is revoked because of an assigned component readiness signoff downgrade
 
**NOTE**: When explicitly downgraded they don't receive an email because presumably they are the ones who explicitly downgraded it (they're the only ones who can make changes, except admin. If admin does it for some reason they'll need to send a more personal email to Verification Team anyways explaining why).

## Admins and Facility Managers
Receive an email when verifications or authorizations are downgraded or about to expire.  This includes:

Reduced Permission Notifications:
 - When any Director operations authorization expires
 - When any control verification is downgraded explicitly
 - When any control verification expires 
 - When any control verification is revoked due to an assigned component readiness signoff downgrade

Upcoming Expiration Notifications:
 - When any verification is about to expire
 - When any operations authorization is about to expire

**Note**: For Facility Managers they only receive emails for their Facility, whereas Admins get notifications for ALL facilities.

**Note**: Upcoming Expiration Notifications are only sent once: 1 week from the expiration date.  Notably, users aren't spammed every night with a reminder.
