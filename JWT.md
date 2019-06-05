# JWT
- Header and payload are base64UrlEncoded and concatenated with the secret
- The information in the header and payload should not contain any secret information
  - This information is visible to anyone
- The JWT is tamper-proof
  - If the payload or header are changed, the JWT will be different upon signing
  - The new JWT will then be rejected by the recipient