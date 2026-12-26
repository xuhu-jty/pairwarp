# PairWarp security

## Before sharing a computer

Use an official build and verify its checksum against the matching release. Read its release notes for platform-specific limits. The Windows 2.3.3 portable release uses an Ed25519 signing key with public key `95b86385191f2a643ac87873f1d1490a7b83a3b46cb79a511ed3ca465838794a`. Verify release-manifest.json.sig (hex) against the original manifest bytes, then check the ZIP digest. The Windows preview uses a separate key and feed. A valid feed signature verifies the release through PairWarp’s update key. It does not establish Windows Authenticode publisher identity.

Only share a code, watch link or operator invitation with the intended recipient. A watch link grants visibility. An operator link can grant control. An existing grant can allow reconnection until revoked or expired. Check the identity shown on the host and disconnect if you do not recognize the session.

Close sensitive applications first. Privacy filters are a precaution and may miss content in custom applications, overlays or web pages. Video can use WebRTC, a relay or a compatibility path. Information sent to an AI service may include selected text, window images and action results. Only connect an AI provider you trust.

## Stop access

Use Pause or Disconnect on the host. On Windows builds that show the emergency shortcut, use Ctrl+Alt+Esc if a session must stop immediately. Verify that the session has ended. Do not rely on mouse movement to stop assistance.

Revoke timed device grants separately. In supported versions of the web controller, open **Account → AI Setup** to sign out AI clients and end AI-started sessions. Revoke separately created API keys as needed. Check the activity log. Email codes, login tokens and session links are private.

## Report a problem

Report security issues privately to security@pairwarp.com or support@pairwarp.com. Include the version, platform, impact, and steps using test data. Remove pairing codes, keys, personal data and private screenshots before sending. Keep undisclosed issues out of public tickets.
