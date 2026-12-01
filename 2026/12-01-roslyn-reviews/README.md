# API Review 12/01/2026

## Add safe modifier support to DeclarationModifiers

**Approved** | [#roslyn/86359](https://github.com/dotnet/roslyn/issues/86359#issuecomment-7319853608)

### API Review

* Do we need to have Safe and Unsafe be mutually exclusive?
    * No prior art for Abstract/Virtual/Closed/Override

**Conclusion**: Approved
## Add structural `ShebangDirectiveTriviaSyntax.Content` construction APIs

**Approved** | [#roslyn/86606](https://github.com/dotnet/roslyn/issues/86606#issuecomment-7320458979)

### API Review

* Should we deprecate the old methods?
    * Yes, let's obsolete with a warning.

**Conclusion**: Approved, we will obsolete the old methods with a warning
