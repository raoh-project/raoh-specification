# Evaluation

A decoder's meaning is what it gives for an input: a value, or the issues that say how the input
does not conform. An implementation works that out by running the decoder. A run may be stopped
before it has an answer. A stopped run gives no verdict on whether the input conforms.

This chapter says when a run is stopped and what a stopped run reports. It concerns how deeply
issues nest in the metadata of `oneOf`, and `lazy`, the decoder an implementation offers so that a
decoder can refer to itself: `lazy` is given something that supplies a decoder, and runs that
decoder on its input. The decoder language has no form for
it ([decoder-language.md](decoder-language.md)), so no case in `suite/` runs it, and an
implementation checks what this chapter requires with tests of its own
([below](#what-an-implementation-tests)).

## Lazy depth

A run counts the `lazy` decoders it is currently inside, along the chain of calls that reached the
decoder being run. Entering a `lazy` adds one; the first `lazy` a run enters is at depth 1.

The count is local to that chain of calls. Passing an input or a part of it to another decoder
does not of itself change the count. The count reached by one child or candidate is not carried to
the next.

The limit is 128. A run that would enter a `lazy` at depth 129 stops there: the decoder inside
that `lazy` is neither resolved nor run.

The limit is not part of what any decoder means. Every implementation that provides `lazy` uses the
same limit.

## Metadata depth

The metadata of an issue can hold lists, records and issues, and they can hold more of them. The
depth of a metadata value counts them along the deepest chain: a value of another type is at depth
0, and a list, a record or a list of issues is at one more than the deepest value it holds, so an
empty one is at 1. The issues of a list of issues hold the values of their metadata.

The limit is 256. `oneOf` gives `one_of_failed` with metadata entry `candidates`, a list of
records each holding a candidate's issues ([issues.md](issues.md)), so the entry is two deeper
than the deepest list of those issues, and each `oneOf` that fails inside a candidate of another
nests them three deeper. A run whose `one_of_failed` would hold an entry at depth 256 or more, so
that a list of issues holding it would be deeper than 256, stops there instead of giving it.

The limit bounds what a host must go down to drop, copy, compare or write the issues of a run,
which it does with a call for each level in most languages. Every implementation uses the same
limit, so a run that gives issues in one gives them in all.

## A stopped run

A run that would exceed a limit reports that it stopped, which limit and its number, and a
[path](path.md): that of the `lazy` it did not enter, or that of the `oneOf` whose
`one_of_failed` would be too deep.

That report is not an issue. No combinator treats it as one: `recover` does not replace it with its
fallback, `oneOf` does not go on to the next candidate, and decoders that gather issues do not
gather it or continue decoding. It ends the whole run: no decoder runs after it, and no more of the
input is read.

## What this does not promise

The limit bounds how deep recursion through `lazy` goes. It does not promise that every decoder
built from finitely many parts runs within the host's stack, nor that every run ends within the
time or memory a host has.

A function a caller hands to a decoder, and a decoder a caller writes itself, ends or not by its
own terms.

A decoder that calls another as part of the same run hands it the path it was given, or one made
from it. A path carrying the state of a run is used only within that run.

A decode started from a fresh path is a run of its own. The limit does not bound recursion across
such runs; that recursion is the caller's responsibility.

## What an implementation tests

An implementation that provides `lazy` holds each of these with a test of its own:

- a decoder that recurses through `lazy` as deep as the limit gives its answer; one level deeper,
  it reports a stop with the limit and the path of the `lazy` it did not enter, without resolving
  or running the decoder inside that `lazy`;
- a `lazy` whose decoder is that `lazy` itself, which reads no input, stops;
- a run stopped inside `recover` stays stopped;
- a run stopped in the first candidate of `oneOf` stays stopped, and the second candidate is not
  run;
- the depth one child or candidate reaches is not carried to the next: two children, each as deep
  as the limit, are both decoded, and so is a second candidate as deep as the limit after a first
  that failed as deep;
- when 85 `oneOf` fail one inside a candidate of the next, the outermost gives `one_of_failed`
  with `candidates` at depth 255; when 86 do, the run stops, with the limit of metadata and the
  path of the outermost `oneOf`.

The first of them recurses as a decoder of a tree does, through an object, its field and a list,
and not only through `lazy` alone, so that it runs as deep on the host's stack as a decoder written
for real input does. Its input is built as a value, not read from JSON text, since a reader's own
bound on nesting would stop it first.

An implementation also tests that each combinator which handles a stopped run itself, rather than
letting the host pass it on, neither gathers it as issues nor runs another decoder after it, and,
where a program can supply its own input, that it reads no more of that input after it.
