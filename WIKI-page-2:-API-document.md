
<html>
<body>
<!--StartFragment--><h1 data-pm-slice="0 0 []">StealOR Backend API Documentation</h1><h2>1. General Conventions</h2><ul><li><p><strong>Base URL:</strong> <code>http://localhost:5000</code> (override via the <code>PORT</code> environment variable).</p></li><li><p><strong>Content Type:</strong> Send <code>Content-Type: application/json</code> for requests with a JSON body.</p></li><li><p><strong>Standard Success Format:</strong> <code>{ "success": true, "data": {} }</code> (some endpoints also include <code>message</code> or pagination/status metadata).</p></li><li><p><strong>Standard Error Format:</strong> <code>{ "success": false, "error": "Error description" }</code> (messages may be in Thai).</p></li><li><p><strong>Identifier Formats:</strong></p><ul><li><p><code>id</code>, <code>torId</code>, <code>commentId</code>: MongoDB ObjectIds.</p></li><li><p><code>projectId</code> (Marketplace &amp; Gov Documents): External government <code>project_id</code>.</p></li><li><p><code>torId</code> (Matching detail route): MongoDB ObjectId for both <code>government</code> and <code>internal</code> sources.</p></li><li><p><code>userId</code>: Varies by legacy endpoint; Identity Verification requires a MongoDB user ID.</p></li></ul></li></ul><h2>2. Authentication &amp; Access Control</h2><p>Trusted servers authenticate requests using <code>TOR_PROXY_SECRET</code> alongside user email headers.</p>
Auth Scheme | Required Headers | Scope
-- | -- | --
Profile Proxy | x-profile-proxy-secret, x-profile-email | Users, profiles, matching, contractor dashboard, notifications
TOR Owner Proxy | x-tor-proxy-secret, x-owner-email | Private TOR management (ownerId derived from x-owner-email)
Admin Proxy | x-internal-secret, x-admin-email | Admin dashboard, user management, TOR review
Legacy / Public | None (uses userId or adminId in payload/query) | Bookmarks, comments, identity verification, marketplace, gov docs

<blockquote><p><strong>Global Error Handler Warning:</strong> Document services may return additional service-specific status codes. <code>server.js</code> currently lacks a global JSON error handler, meaning file upload errors and unhandled framework errors may return non-JSON formats.</p></blockquote><!--EndFragment-->
</body>
</html>