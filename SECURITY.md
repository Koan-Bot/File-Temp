# Security Policy

## Reporting a Vulnerability

File::Temp is a dual-life Perl module (shipped with perl core and available on CPAN).

**For security issues affecting the perl core**, please follow the
[perlsec](https://perldoc.perl.org/perlsec) reporting guidelines:
email `perl-security@perl.org` with details. See
[perl5-security-policy](https://perldoc.perl.org/perl5-security-policy)
for the full disclosure policy.

**For issues specific to the CPAN distribution** (not affecting the perl core
version), you can:

1. Use [GitHub's private vulnerability reporting](https://github.com/Perl-Toolchain-Gang/File-Temp/security/advisories/new)
   to create a private security advisory.
2. Email the current maintainer(s) directly (see the distribution metadata on
   [MetaCPAN](https://metacpan.org/dist/File-Temp)).

Please include:

- A description of the vulnerability
- Steps to reproduce or a proof of concept
- The versions affected (if known)

## Supported Versions

Security fixes are applied to the latest CPAN release. Older versions
are not separately maintained — the fix will be available by upgrading.

## Scope

File::Temp's primary security concern is the safe creation of temporary
files and directories. The module provides multiple safety levels
(STANDARD, MEDIUM, HIGH) to guard against symlink attacks and race
conditions. See the `safe_level` documentation in the module for details.
