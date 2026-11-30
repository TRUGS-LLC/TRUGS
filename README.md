# TRUGS — Traceable Recursive Universal Graph Specification

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![CI](https://github.com/TRUGS-LLC/TRUGS/actions/workflows/compliance.yml/badge.svg)](https://github.com/TRUGS-LLC/TRUGS/actions/workflows/compliance.yml)

TRUGS is a way to write down plans, specifications, instructions and knowledge so that people and AI agents can both read them and a program can check them. It has two halves that fit together. The first is a JSON format for graphs. A graph here is a set of things, called nodes, joined by named links, called edges, with a parent-and-child hierarchy that puts the things in order. A single file in this format is called a TRUG. The second half is TRL, a restricted form of English with 233 defined words and a formal grammar. TRL is designed so that a valid sentence compiles into a TRUG graph and the graph decompiles back into an equivalent sentence: the same content can be read as English or checked as data. The released tools have limits, described under Known gaps below.

This repository is the specification: the documents that define the graph format, the language and the validation rules, together with example graphs and a research paper. It is maintained by TRUGS LLC. There is nothing to install to read it. The command-line tool that compiles and checks TRUGs, `trug`, comes in a separate package, trugs-tools.

## Who it is for, and why

TRUGS is for developers, and for the AI agents they work with, who need to hand each other structured information (a project plan, a protocol, a set of requirements, a body of knowledge) in a form that both can read and a machine can verify. The core specification describes TRUGS as a format "for data storage and inter-agent communication": one agent writes a TRUG, and another reads it, queries it or validates it. Its examples include a project tracker whose tasks and dependencies persist across sessions and agents, and a shared plan that coordinates agents working at the same time.

TRUGS sits between two familiar choices. Plain English is easy to write but ambiguous: if you ask a language model to "make sure the API handles errors gracefully", in ordinary practice nothing checks which of the many possible readings it chose. Graph formats such as RDF, OWL and JSON-LD are precise and can be validated, but they are not designed to be written by hand, so a translation step usually sits between what a person writes and what a machine checks, and meaning can be lost there. TRUGS offers similar structure (typed nodes, named edges, hierarchy and validation rules), but the sentence a person writes and the graph a machine validates are two forms of the same content, without separately authoring both representations. Each TRL word has exactly one defined meaning, taken from two fields that have long worked to make English words precise: computing, with words such as FILTER, SORT and WRITE, and law, with words such as SHALL, MAY and SHALL_NOT.

## A note on names

TRUGS, with an S, is the specification. A TRUG is one graph that follows it, usually saved as a `.trug.json` file. This README calls the language TRL, the name the `trug trl` command uses. Some documents in this repository write it as TRUG/L or call it the TRUGS Language; all three names refer to the same language.

## Get started

Install trugs-tools, which needs Python 3.11 or later, from PyPI:

```bash
pip install trugs-tools
```

This gives you one command, `trug`. The commands below write a one-line TRL sentence to a file, compile it into a graph, check the graph, and turn the graph back into a sentence:

```bash
cat > hello.trl <<'EOF'
PARTY api SHALL FILTER ALL ACTIVE RECORD THEN WRITE RESULT TO ENDPOINT output.
EOF
trug trl compile hello.trl > hello.trug.json
trug validate hello.trug.json
trug trl decompile hello.trug.json
```

The sentence says that a party called `api` must filter all active records and then write the result to an endpoint called `output`. (In TRL, a party is an actor that can hold obligations and permissions.) The compiled file, `hello.trug.json`, is a complete TRUG. It has six nodes, namely the party, the two operations, the record, the endpoint and a root node that holds them, and six edges that record who does what, to what, and in which order. `trug validate` prints `VALID  hello.trug.json`. `trug trl decompile` prints the sentence back in the tool's standard layout, over two lines: `PARTY api SHALL FILTER ALL ACTIVE RECORD`, then `THEN WRITE RESULT TO ENDPOINT output.` The words are the same as the ones you wrote; only the line break is new.

The [getting-started guide](GETTING_STARTED.md) takes the same steps more slowly. It then has you write a small graph by hand and break it on purpose, so that you can see `trug validate` report which rule failed and why. After that, the one-page [cheat sheet](TRUGS_LANGUAGE/CHEATSHEET.md) lists every word in the language by part of speech.

## What a TRUG looks like

This is a complete TRUG with a single node. It is the graph from the getting-started guide, with one added line that declares the current rule set:

```json
{
  "name": "first-graph",
  "version": "1.0.0",
  "type": "PROJECT",
  "dimension": "system",
  "dimensions": { "system": { "description": "My first TRUG graph" } },
  "capabilities": { "vocabularies": ["core_v2.0.0"] },
  "nodes": [
    {
      "id": "api",
      "type": "PARTY",
      "properties": { "modal": "SHALL" },
      "parent_id": null,
      "contains": [],
      "metric_level": "BASE_PARTY",
      "dimension": "system"
    }
  ],
  "edges": []
}
```

The lines before `nodes` describe the graph as a whole: its name, version and type, and the dimensions it uses. A dimension is one hierarchy that the graph is organized by. A software project might have one for its code structure and another for its network, and each must be declared here before any node can use it. The `capabilities` line says that the graph uses `core_v2.0.0`, the current core vocabulary, which switches on the full set of validation rules described in the next section.

Every node has seven required fields. `id` names the node uniquely, and `type` says what kind of thing it is. `properties` holds any further information about the node, in any shape you like. `parent_id` and `contains` place the node in the hierarchy, and the two must agree: a parent lists every child that names it as its parent. `metric_level` gives the node's scale, written as a metric prefix and a name. For example, `DEKA_MODULE` sits one step above `BASE_FUNCTION`, and a parent must sit at the same level as its children or above them. `dimension` says which declared hierarchy the node belongs to. Edges go in the `edges` list and need three fields: `from_id`, `to_id`, and a `relation` that names the link, such as `feeds`, `governs` or `depends_on`.

Nodes can stand for almost anything: functions, pages, chapters, tasks or parties. The [schema reference](TRUGS_PROTOCOL/SCHEMA.md) gives the exact definition of every field.

## What makes a graph valid

[CORE.md](TRUGS_PROTOCOL/CORE.md) sets out seven boundaries and sixteen validation rules. The boundaries are the structural constraints every TRUG obeys, such as "every node has exactly these seven fields" and "dimensions are declared before use". The rules are what `trug validate` checks.

The rules fall into two groups, and which ones run depends on the graph. Rules 1 to 9 are structural and always run. They check that node ids are unique, that edges point at nodes that exist, that the hierarchy is consistent, that metric levels are well formed and in order, that dimensions and extensions are declared, and that every required field is present with the right type. Rules 10 to 16 are compositional: they check that words are combined in ways that make sense. For example, only an actor, such as a PARTY or an AGENT, may carry an obligation like SHALL, and no operation may be negated twice. The research paper's example of a sentence these rules reject is "DATA records SHALL FILTER", because data cannot be obliged to do anything.

The compositional rules run only when the graph declares `core_v2.0.0` under `capabilities.vocabularies`. Graphs compiled from TRL declare it. A hand-written graph without that declaration is checked against the nine structural rules only, so for such a graph `VALID` means that those nine passed.

## CORE and branches

CORE is the part every TRUG shares: the seven node fields, the three edge fields, the hierarchy, the boundaries and the validation rules. It also defines ten classes of semantic primitives, which are the basic kinds of meaning a word can carry, such as operations, relations and entities, together with rules for which of them may be combined. CORE deliberately leaves out the vocabulary of any particular field. That is the job of a branch. A branch supplies the node types, edge names and property conventions of one domain, such as `PAGE` and `LINKS_TO` for websites or `CHAPTER` and `REFERENCES` for written documents. A complete TRUG for a domain is CORE plus that domain's branch. [BRANCHES.md](TRUGS_PROTOCOL/BRANCHES.md) defines branches for the web, writing, filesystems, code, knowledge, orchestration, computation and project tracking.

A branch can also bring its own language and tools. The Compute branch, for example, compiles and decompiles its own graphs with its own tools rather than with `trug trl`.

## The language

TRL is English with one constraint: a sentence may use only the 233 defined words, plus the names and numbers you supply, such as `api`, `output` or `3`. Of the 233 words, 156 come from computing, 46 from law, and 31 are shared. They fall into nine parts of speech, and each part of speech has a job in the graph. Nouns become nodes, verbs become operations, and prepositions become edges. Adjectives become properties of the edges carrying noun phrases; adverbs become properties of operation nodes. The three modals, SHALL, MAY and SHALL_NOT, state obligation, permission and prohibition. Conjunctions such as THEN and OR join clauses, articles such as ALL say which things a sentence applies to, and pronouns such as RESULT refer back to an earlier output. The ninth part of speech, added in version 2.0.0, is the 21 level prefixes of the metric system, from YOTTA down through KILO, BASE and MILLI to YOCTO, which mark levels in the hierarchy ([vocabulary, section 9](TRUGS_LANGUAGE/SPEC_vocabulary.md#9-level-prefixes--hierarchy-transition-markers-21)). Finally, a lower-case word written with a leading apostrophe, such as `'the` or `'please`, is called sugar: it makes a sentence easier to read and compiles to nothing.

Here is a longer sentence. The opening and closing tags mark the four lines between them for the repository's automatic compile check.

```
<trl>
PARTY system SHALL FILTER ALL ACTIVE RECORD
  THEN SORT RESULT
  THEN WRITE RESULT TO ENDPOINT output
  OR RETRY BOUNDED 3 WITHIN 60s.
</trl>
```

In plain English: the system must filter all active records, sort the result, and write it to the output endpoint; if that fails, it retries, at most three times within sixty seconds. Compiled, the sentence becomes eight nodes (the party, four operations, the record, the endpoint and a root) and eleven edges. Among the edges are a SHALL edge from the party to the filter, THEN edges that fix the order of the steps, and an OR edge that leads to the retry.

Decompiling a compiled graph gives back the sentence in the tool's standard layout, and that sentence compiles again. This example comes back exactly as written. Others may come back with different line breaks, without their sugar words, or with a few words in a different order.

The language is itself defined as a TRUG. [language.trug.json](TRUGS_LANGUAGE/language.trug.json), which the specification calls the opening TRUG, is a graph of every valid word with its part of speech and its definition. A script in `tools/` rebuilds it from the [vocabulary](TRUGS_LANGUAGE/SPEC_vocabulary.md). In the intended design, a conversation between people and agents begins by loading an opening TRUG, so that every participant works from the same definitions. The [language folder](TRUGS_LANGUAGE/) holds the full vocabulary, the grammar and 30 worked examples, and trugs-tools 2.4.0 compiles and decompiles those examples with `trug trl`. Example 30 is marked as reserved, because the tool does not yet accept its form.

## The TRUGS family

TRUGS graphs are put to four kinds of use, which the project calls the four types of TRUGS. **Describe** builds a graph from existing sources, so that the things in them and the relationships between them can be queried. **Instruct** states what must be done, as TRL sentences that compile to graphs and are validated. **Compute** represents calculations as graphs. **Govern** uses a graph to govern how a piece of work runs. This specification underlies all four. Each of the other eight public repositories serves one of the types or supports the others.

| Repository | What it is | Release and status |
|---|---|---|
| TRUGS (this repository) | The specification: the graph format, the language, the validation rules, examples and the research paper. | Specification 2.0.0, beta |
| [TRUGS-TOOLS](https://github.com/TRUGS-LLC/TRUGS-TOOLS) | The `trug` command, the tool for Instruct. It validates graphs, compiles and decompiles TRL, reads and edits nodes and edges, and checks code for Dark Code compliance. trugs-web, trugs-agent and trugs-runner depend on it. | [trugs-tools 2.4.0](https://pypi.org/project/trugs-tools/) on PyPI |
| [TRUGS-STORE](https://github.com/TRUGS-LLC/TRUGS-STORE) | Storage back ends for TRUG graphs. trugs-tools and trugs-web are built on it. | trugs-store 2.2.0 on PyPI |
| [TRUGS-WEB](https://github.com/TRUGS-LLC/TRUGS-WEB) | Describe: builds a TRUGS graph from web sources or local folders, and queries it. | [trugs-web 2.1.0](https://pypi.org/project/trugs-web/) on PyPI |
| [TRUGS-AGENT](https://github.com/TRUGS-LLC/TRUGS-AGENT) | The onboarding kit for AI agents that will read and write TRUGS. | trugs-agent 2.0.0 on PyPI |
| [TRUGS-RUNNER](https://github.com/TRUGS-LLC/TRUGS-RUNNER) | Govern: the runner, which records and checks a piece of work against a graph that is fixed before the work starts. | trugs-runner 0.1.1 on PyPI, released in November 2026 |
| [TRUGS-ACCOUNTING-CALCULATOR](https://github.com/TRUGS-LLC/TRUGS-ACCOUNTING-CALCULATOR) | Compute: an accounting calculator in which every calculation is a TRUGS graph. | Repository version 0.2.0 |
| [TRUGS-VIEWER](https://github.com/TRUGS-LLC/TRUGS-VIEWER) | A viewer that shows a TRUG file in the browser. You can try the [live demonstration](https://trugs-llc.github.io/TRUGS-VIEWER/). | Repository version 0.1.0; a working demonstration, not in active development |
| [TRUGS-SITE](https://github.com/TRUGS-LLC/TRUGS-SITE) | The source of the specification's website, [trugs.ai](https://trugs.ai/). | Live |

Two further Instruct components, TRUGS-TRL and TRUGS-LAW, are planned, with no date. [COMPATIBILITY.md](COMPATIBILITY.md) lists component versions, minimum Python versions and package requirements.

## Status and what may change

The specification is at version 2.0.0, and its package is marked as beta. Version 2.0.0 was a breaking release: before it, this repository also shipped the command-line tools, and since then it holds the specification only, while the tools live in trugs-tools. The current rule set is named `core_v2.0.0`. The earlier `core_v1.0.0` is retired, and the validator rejects a graph that declares it.

Some pages carry their own version and status lines, and these do not all agree yet. The language pages say draft 2.0.0. Several protocol pages, CORE.md among them, still carry 1.0.0 headers; SCHEMA.md notes that the JSON graph format itself did not change in 2.0. The Dark Code compliance standard is a separate draft at version 0.2.0. Where they differ, 2.0.0 is the specification version in force, as COMPATIBILITY.md records.

CORE and the language, meaning the 233-word vocabulary, the grammar and the validation rules, are maintained by TRUGS LLC and change only through a revision of the specification. Branches are open for anyone to create (see [Building on TRUGS](#building-on-trugs)). The tools have their own version numbers, and [SECURITY.md](SECURITY.md) notes that breaking changes to them can come in any minor version.

A package called `trugs`, version 2.0.0, is also published on PyPI. It is a placeholder: it contains no specification files and no command. Read the specification here, and install trugs-tools for the `trug` command. The `trugs` page on PyPI may still show this README as it stood at the 2.0.0 release, which told readers to use a command called `tg`; that command has since been replaced by `trug`.

## Known gaps

A few places in the documents have not caught up with the tools, and a newcomer may run into them. Some pages say that a valid graph passes all sixteen rules; as explained above, a graph that does not declare `core_v2.0.0` is checked against the nine structural rules only, and that includes the hand-written graph in the getting-started guide. In trugs-tools 2.4.0, a list of nouns joined by AND, in a clause that has no verb, keeps only its first noun: `STAGE audit CONTAINS DATA code_quality AND DATA plan_compliance.` compiles to a graph without `plan_compliance`, so write one sentence for each object until this is fixed. Some TRL examples in the how-to guide and the compliance standard in [REFERENCE/](REFERENCE/) do not compile with the current tool. The [grammar](TRUGS_LANGUAGE/SPEC_grammar.md#2-composition-rules) also records a gap in enforcement: trugs-tools 2.4.0 rejects a modal on a non-actor, but accepts sentences that break several other composition rules. A passing tool check therefore does not establish that every language rule was followed. The Python example near the end of [SPEC_validation.md](TRUGS_PROTOCOL/SPEC_validation.md) imports a class, `TrugValidator`, that trugs-tools does not provide; the function trugs-tools exports for this is `validate_trug`. If you find another gap, please open an issue; the project treats gaps in the getting-started path as bugs.

## Further reading

| Document | What you will find |
|---|---|
| [GETTING_STARTED.md](GETTING_STARTED.md) | A five-minute first run, from installation to your first valid graph. |
| [CHEATSHEET.md](TRUGS_LANGUAGE/CHEATSHEET.md) | All 233 words on one page, grouped by part of speech, with common sentence patterns. |
| [SPEC_vocabulary.md](TRUGS_LANGUAGE/SPEC_vocabulary.md) | The formal definition of each word, across the nine parts of speech. |
| [SPEC_grammar.md](TRUGS_LANGUAGE/SPEC_grammar.md) | The grammar in BNF (a standard notation for grammars), the rules for combining words, how sentences compile, and the sixteen validation rules. |
| [SPEC_examples.md](TRUGS_LANGUAGE/SPEC_examples.md) | Thirty example sentences, each analyzed word by word; example 30 is reserved. |
| [CORE.md](TRUGS_PROTOCOL/CORE.md) | The seven boundaries, the ten classes of semantic primitives, the sixteen validation rules and the rules for combining primitives. |
| [BRANCHES.md](TRUGS_PROTOCOL/BRANCHES.md) | The domain vocabularies: Code, Web, Writer, Knowledge and others. |
| [SCHEMA.md](TRUGS_PROTOCOL/SCHEMA.md) | The JSON schema reference for graphs, nodes and edges. |
| [SPEC_validation.md](TRUGS_PROTOCOL/SPEC_validation.md) | Structural rules 1 to 9 in detail, with a sample implementation. CORE.md lists all sixteen rules. |
| [SPEC_fundamentals.md](TRUGS_PROTOCOL/SPEC_fundamentals.md) | Core concepts and structure. |
| [EXAMPLES/](EXAMPLES/) | Seven example graphs at varying levels of complexity, one each for the knowledge, living, memory, nested, research, web and writer domains. All seven pass `trug validate`; six of them declare no vocabulary, so they are checked against the nine structural rules. |
| [PAPER/](PAPER/) | The research paper, "TRUGS: A Formalized Language Specification for Executable Graph Communication Between Humans and Large Language Models", as LaTeX source and as a [PDF](PAPER/trugs.pdf). It sets out the reasoning behind TRUGS and compares it with earlier controlled languages, graph formats and agent frameworks. |
| [REFERENCE/](REFERENCE/) | The Dark Code paper, a practitioner's how-to guide and the Dark Code compliance standard, described below. |
| [STUDIES/](STUDIES/) | A research compilation tracing the two intellectual lineages — semantic graphs and executable graphs — from their origins to the present, identifying the gap that TRUGS fills. |
| [COMPATIBILITY.md](COMPATIBILITY.md) and [CHANGELOG.md](CHANGELOG.md) | Component versions and requirements, and the history of changes. |

Dark Code is the name the [Dark Code paper](REFERENCE/PAPER_dark_code.md) gives to code that people did not write and cannot follow, which becomes more common as AI tools write more of it. The paper argues that a code base stays readable when four things are kept and checked against each other by machine: a TRUG that describes the code, TRL comments on its functions, the code itself, and tests labeled in TRL. The [how-to guide](REFERENCE/PAPER_how_to_code_with_trugs.md) shows how to work this way, and the [compliance standard](REFERENCE/STANDARD_dark_code_compliance.md) sets out the checklist measured by `trug compliance`. Read its reported coverage: a passing report does not establish full inline annotation or individual-function test traceability.

## This repository as a TRUG

This repository describes itself in its own format. [folder.trug.json](folder.trug.json) indexes selected folders, documents and tool files, with typed edges to the specifications and standards they implement or describe. It leaves out `.github`, and the node for the vocabulary builder script contains a node for each of the script's public functions. From a clone of this repository, with trugs-tools installed, you can explore it:

```bash
git clone https://github.com/TRUGS-LLC/TRUGS.git
cd TRUGS
trug validate folder.trug.json
trug get folder.trug.json tools_build_language_trug --edges
trug validate --all EXAMPLES/
trug compliance .
```

After cloning and entering the folder, the validation command prints `VALID  folder.trug.json`. The second shows the node for the vocabulary builder script, with an edge from the test file that tests it and an edge to the language folder it implements. The third validates the seven example graphs and ends with `7 files checked, 0 errors`. The last runs the Dark Code compliance check on this repository and prints a summary that ends with a compliance percentage.

Every push to `main` and every pull request to `main` is checked automatically: a scan for leaked secrets; formatting, lint, type and test checks on the scripts in `tools/`; validation of every graph the repository ships; a check that `language.trug.json` matches its source; a compile check of every marked TRL example in the documents; and the compliance check. [CONTRIBUTING.md](CONTRIBUTING.md) has the details.

## Building on TRUGS

Branches are where the community builds. If your domain needs words that do not exist yet, in medicine, finance, law, robotics or anywhere else, build a branch. Define your domain's node types and edge relations, use CORE's primitives as the foundation, add your domain's words to an opening TRUG of your own, and validate your graphs against CORE. You don't need permission. Build it, use it, share it. Once enough people are using a branch in the same domain, TRUGS LLC will work with them to bring it into the specification.

Implementations are welcome too. You can build tools that read, write, validate or execute TRUGs in any programming language. The specification is the contract, and you may implement it however you like.

## Help, security and contributing

Ask questions in [TRUGS-AGENT Discussions](https://github.com/TRUGS-LLC/TRUGS-AGENT/discussions). The [issue tracker](https://github.com/TRUGS-LLC/TRUGS/issues) is the place for bug reports and rough edges. Problems with the `trug` command itself belong in the [TRUGS-TOOLS issue tracker](https://github.com/TRUGS-LLC/TRUGS-TOOLS/issues).

Please do not report security problems in a public issue. [SECURITY.md](SECURITY.md) explains how to report them privately. A vulnerability in the validator, parser or compiler concerns trugs-tools, and the [TRUGS-TOOLS security policy](https://github.com/TRUGS-LLC/TRUGS-TOOLS/blob/main/SECURITY.md) explains how to report it.

Contributions are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) explains which changes need an issue first and how to run the checks on your own machine. People and AI agents may both open pull requests, and a person reviews and merges every one.

## License

The TRUGS specification is released under the [Apache License 2.0](LICENSE); see also [NOTICE](NOTICE). Anyone may implement the standard.

## Scope

This software does not include self-modifying TRUGS: graphs that change their
own structure while they run.

## Citing

The DOI [10.5281/zenodo.19379454](https://doi.org/10.5281/zenodo.19379454) points to the Zenodo archive of release 1.0.1, an earlier release that still included the tools. It does not cite the 2.0.0 specification described in this README.
