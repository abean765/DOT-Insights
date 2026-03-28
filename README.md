# Research Artifact Registry

This repository serves as a **public, timestamped registry of cryptographic hashes** for a set of private research documents.

## Purpose

The primary purpose of this repository is to establish **verifiable proof of existence and authorship** of certain documents at specific points in time, without disclosing their contents.

Each hash represents a unique fingerprint of a corresponding document. Any modification to a document would result in a different hash, making the original version detectable and verifiable.

## Method

* Documents are hashed using **SHA-512**
* Only the resulting hashes are published
* The original documents remain private

At any point in the future, the author can demonstrate that a document corresponds to a specific hash by recomputing the hash and matching it against the values stored in this repository.

## Integrity

This repository is public to ensure:

* independent timestamping
* transparency of the recorded hashes
* immutability through version control history

## Scope

The hashes contained here may correspond to:

* conceptual frameworks
* system architectures
* technical designs
* research notes

No further details are disclosed at this stage.

## Verification

To verify a document against a published hash:

```bash
sha512sum your_document.pdf
```

Compare the output with the corresponding hash stored in this repository.

## Notes

* This repository does **not** contain the original documents.
* The absence of descriptive filenames or metadata is intentional.
* The hashes alone are sufficient for later verification.

## Disclaimer

The presence of a hash in this repository does not imply publication of the underlying work. It only establishes a **cryptographic commitment to the existence of specific content at a given time**.

---

**Author:** Private
**Status:** Ongoing
