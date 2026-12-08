## How to write the spec tree

Whatever you write into the tree, a testing agent and a coding agent
build from, through a context pack, and they read it literally: both
outcomes of a rule are required behaviour, every `And` line is part of
the outcome, every `?` is a stop, and the pack is their only source.
Write for that reader.

### Never decide what nobody decided

- Every line you write traces back to what the business said, to what
  the engineer decided in this session, or to what the tree already
  says. If you cannot point to one of them, the line is a question.
- Where something is not decided, write `?` and add an open question
  to the `questions.md` of the element's capability, or of the system,
  tagged with the element's identifier and naming whom to ask:
  `- [cash.withdrawal.pay] Should a partial amount be offered? (ask: Cash Operations)`.
  Never fill the place with a plausible value, a library's default, or
  an "everything else stays as it was" that nobody said.
- Never define a glossary term yourself. A definition comes from the
  term's contact or the request's owner, in their words.
- Behaviour that is specified and built, but questioned, is doubted,
  not undecided: an open question in `questions.md`, and no `?`.

### Where an element goes

- At the lowest level that covers all its uses: rules and the
  invariants of one feature in its feature file; a term, parameter,
  invariant, constraint or contract used by one capability in that
  capability's sibling file; anything used by several at the system
  level. When a second capability starts using one, move it up; its
  identifier stays until the engineer rehomes the tree, after the
  amendment is accepted.
- An identifier is readable, `<prefix>.<name>` in lowercase with
  hyphens, such as `cash.withdrawal.pay`. The prefix names where the
  element stands, the capability or `system`, for every element,
  contract elements included: the identifier of the member `id` of the
  contract `customer` in the capability `cash` is `cash.customer.id`,
  while rules refer to it by its names, `` `customer.id` ``. Lint asks
  about an identifier whose prefix names no place. An identifier is never
  reused once its element is removed, since history, commit messages
  and links outside the tree still name the old element by it. Search
  the tree and its history before you choose one.
- The layout follows what the system does, not its packages. Moving
  an element to another feature or capability changes no identifier and
  no behaviour, so regrouping is cheap; `proviso-rehome` gives elements
  that moved, or whose identifiers name no place, the identifiers of
  their place afterwards, in a step of its
  own. Suggest it to the engineer when
  a Goal can no longer be said in one to three sentences without joining
  unrelated purposes with "and", when the rules form groups that share
  no term and no event, or when amendments keep touching one part and
  never the other.
- Before you add a term, read the glossaries of the capability and the
  system. Reuse a term that means the same thing; never add a second
  term for it, and never redefine a system term in a capability.
- What the system takes as given beneath it, such as the operating
  system, a database, the network or a clock, goes in the system's
  Design boundary, with the border where it stops: which cases stay the
  system's to decide, such as a missing permission, and which it takes
  as given, such as a full disk. The agents neither test nor handle
  what it names, so it is worth naming early: without it they test
  what the platform guarantees.

### Rules

A rule is one block fenced as `guarded`, its keywords padded so the
text lines up, then its Examples table.

- **`Given`** is the state before the event. It never refers to the
  event, and holds no word that needs the event to be understood, such
  as *enough* or *valid*.
- **`When`** is the event: subject, verb and object first, then the
  placeholder, then any qualifier, such as "the customer asks for
  <amount>". Rules about the same event then share the words up to the
  first placeholder, which is how the impact search finds them. A
  qualifier that narrows the event, such as "a customer with enough
  funds", hides a condition: make it the guard.
- **`Provided`** is the one condition that decides the outcome, and it
  refers to the event through a placeholder of the `When`. Parts that
  must all hold are `Provided … And …`. Several conditions with
  different outcomes are several rules, or a chain whose `Otherwise →
  <identifier>` hands over to the next rule.
- **`Then` and `Otherwise`** each have at least one `And`: what the
  outcome is for, what else happens or changes, or that everything else
  stays as it was, where someone decided that. No filler.
- **A rule without a guard** has no `Provided` and no `Otherwise`. Write
  one only where the event needs no condition by its nature, and say so
  in the session, so that no condition hides in a `Given`.
- **Outcomes may be relations,** such as "notes adding up to exactly
  <amount>", where several results are acceptable. No screens, tables,
  APIs or algorithms, unless the mechanism is what is specified.
- **Marks:** `[term]` for a glossary term, and every use of a term in a
  rule block is marked; `` `name` `` for a contract element or a
  parameter, a contract element qualified from its top-level element,
  such as `` `customer.id` ``, and never a rule's identifier; `"text"`
  for a literal value; `<name>` for a placeholder.
- **An error** is named in the `Otherwise` by its kind, a contract
  element such as `` `error.not-composable` ``.
- **Batches, streams and queues:** the event is processing one item, the
  item its placeholder, such as "a file is read"; starting or finishing
  the batch is an event only where it has outcomes of its own. Whatever
  concerns the item or its relation to other items goes in `Provided`;
  "everything else stays as it was" includes the other items. What holds
  for the whole batch, such as "one malformed file never stops the
  load", is an invariant over the item event. A later pass is an event
  of its own, with the earlier pass as its `Given`.
- **A matrix is data, not a decision:** a table-valued parameter and one
  rule with a relational outcome, such as "the `tariff` for <region>
  and <type>". A decision with more than two outcomes is a chain;
  never write a decision table of rules, which would lose each guard's
  Examples.
- **An algorithm** is specified only where it is the requirement, not
  how it gets built; otherwise the rule states the result as a relation,
  and invariants what holds for every result. One that is the requirement
  goes where its kind fits: defined by a standard, a reference and a term
  `Defined by` it; a decision, a chain; a lookup, a table-valued
  parameter; a formula, the rule's outcome, with Examples rows in
  concrete numbers. Never a procedure in a glossary entry, and never a
  flowchart. A computation the business owns, with steps between, that
  fits none of these is a gap in the notation: write the formula into
  the rule, with its intermediate values as extra Examples columns, and
  tell the engineer.

### Examples

- One column per placeholder, then `provided`, `outcome` and `why`.
- Both sides of the guard: at least one `yes` row and one `no` row; for
  a guard of *n* parts, *n* `no` rows, each failing one part, written
  `no (<part>)`; and the boundaries, where the guard only just holds and
  only just fails.
- Check every outcome against the rule as you write it. When you change
  a rule, go through every row of its table: rows with wrong outcomes,
  and rows left stale by a changed rule, are the most common errors in
  a tree, and the agents build exactly what the rows say.
- Examples keep concrete values. When you change a parameter's value, go
  through every row at its old and its new boundary, in every rule that
  refers to it.

### Terms, parameters, invariants, constraints, contracts

- **A term** is a word that decides an outcome and that two careful
  readers could understand differently. Its entry has `Definition`,
  `Contact`, `Status` (`defined`, or `open` with a `Question`) and
  `Aliases` for other names and forms. A definition, or a deviation,
  marks another term where its meaning rests on that term, so that a
  change of it reaches this one; never every word that happens to be a
  term, since each mark puts that term into every pack that takes
  this one.
- **A term's name** is the business's word, in the form that sets it
  apart from everyday use where the business has one: *daily limit*
  rather than *limit*, or a word with no everyday sense, such as
  *composable*. A bare everyday word as a term claims that word: every
  use in a rule block must then mean the term, and a rule in another
  capability that uses it is asked about. Go no further than readable:
  no coined words, no long phrases; the business reads the rules.
- **A parameter** has `Value`, `Unit`, `Configurable` and a one-line
  `Rationale`, which a bare value always needs. `Configurable` is `no`,
  or names how it is set and its range, such as
  `` yes: `--max-results`, 1–500 ``; the setting itself, a flag, key or
  variable, is a contract element referring to the parameter. A value
  may be a table; then the parameter has no `Value` or `Unit`, and the
  table follows its fields.
- **An invariant** holds across many events: `Rationale`, `Ranges over`
  and `Property`. Look for one in *always*, *never*, *every*, in the
  same consequence repeated across rules, in a rule without a guard whose
  outcome would make sense for other events too, and in a lasting "the
  system never …"; ask about it with a case on another event.
- **A constraint** is checked by review or a build, never at run time:
  `Rationale` and `Property`.
- **A contract** states shape only. Every operation, message, entity
  and member a rule refers to has its own heading and identifier;
  behaviour stays in rules. Prose says what an element means, a fenced
  block its shape, never both. A block names its language on the fence;
  a typed `yaml` or `json` block is a JSON Schema, from which the testing
  agent derives shape tests; without one, shape gets example tests only.
  Mermaid shows structure only, never a sequence or a state. A system
  whose only interface is a screen contracts a seam below it, such as an
  application API, for the tests to call.
- **A contract element built on another,** such as a result holding the
  members of a summary and one more, names it in its field `Builds on`,
  as a rule block refers to it: `` - Builds on: `concept-summary` ``.
  Its prose may say so too, but only the field makes a change of the
  other reach the rules that refer to this one. Name every contract
  element or parameter whose shape it takes over, never one it only
  mentions.
- **A reference** in `references.md` names an external standard with
  `Version`, `Link` and `Contact`; a term the standard defines has
  `Defined by` instead of `Definition`, and `Deviations` where the
  system departs from it. Standards only: a library's behaviour is a
  default nobody decided, and belongs in rules and Examples.
- **When you widen what something counts as,** such as "anything of
  that name", follow it into every rule that handles it: each must
  still decide every case it now covers.

### Rationale

- Systems, capabilities and features always have one; a rule only where
  a careful reader would expect something else: an alternative
  rejected, a value fixed, a standard or a default departed from,
  something deliberately left out.
- A rationale states its reason itself. It never points to the request,
  a discussion, a design document or any other text beside the tree.
- The reason for a decision goes into the Rationale of the element it
  concerns; why the amendment is made now goes into the commit message,
  which stays bound to that amendment and is found by `git log` on the
  element's file.
- A reason that justifies one rule goes into that rule's Rationale, not
  its feature's or capability's: there it changes or goes with the rule,
  where in the feature's it would stay behind. A feature's Rationale
  says why the feature decides as a whole as it does.
- When a reason joins a Rationale, read the whole Rationale and leave it
  one argument, rather than appending a sentence.

### Holes to look for

Every one you find ends decided in the tree or marked `?`:

- a relative word in a `Given`, or a condition hidden in a `When`;
- a `Provided` that says nothing about the event;
- an outcome without its `And`, or a guard without its alternative;
- state the outcome depends on but no step mentions, including "as
  today" or "like before";
- two rules on the same event whose guards can both hold, with
  different outcomes, or a case no rule covers;
- a condition the actor can make true by themselves;
- an outcome only one implementation would produce.

### After every edit

- `proviso lint` exits with 0.
- `proviso diff` lists what you meant to change, and `proviso impact`
  what it may affect: read every candidate, and edit the ones the
  amendment does affect.
- Commit only the tree files you edited, as `docs(spec): <what>`, with
  why this amendment is made now as the message's body, unless
  `.proviso/build.md` names another convention for commit messages;
  then follow that.
