# Identifier claim audit

An offline static audit of documented rrid-identifier claims against Python source calls. It does not execute the inspected code.

```
rrid-validation-claim-audit
```

## Usage

```
python3 -m rrid_validation_claim_audit --version
python3 -m rrid_validation_claim_audit audit . --json
rrid-validation-claim-audit audit . --fail-on medium --ignore examples
```

The audit reads root README and Markdown files under docs, excluding fenced code. It compares claims to calls in production and test Python files, excluding symlinks and fixture, documentation and example directories. Findings are HIGH for missing production evidence, MEDIUM for test-only evidence, and HIGH for a negative claim contradicted by production evidence. Exit status is 0 for PASS or findings below the threshold, 2 for findings at or above it, and 1 for usage or I/O errors.

```
documented-rrid-validation-claim-false
documented-no-rrid-validation-claim-false
```

## Matched phrases

```
validate rrid
validates rrid
validating rrid
rrid validation
rrid validations
rrid validator
rrid validation check
rrid check
check rrid
verify rrid
rrid verification
rrid is valid
rrid is invalid
valid rrid
invalid rrid
rrid validity
rrid format validation
validate rrid format
rrid length validation
rrid character validation
is valid rrid
is rrid valid
rrid validation library
rrid validation function
rrid validation tool
checks rrid
checking rrid
verifies rrid
verifying rrid
validate rrid id
validates rrid id
validating rrid id
rrid id validation
rrid id validations
rrid id validator
rrid id validation check
rrid id check
check rrid id
verify rrid id
rrid id verification
rrid id is valid
rrid id is invalid
valid rrid id
invalid rrid id
rrid id validity
rrid id format validation
validate rrid id format
is valid rrid id
is rrid id valid
rrid id validation library
no rrid validation
does not validate rrid
no rrid validator
no rrid validation check
does not support rrid validation
without rrid validation
rrid validation not supported
rrid validation not available
cannot validate rrid
cannot check rrid
does not check rrid
no rrid check
does not verify rrid
no rrid verification
rrid validation not implemented
does not validate rrid format
no rrid id validation
does not validate rrid id
no rrid id validator
rrid id validation not supported
cannot validate rrid id
does not verify rrid id
no rrid id verification
rrid id validation not implemented
```

```
rrid
rrid id
scicrunch.org
rrid:
identifier
suffix
authority
accession
```

## Phrase hazards

```
validate rrid
```

The bare phrase above can describe a manual runbook step.

```
rrid validation
```

The bare phrase above can describe a roadmap feature.

```
rrid validator
```

The bare phrase above can describe a hosted web page.

```
rrid check
```

The bare phrase above can describe a field-presence lint rule.

```
check rrid
```

The bare phrase above can describe a manual runbook step.

```
verify rrid
```

The bare phrase above can describe a visual account confirmation.

```
rrid validation check
```

The bare phrase above can describe a field-presence check.

```
valid rrid
```

The bare phrase above can appear as example output.

```
rrid is valid
```

The bare phrase above can appear as example error text.

```
rrid is invalid
```

The bare phrase above can name a configuration flag or column.

```
rrid validity
```

The bare phrase above can describe a format without code.

```
rrid format validation
```

The bare phrase above can describe a shape-only check.

```
validate rrid format
```

The bare phrase above can name a specification section.

```
validate rrid id
```

The bare phrase above can describe a manual runbook step.

```
rrid id validation
```

The bare phrase above can describe a manual runbook step.

```
check rrid id
```

The bare phrase above can describe a manual runbook step.

```
verify rrid id
```

The bare phrase above can name a specification section.

```
rrid id check
```

The bare phrase above can name a reference-data checklist item.

```
rrid id validation check
```

The bare phrase above can describe a result from an external platform.

```
rrid id validator
```

The bare phrase above alone names a string without judging it.

```
rrid
```

The bare phrase above alone does not claim a judgement.

```
rrid id
```

The bare phrase above alone does not claim a judgement.

```
scicrunch.org
```

The bare phrase above alone does not claim a judgement.

```
rrid:
```

The bare phrase above alone does not claim a judgement.

```
identifier
```

The bare phrase above alone does not claim a judgement.

```
suffix
```

The bare phrase above alone does not claim a judgement.

```
authority
```

The bare phrase above alone does not claim a judgement.

```
accession
```

The bare phrase above alone does not claim a judgement.

## Limitations

A conversion call builds a resolver address and never judges a string.

A network fetch asks a service for a record and never judges a string.

A direct pattern match is a shape check, not a library judgement.

A Handle call judges a wider namespace and is not recognised.

A DOI call judges a digital object identifier string and is not recognised.

An arXiv call judges a preprint identifier string and is not recognised.

A PMID call judges a bare integer string and is not recognised.

A VIAF call judges a virtual authority file identifier string and is not recognised.

The validators package does not provide the relevant route.

The stdnum package does not provide the relevant route.

Strings, comments, imports and bare references do not establish a call.

Syntax errors prevent source evidence.

Calls split across modules do not combine into evidence.

A subprocess invocation does not count.

Roadmap, changelog and TODO prose can produce claims without implemented code.

The library does not establish registration of any string.

There is no check digit, so any suffix of allowed characters passes the shape check.

A prefixed form is accepted: RRID:AB_1234567 is accepted.

A bare form is accepted: AB_1234567 is accepted.

A lowercase authority is accepted: ab_1234567 is accepted.

A lowercase prefix is accepted: rrid:ab_1234567 is accepted.

A mixed-case prefix is accepted: Rrid:AB_1234567 is accepted.

The authority list has 25 codes and may not be complete.

MMRRC alone is not an authority code: RRID:MMRRC_036544 is rejected.

Authority codes concatenate: RRID:ABAB_1234567 is accepted.

A suffix with letters is accepted: RRID:AB_1234567x is accepted.

A double underscore is accepted: RRID:AB__1234567 is accepted.

A suffix with an extra underscore group is accepted: RRID:AB_1234567_8 is accepted.

A mouse-strain form is accepted: RRID:IMSR_JAX_1234567 is accepted.

A worm-strain form is accepted: RRID:WB-STRAIN_1234567 is accepted.

A trailing space fails the shape check.

A trailing newline passes the shape check.

A trailing tab fails the shape check.

A trailing carriage return plus newline fails the shape check.

A double trailing newline fails the shape check.

A trailing vertical tab fails the shape check.

A leading space fails the shape check.

A space after the colon fails the shape check.

A resolver address is rejected: https://scicrunch.org/resolver/RRID:AB_1234567 is rejected.

An empty string fails the shape check.

A single-character slip in the suffix still passes the shape check.

A conversion call never judges: to_url returns an address for garbage.

A normalizing call never judges: normalize_pid returns garbage unchanged.

An empty suffix fails: RRID:AB_ is rejected.

An unknown authority fails: RRID:XX_1234567 is rejected.

A hyphen separator fails: RRID:AB-1234567 is rejected.

A dot separator fails: RRID:AB.1234567 is rejected.

A trailing slash fails: RRID:AB_1234567/ is rejected.

A trailing dot-number fails: RRID:AB_1234567.1 is rejected.

Non-string input raises an error instead of judging.

A detection call on a bare identifier returns rrid.

A detection call on a resolver address returns url only.

A normalizing call returns its input unchanged instead of judging it.

The dollar anchor matches before a trailing newline, so a trailing newline passes the shape check.

The library ships no normalize_rrid helper.

A registry lookup asks a service whether a resource exists and never judges a string.

## Differentiation

This audit does not cover:

- fetching a RRID record over the network (the record-lookup family).
- reading a RRID out of text or a document (the extraction family).
- checking whether a string is a well-formed digital object identifier string (the doi family).
- checking whether a string is a well-formed handle-system string (the handle family).
- checking whether a string is a well-formed uniform resource name (the urn family).
- checking whether a string is a well-formed archival resource key (the ark family).
- checking whether a string is a well-formed research activity identifier string (the raid family — a RAiD is issued as a DOI through DataCite and is format-identical to a DOI, so judging one says nothing about an RRID).
- checking whether a string is a well-formed preprint identifier string (the arxiv family).
- checking whether a string is a well-formed bare decimal integer string (the pmid family).
- checking whether a string is a well-formed PubMed Central ID string (the pmcid family).
- checking whether a string is a well-formed researcher identifier string (the orcid family).
- checking whether a serial number passes the ISSN check digit (the issn family).
- checking whether a book number passes the ISBN-10 / ISBN-13 check digit (the isbn family).
- checking whether a URL is well-formed (the url family).
- checking whether a string is a well-formed ror string (the ror family).
- checking whether a string is a well-formed virtual authority file identifier string (the viaf family).
- checking whether a string is a well-formed wikidata identifier string (the wikidata family).
- checking whether a string is a well-formed integrated authority file identifier string (the gnd family).
- checking whether a string is a well-formed software-heritage string (the swh family).
- checking whether a string is a well-formed openalex identifier string (the openalex family).
- checking whether a string is a well-formed name identifier string (the isni family).
- checking whether a library identifier string is well-formed (the isil family).
- checking whether a string is a well-formed text-content string (the istc family).
- checking whether a string is a well-formed science-resource string (the cstr family).
- checking whether a string is a well-formed hal identifier string (the hal family).
- checking whether a barcode number string is well-formed (the ean family).
- checking whether a barcode number string is well-formed (the gtin family).
- checking whether a card number is well-formed (the credit-card family).
- checking whether an email address is well-formed (the email family).
- checking whether a phone number is well-formed (the phone family).
- checking whether a universally unique identifier string is well-formed (the uuid family).
- checking whether a string is a well-formed six-letter classification string (the cfi family).
- checking whether a creditor-reference string is well-formed (the creditor-reference family).
- reading a classification string out of a document (the classification-code-extraction family).
- looking a string up by its classification code (the classification-code-lookup family).
- assigning a new classification code to a string (the classification-code-assignment family).
- ; checking whether input is checked at all (the generic validation family).
- checking whether a bank account number passes the IBAN check digit (the IBAN-validation family).
- checking whether a version string is a well-formed semantic version (the semver-validation family).
- checking whether a hardware address string is well-formed (the MAC-address-validation family).
- checking whether a business identifier code string is well-formed (the BIC-validation family).
- checking whether a cron-expression string is well-formed (the cron-expression-validation family).
- turning a cron-expression string into a human-readable sentence (the cron-expression-description family).
- checking whether anything runs on a schedule (the scheduled-execution family).
- checking whether a date string is well-formed (the date-validation family).
- checking whether a call times out (the timeout family).
- checking whether a payment is processed (the payment-processing family).
- reading a card number out of a document (the credit-card-extraction family).
- checking whether a user is authenticated (the auth family).
- hashing a password (the password-hashing family).
- generating a password (the password-generation family).
- encrypting a PDF (the PDF-encryption family).
- sending an email (the email-sending family).
- sending a text message (the SMS-sending family).
- reading data out of a document (the document-extraction family).
- scanning a barcode (the barcode-scanning family).
- checking whether a password is strong (the password-strength family).
- checking whether a document matches a JSON Schema (the JSON-Schema-validation family).
- checking whether a domain name is well-formed (the domain-validation family).
- checking whether an IP address is well-formed (the IP-validation family).
- parsing JSON (the JSON-parsing family).
- matching a regular expression (the regex family).
- parsing a URL (the URL-parsing family).
- fetching a URL (the URL-fetching family).
- resolving a domain name (the DNS family).
- generating a barcode (the barcode-generation family).
- reading an account number out of a document (the account-extraction family).
- reading a vehicle identification number out of a document (the VIN-extraction family).
- decoding a vehicle identification number (the VIN-decoding family).
- looking up a vehicle identification number's history (the VIN-history-lookup family).
- checking whether a hex color string is well-formed (the hex-color-validation family).
- checking whether a chemical registry number string is well-formed (the CASRN-validation family).
- checking whether a stock-exchange identifier string is well-formed (the SEDOL-validation family).
- checking whether a securities identifier string is well-formed (the ISIN-validation family).
- looking up a securities identifier's record (the ISIN-record-query family).
- reading a securities identifier out of a document (the ISIN-extraction family).
- checking whether a security identifier string is well-formed (the CUSIP-validation family — a CUSIP is a 9-character security identifier with a mod-10 check digit, and judging one says nothing about an RRID).
- checking whether a device identifier string is well-formed (the IMEI-validation family).
- checking whether a mobile equipment identifier string is well-formed (the MEID-validation family).
- checking whether a legacy mobile equipment identifier string is well-formed (the ESN-validation family).
- checking whether a music number string is well-formed (the ISMN-validation family).
- checking whether an audiovisual number string is well-formed (the ISAN-validation family).
- checking whether a release identifier string is well-formed (the GRid-validation family).
- checking whether a serial number string is well-formed (the generic-serial-number family).
- checking whether a financial instrument identifier string is well-formed (the FIGI-validation family).
- looking up a financial instrument identifier's record (the FIGI-record-query family).
- reading a financial instrument identifier out of a document (the FIGI-extraction family).
- checking whether a recording code string is well-formed (the ISRC-validation family).
- checking whether an Ethereum address string is well-formed (the Ethereum-address-validation family).
- checking whether a Binance Smart Chain address string is well-formed (the Binance-Smart-Chain-address-validation family).
- checking whether a Tron address string is well-formed (the Tron-address-validation family).
- checking whether a Litecoin address string is well-formed (the Litecoin-address-validation family).
- checking whether a Dogecoin address string is well-formed (the Dogecoin-address-validation family).
- checking whether a bitcoin address string is well-formed (the bitcoin-address-validation family).
- checking whether a transaction hash string is well-formed (the transaction-hash-validation family).
- checking whether a private key string is well-formed (the private-key- validation family).
- looking up a balance or transactions on a block explorer (the block-explorer family).
- generating an address (the address-generation family).
- reading an address out of a document (the address-extraction family).
- confirming receipt of a payment (the payment-receipt family).
- reading a spreadsheet (the spreadsheet-reading family).
- generating a spreadsheet (the spreadsheet-generation family).
- reading a Word document (the Word-reading family).
- generating a Word document (the Word-generation family).
- reading a presentation (the presentation-reading family).
- generating a presentation (the presentation-generation family).
- extracting text from a PDF (the PDF-extraction family).
- generating a PDF (the PDF-generation family).
- merging PDFs (the PDF-merging family).
- splitting a PDF (the PDF-splitting family).
- rotating a PDF (the PDF-rotation family).
- filling a PDF form (the PDF-form-filling family).
- watermarking a PDF (the PDF-watermarking family).
- redacting a PDF (the PDF-redaction family).
- compressing a PDF (the PDF-compression family).
- annotating a PDF (the PDF-annotation family).
- checking whether a container number string is well-formed (the container-number-validation family).
- checking whether a ship number string is well-formed (the IMO-validation family).
- checking whether a subscriber identity string is well-formed (the IMSI-validation family).
- checking whether a tax identifier string is well-formed (the VATIN-validation family).
- checking whether a structured creditor reference string is well-formed (the creditor-reference-validation family).
- checking whether a classification string is well-formed (the classification-validation family).
- checking whether a six-character classification string is well-formed (the CFI-validation family).
