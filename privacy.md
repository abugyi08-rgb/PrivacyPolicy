# PokeAuto Privacy Policy

**Effective Date: December 18, 2026**

## 1. Introduction

PokeAuto is an independently developed Twitch Extension and Windows companion application that allows viewers to interact with live Pokémon party information during a broadcaster's stream.

## 2. Information Processed

PokeAuto processes gameplay information provided through Pokélink, including:

- Pokémon names and nicknames
- Species and regional forms
- Levels and health points
- Types, abilities, and natures
- Held items
- Individual values (IVs) and effort values (EVs)
- Calculated statistics
- Moves and power points (PP)
- Party positions and overlay configuration

PokeAuto also processes Twitch account identifiers, temporary pairing codes, application session information, and gameplay update timestamps to provide account authorization and synchronization.

The broadcaster's Pokélink username is stored in the local companion application's settings.

## 3. How Information Is Used

Information is processed to:

- Connect broadcasters to their Twitch accounts.
- Authenticate the PokeAuto companion application.
- Synchronize Pokémon party information.
- Display interactive Pokémon statistics to viewers.
- Maintain overlay configuration.
- Prevent unauthorized access and abuse.

PokeAuto does not require broadcasters to enter their Twitch password directly into the companion application. Twitch authorization is handled through Twitch's authorization services.

## 4. Public Gameplay Information

Gameplay information and overlay configurations are transmitted to the PokeAuto backend and made available to viewers.

This information is publicly accessible through the PokeAuto backend using the broadcaster's Twitch channel ID, including outside the Twitch extension.

Broadcasters should avoid including sensitive personal information in Pokémon nicknames or other gameplay information.

## 5. Data Storage and Security

PokeAuto uses Cloudflare services to operate its backend and store information required for authentication and gameplay synchronization.

The Windows companion application stores its PokeAuto session token locally using Windows Data Protection API (DPAPI) encryption.

Backend pairing codes and application session tokens are stored as cryptographic hashes. Temporary pairing codes expire after 10 minutes, and application sessions expire after 30 days unless revoked earlier.

PokeAuto uses HTTPS for communication with its backend and implements authentication, input validation, and rate limiting to help protect its services.

No method of electronic storage or transmission can guarantee absolute security.

## 6. Data Retention

Gameplay information, overlay configurations, and authentication records may remain stored after a broadcaster stops using PokeAuto.

Stopping the companion application or disconnecting a Twitch account does not automatically delete previously stored gameplay information.

Users may contact PokeAuto Support to request deletion of information associated with their account.

## 7. Third Party Services

PokeAuto works with Twitch, Pokélink, and Cloudflare. These services operate independently and may process information according to their own privacy policies.

Twitch Privacy Policy:
https://www.twitch.tv/p/en/legal/privacy-notice/

Cloudflare Privacy Policy:
https://www.cloudflare.com/privacypolicy/

PokeAuto is not officially affiliated with Twitch, Pokélink, Cloudflare, Nintendo, Game Freak, or The Pokémon Company.

## 8. User Controls

Viewers can stop interacting with PokeAuto at any time.

Broadcasters can:

- Stop sharing new gameplay updates by closing the companion application.
- Disable the Twitch extension.
- Revoke their PokeAuto application session by selecting Disconnect Twitch.
- Request deletion of stored information by contacting PokeAuto Support.

Disabling the Twitch extension alone does not necessarily stop the companion application from transmitting gameplay updates.

## 9. Changes to This Policy

This Privacy Policy may be updated as PokeAuto develops or introduces additional features. Changes will be reflected on this page.

## 10. Contact Information

For privacy questions, concerns, or requests regarding your information, please contact:

**PokeAuto Support**

abugyi08@gmail.com
