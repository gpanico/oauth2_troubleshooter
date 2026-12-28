# Agent guidance

- This is a small PHP OAuth 2.0 troubleshooting utility; `README.md` describes a PHP built-in server/container workflow and `dev.inc` holds configuration.
- Treat OAuth client secrets, tokens, and callback URLs as sensitive. Never print or commit real credentials; use placeholders in examples.
- Keep changes compatible with the existing PHP scripts and Dockerfile. Do not add dependencies or alter OAuth redirect behavior without an explicit request.
- No test suite or dependency manifest is present at the repository root. For PHP changes, run `php -l` on each changed PHP file when PHP is available; do not deploy to ECS.
