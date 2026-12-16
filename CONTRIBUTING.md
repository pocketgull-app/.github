# Contributing to PocketGull

Thank you for contributing to PocketGull clinical decision support, salutogenic research commons, and open-source clinical typography.

## Mandatory Contribution Standards

1. **Developer Certificate of Origin (OpenSSF DCO)**:
   - Every commit MUST carry a valid `Signed-off-by:` trailer (`git commit -s`).
   - Institutional commits issued by project maintainers use `The PocketGull Project Authors <leads@pocketgull.app>`.
2. **Conventional Commits (`<= 72` chars)**:
   - Format commit headers as `<type>(<scope>): <lowercase imperative summary>` with no trailing period and at most `72` characters.
3. **Zero-ePHI, Host-Path & Register Hygiene**:
   - Never commit real patient identifiers (45 CFR §164.514(b) 18 Safe Harbor identifiers), API keys, hardcoded workstation paths, or informal backstage vocabulary.
   - Run `npm run register:guard` and `npm run hygiene:audit` (where present) prior to opening a pull request.
4. **Staged Change Oversight with Proportionate Escalation (`scope`)**:
   - Size pull requests to human comprehension (`<= 150` LOC per atomic commit on clinical, FHIR R4, HIPAA, security, or OpenType binary surfaces) and attach a 4-line **Oversight Record** (`SCOPE Tier & Loop Cap`, `Decisions & Surface`, `Established Assurance`, and `Seam to Challenge`).
