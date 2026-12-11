# United Kingdom law: court judgments

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is the United Kingdom's case law, which global-law reads at `united-kingdom/national/caselaw/`.

Judgments of UK courts that the courts themselves publish under the Open Government Licence: the Supreme Court (supremecourt.uk, 2009 on), the Judicial Committee of the Privy Council (jcpc.uk), and the judgments, sentencing remarks and contempt decisions the Courts and Tribunals Judiciary posts on judiciary.uk (Court of Appeal, High Court, Crown Court, tribunals). One file and one commit per decision, in the order the judgments were given, dated the judgment day. Protected cases are left out: children and family (including the Family Division and the Court of Protection), health, sexual offences and asylum or immigration cases where the court anonymised a party, and anything under a reporting restriction. Anonymisation by the court on its own (initials, cipher names) is not a reason to leave a judgment out.

Layout: `<court>/<year>/<number>.md`, where the court and number come from the neutral citation (`uksc/2026/40.md` is [2026] UKSC 40, `ewca-civ/2020/1574.md` is [2020] EWCA Civ 1574); decisions without one sit under the court's name. Each file has YAML front matter (court, date, number, url, source).

Currently: 3,652 decisions, 2009-10-29 to 2026-12-11 (4.3% of the 83,971 documents in The National Archives' Find Case Law, the official record of judgments since 2001); 1,776 held back as protected.

Not here yet: Find Case Law itself. Its Open Justice Licence does not cover computational analysis, including indexing by search engines, so a public copy of the whole record needs The National Archives' separate licence.

Contains public sector information licensed under the Open Government Licence v3.0.
