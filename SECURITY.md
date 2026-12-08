# Security Policy

## What this software is

biodao.blockchain is a local molecular workspace. You run `server/server.py` on your own machine
and open it in a browser or a headset. There is no hosted service, no account system worth the
name, and no telemetry. Outbound traffic goes only to public scientific databases, through a
read-only proxy with a fixed host allowlist in `server/server.py` (`PROXY_HOSTS`): RCSB PDB,
AlphaFold DB, UniProt, EBI, Open Targets, ChEMBL, PubChem, NCBI E-utilities, Europe PMC, Reactome,
STRING, Human Protein Atlas, gnomAD, ClinicalTrials.gov, openFDA, Pharos/NCATS, KEGG, BindingDB,
Foldseek, BioThings, Ensembl and Guide to Pharmacology. Requests to any other host are refused, and
only `https` GET is forwarded.

That keeps the attack surface small, but it is not zero, and the notes below matter more than the
reassurance above.

## Known hazards you should understand before deploying

These are current, verified properties of the code, not hypotheticals. None of them is a problem on
a laptop you control. All of them are a problem on a shared or public network.

**Listening on the LAN is opt-in.** `server/server.py` and its WebSocket streaming server bind
`127.0.0.1` by default. Passing `--host 0.0.0.0` is how a headset on the same Wi-Fi connects, but
then anyone who can reach port 8000 gets the workspace, so do it only on a network you trust.

**The user store is in-memory only.** `server/auth.py` hashes passwords with scrypt and checks
them with a constant-time comparison, so a correct password is required to sign in. But `USERS_DB`
is a plain module-level dict: it does not survive a restart, and there is no persistent account
storage. Do not treat it as a durable identity system.

**`JWT_SECRET` should still be set explicitly before you deploy.** `server/auth.py` no longer ships
a published fallback key (`dev-secret-change-in-production`); if the variable is unset it generates
a random key per process and prints a warning instead. That closes the "anyone can mint an admin
token" hole, but tokens will not validate across a restart or between worker processes unless
`JWT_SECRET` is set to the same value everywhere. Tokens are HS256.

**Most API routes are unauthenticated.** `server/server.py` requires a bearer token only for the
project, report, paper, agent, workflow, voice, immersive-scene and stream routes; everything else —
structure loading, docking, simulation, file ingestion, the BigQuery panel — is open to whoever can
reach the port. The token-gated routes are not an access boundary either: `POST /api/auth/register`
needs no token, so anyone who can reach the port can create a researcher account and use them. The BigQuery endpoint only runs its two fixed, parametrized presets and rejects
caller-supplied SQL, but the request body still chooses the billing project (`project`: any project
the server's Google Cloud credentials can bill) and the byte limit (`maxBytes`: default 20 GB, no
server-side ceiling). Anyone who can reach the port can run those presets at your expense.

**The workspace is drivable from outside.** The agent command channel lets any HTTP client dispatch
tool calls into connected browser sessions. Combined with the two points above, reaching the port
means driving the app.

**Files you import are parsed locally.** PDF, DOCX, XLSX, HTML, XML, SDF and SMILES ingestion runs
through third-party parsers on your machine. Treat compound files from strangers with the same
caution as any other untrusted document.

**Structures and queries you load leave the machine.** A PDB id, gene name or SMILES string you
search is sent to the public database that answers it. Nothing else is transmitted, but if a
structure is confidential, a lookup discloses it to that database operator.

## Supported versions

There are no releases or version tags. The `main` branch is the only supported code. Fixes land
there; there is no backport process.

## Reporting a vulnerability

Email **x@agifuturefoundation.org** with `SECURITY` in the subject line. Please include:

- what you found, and which file and line it lives in;
- the exact command or request that demonstrates it, and its output — the project's general
  standard is that a claim is not established until it has been executed (see `CONTRIBUTING.md`);
- what an attacker gets out of it, and what they need to already have;
- how you would like to be credited, or that you would rather not be.

This is a small project without a staffed security function. Expect an acknowledgement within
about a week. If you have not heard anything after two weeks, send the email again — the more
likely explanation is that it was missed than that it was ignored.

Please do not open a public issue for a vulnerability, and please give the maintainer a reasonable
window to respond before publishing. There is no bug bounty.

## Out of scope

- The hazards documented above (in-memory user store, unauthenticated routes, an unset
  `JWT_SECRET`, `--host 0.0.0.0`) as described there. A report that restates them adds nothing,
  though a patch fixing them is welcome; a flaw in how passwords or tokens are checked is in scope.
- Anything that requires an attacker to already be running code as your user.
- Denial of service against a server you started yourself on your own machine.
- Vulnerabilities in the public databases the app queries. Report those to their operators.

Scientific incorrectness is not a security issue, but it is taken just as seriously here. Report a
wrong number through the "Suspect value" issue template instead.
