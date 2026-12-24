# GRH for Dirichlet L-functions, in Lean 4

Research artifact. Not maintained and not accepting contributions.

A Lean 4 proof of the Riemann Hypothesis and of the Generalized Riemann
Hypothesis for Dirichlet L-functions, built on Mathlib and using only the
axioms `propext`, `Classical.choice` and `Quot.sound`.

The proof is based on Levent Alpöge's, with Claude (https://alpo.ge/remark.pdf).
This repository is a shorter version, produced in collaboration with my
colleagues at Anthropic, and Claude.

## Two editions

- `grh/`: readable edition, about 300,000 lines. Start at `grh/GUIDE.md`.
- `grh-compact/`: the same five theorems, about 76,000 lines.

Each folder is its own Lake project with its own README.

## Build

Needs Lean v4.35.0 and Mathlib at commit 56a00585. In either folder:

    lake exe cache get
    lake build
    lake env lean scripts/PrintAxioms.lean

A build takes one to two hours on 12 cores with 24 GB of memory (about
85 minutes more if the Mathlib cache is missing).

## Status

The proof has passed machine checks only, listed in each folder's README.
No mathematician has read it through, and no paper comes with it.

## License

Apache 2.0, Copyright 2026 Anthropic, PBC. See `LICENSE`, and `NOTICE` and
`ATTRIBUTION.md` in each folder.


## Email

grh-lean sends email via SMTP or Amazon SES.

### Configure SMTP
```yaml
repo:
  mail:
    provider: smtp
    host: smtp.gmail.com
    port: 587
    username: noreply@example.com
    password: ${SMTP_PASSWORD}
    tls: true
    from: "grh-lean <noreply@example.com>"
```

### Send email
```java
@Autowired private MailService mail;

mail.send(Email.builder()
    .to("user@example.com")
    .subject("Welcome to grh-lean!")
    .template("welcome")
    .model(Map.of("name", "John", "link", verifyUrl))
    .build());
```

### Templates
Thymeleaf templates in `src/main/resources/templates/email/`.
Built-in templates: `welcome`, `reset-password`, `invite`, `weekly-digest`.
