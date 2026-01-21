# ⚖️ Parerologi pe legaleza

Parerologi pe legaleza is a project that treats Romanian legislation like software code. It should turn "legalese" into a version-controlled repository where every amendment is a trackable commit, much like [BundesGit](https://github.com/bundestag/gesetze). The new adition is that and every public debate (ro: legi aflate in dezbatere publica) is a live Pull Request (with potential changes to the consolidated law) where users can add comments regarding a specific article of the new law.

# Technical Overview Scafold

- **Source**: Automated sync via the legislatie.just.ro public API.
- **Transactional History**: Each law or decision is an Atomic Commit that simultaneously archives the new text and patches the Consolidated Laws (the "living" versions).
- **Traceability**: Use git blame to identify the specific institution or president (signatory) (ideally all the people that redacted the law) responsible for any line of law.
- **Structure**: Laws are stored as Markdown files with YAML Frontmatter for metadata (Signatories, Official Monitor IDs, Status).

# Civic Interaction

- **Article-by-Article Debate**: Comment on specific articles during the public debate phase.
- **Propose Changes**: Fork the law and submit a PR with improved wording.
- **Impact Tracking**: Filter Git history by author to see the legislative footprint of specific officials.

