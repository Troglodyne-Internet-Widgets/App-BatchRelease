# NAME

App::BatchRelease - Release, in one run, every Dist::Zilla distribution of a set of checkouts whose work is not all on CPAN

# VERSION

version 0.001

# SYNOPSIS

```perl
use 5.040;
use App::BatchRelease;

exit App::BatchRelease->new->run( qw{--author TESTER --dry-run}, '/bogus/Foo-Bar', '/bogus/Foo-Baz' );
```

# DESCRIPTION

This is the program `cpan-batch-release`.  Its POD says how a person uses it.
This page says what each part does, for a caller and for a test.

A run has five steps:

- 1. ["plan"](#plan)

    Fetches each checkout and looks at it, and sorts them into the ones to
    release, in order, and the ones to skip, each with its reason.  It changes no
    work tree, unless ["pull\_latest"](#pull_latest) is set and this is not a dry run.

- 2. ["check\_all"](#check_all)

    Runs the release tests of each distribution to release, in order, and skips
    each one whose tests fail, and each one that requires it.  A dry run runs
    them too.

- 3. ["listing"](#listing)

    Prints both lists.  A dry run stops here.

- 4. ["confirm"](#confirm), then the credentials

    Asks the person to confirm the list, then asks for the PAUSE username and
    password, once, through [App::BatchRelease::Credentials](https://metacpan.org/pod/App%3A%3ABatchRelease%3A%3ACredentials).  Both happen
    before the first release.

- 5. ["release\_all"](#release_all)

    Releases each distribution of the list, in order, through
    [App::BatchRelease::Release](https://metacpan.org/pod/App%3A%3ABatchRelease%3A%3ARelease), skips each one that requires a distribution
    whose release failed, and prints the summary.

# ATTRIBUTES

## cpan

The client of MetaCPAN.  Default an [App::BatchRelease::MetaCPAN](https://metacpan.org/pod/App%3A%3ABatchRelease%3A%3AMetaCPAN).

## credentials

The [App::BatchRelease::Credentials](https://metacpan.org/pod/App%3A%3ABatchRelease%3A%3ACredentials).

## dry\_run

True to stop after the list.  Then nothing reads standard input, nothing
asks for credentials, and ["pull\_latest"](#pull_latest) changes no checkout.  The fetch of
["sync"](#sync) and the release tests of ["check\_all"](#check_all) still run.

## conformant\_only

True to skip each distribution that is not in full conformance, as
["conformance\_problem"](#conformance_problem) says.

## yes

True to release without asking for confirmation.

## check\_login

True, the default, to check the credentials with PAUSE before the first
build.  See ["check\_with\_pause" in App::BatchRelease::Credentials](https://metacpan.org/pod/App%3A%3ABatchRelease%3A%3ACredentials#check_with_pause).

## pull\_latest

True to bring each checkout up to its upstream before the other checks: to
check out the default branch, and to fast-forward it with `git pull
\--ff-only`, as ["sync"](#sync) says.  On a dry run, it only says what it would do.
Default false, and then a checkout whose default branch is behind its
upstream is skipped.

## jobs

How many checkouts ["inspect\_all"](#inspect_all) inspects at once.  Default 8.  1 inspects
them one after another, in this process.

## authors

An array reference of the PAUSE IDs whose distributions this run releases,
in capitals.  ["inspect"](#inspect) skips a checkout whose newest release on CPAN
another author uploaded, because that checkout is a fork.  ["run"](#run) refuses
to start without one.  Default none, and then every distribution on CPAN is
somebody else's.

# METHODS

## run

`(@arguments)`.  Runs the program with the arguments of the command line.

Returns an integer, the exit status: 0 when nothing failed, 1 when a release
failed, and 2 for a mistake in the arguments or a run that stopped before the
first release, such as an unanswered question or credentials that PAUSE
refused.

```
exit App::BatchRelease->new->run(@ARGV);
```

## plan

`(@paths)`.  Looks at each path through ["inspect\_all"](#inspect_all), and orders the
distributions to release through ["order" in App::BatchRelease::Prereqs](https://metacpan.org/pod/App%3A%3ABatchRelease%3A%3APrereqs#order).

Returns a HashRef of `release`, the entries to release, in order, and
`skipped`, the entries to skip, in the order of the paths.

```perl
my $plan = $app->plan( '/bogus/Foo-Bar', '/bogus/Foo-Baz' );
say $_->{name} for @{ $plan->{release} };
```

An entry is
what ["inspect"](#inspect) returns, and an entry to release has `needs` too, the
names of the distributions of the batch that it requires.  A distribution
whose requirements in the batch form a cycle is skipped, and so is one that
requires such a distribution, directly or through others.  So is one whose requirements cannot be read, and a
second checkout of a distribution that an earlier path already gave.

## inspect\_all

`(@paths)`.

Returns a list of HashRef, what ["inspect"](#inspect) returns for each path, in the
order of the paths.

```perl
my @entries = $app->inspect_all( '/bogus/Foo-Bar', '/bogus/Foo-Baz' );
```

An entry that is not skipped also has `prereqs`, a hash
reference of `provides` and `requires`, as
["provides" in App::BatchRelease::Prereqs](https://metacpan.org/pod/App%3A%3ABatchRelease%3A%3APrereqs#provides) and
["requires" in App::BatchRelease::Prereqs](https://metacpan.org/pod/App%3A%3ABatchRelease%3A%3APrereqs#requires) return them for the path.  An entry
whose requirements cannot be read is skipped with the error.

Up to ["jobs"](#jobs) child processes inspect the paths at once, each path in one
of them, because the check of one path does not depend on another.  With one
job, or with one path, it inspects them in this process.  If ["inspect"](#inspect)
dies for a path, the entry of that path is skipped with the error.  If the
process that inspects a path ends before it returns an entry, the entry of
that path is skipped too.

## inspect

`($path)`.

Returns a HashRef, the entry for one path: `path`, and, when it got that far,
`name`, `version` and the rest of what
["release\_state" in App::BatchRelease::State](https://metacpan.org/pod/App%3A%3ABatchRelease%3A%3AState#release_state) returns.  An entry to skip has
`skip`, the reason.

```perl
my $entry = $app->inspect('/bogus/Foo-Bar');
say "$entry->{path}: $entry->{skip}" if defined $entry->{skip};
```

The path is skipped when:

- it is not a directory, has no `dist.ini`, or is not the top of a git
checkout, so it is not clearly a Dist::Zilla distribution;
- it is a fork, as ["fork\_reason"](#fork_reason) says, or the check of that fails.  This
comes before the fetch, so a fork is neither fetched nor pulled;
- ["sync"](#sync) gives a reason: the fetch failed, the default branch has no
upstream, or it is behind its upstream and ["pull\_latest"](#pull_latest) cannot bring it
up to date;
- its `dist.ini` is not committed on the default branch, or the check of its
state fails;
- its state says that CPAN has its work, or that nothing can tell, or that
its version must be raised first: see ["due"](#due);
- it is due, but the checkout is not on its default branch, or has changes
that are not committed, because `dzil release` releases the work tree;
- it is due, ["conformant\_only"](#conformant_only) is set, and ["conformance\_problem"](#conformance_problem) finds a
problem.

On a dry run, an entry that a pull would change has `pull`, what the pull
would do, such as `check out main and fast-forward 2 commits`.  Then its
state is the one that it would have after the pull.

It changes nothing in the work tree of the checkout, unless
["pull\_latest"](#pull_latest) is set and this is not a dry run.  It fetches, as ["sync"](#sync)
says.

## fork\_reason

`($path)`.

Returns a string or undef.  The string says why the checkout `$path` is a
fork: the newest release of its distribution on CPAN is by a PAUSE ID that
["authors"](#authors) does not name.  Undef when one of ["authors"](#authors) uploaded that
release, or when the distribution has no release.

```perl
my $reason = $app->fork_reason('/bogus/Foo-Bar');
```

It reads the name from the `dist.ini` of the work tree, before
any fetch.  When that file does not parse or names no distribution, it gives
undef, and ["release\_state" in App::BatchRelease::State](https://metacpan.org/pod/App%3A%3ABatchRelease%3A%3AState#release_state) reports the problem
later.  It dies when MetaCPAN fails.

## sync

`($source)`, an [App::BatchRelease::Source::Git](https://metacpan.org/pod/App%3A%3ABatchRelease%3A%3ASource%3A%3AGit).  Brings the checkout up to
date with its upstream, as far as it may, and says how it stands.

Returns a HashRef with `skip`, the reason to skip the checkout, or else with
what a dry run would do, if anything: `pull`, what ["inspect"](#inspect) says of it,
and `switch`, true when it would check out the default branch.

```perl
my $sync = $app->sync( App::BatchRelease::Source::Git->new( root => '/bogus/Foo-Bar' ) );
```

First it fetches the remote of the upstream of the default branch, on a dry
run too, because a fetch changes no branch and no work tree.  Then it counts
the commits of the default branch and of its upstream that the other does not
have.  The checkout is skipped:

- when the default branch has no upstream.  Then nothing can tell whether
somebody pushed work that it does not have, so it is skipped rather than
released on a guess.  `git branch --set-upstream-to` gives it one.
- when the fetch fails, because the counts would come from refs that may be
old.
- without ["pull\_latest"](#pull_latest), when the default branch is behind its upstream,
because `dzil release` would upload the old work tree, and
`[Git::Push]` would refuse the push after the upload.  A branch that is
ahead is not skipped: `[Git::Push]` pushes its commits.
- with ["pull\_latest"](#pull_latest), when the default branch is behind and ahead at once,
so that it cannot fast-forward, or when the checkout must change branch or
fast-forward and has changes in the work tree.  It never stashes, merges,
rebases or resets.

With ["pull\_latest"](#pull_latest), a checkout that is on another branch, or a detached
head, gets the default branch checked out, and a default branch that is
behind is fast-forwarded with `git pull --ff-only`.  One that is up to date
is not pulled.  On a dry run, neither happens: `pull` says what would, and
the ["tips" in App::BatchRelease::Source::Git](https://metacpan.org/pod/App%3A%3ABatchRelease%3A%3ASource%3A%3AGit#tips) of the source points the default
branch at its upstream, so that the state of the distribution is the one
that the fast-forward would give.

## confirm

`($plan)`.  Asks whether to release the distributions of the plan.  It asks
at `/dev/tty` when the credentials came on standard input.

Returns a boolean, true for `y` or `yes`, in any case.

```
exit 0 if !$app->confirm($plan);
```

It dies when nobody can answer, and says to pass `--yes`.

## check\_all

`($plan)`, what ["plan"](#plan) returns.  Runs the release tests of each
distribution to release, in order, through
["test" in App::BatchRelease::Release](https://metacpan.org/pod/App%3A%3ABatchRelease%3A%3ARelease#test) and ["in\_order"](#in_order), before anything is
confirmed or released.  A distribution whose release tests fail is skipped,
and so is each one that requires it, directly or not.  That holds whether or
not its `dist.ini` loads `[TestRelease]`.

On a dry run, a distribution that a pull would change is not tested, because
its work tree is not yet the one that would be released, and neither is one
that requires it.  Such an entry stays in the list, with `untested`, the
reason.

Each test run keeps its build under `.build/` of the checkout, so that a
distribution that requires it gets its `lib/`.  When all have run, this
removes the build of each one whose tests passed.  Dist::Zilla leaves the
build of one that failed, for a person to look at.

When the credentials came on standard input, each test run reads its own
questions from ["answers\_from" in App::BatchRelease::Prompt](https://metacpan.org/pod/App%3A%3ABatchRelease%3A%3APrompt#answers_from), as in
["release\_all"](#release_all).

Returns a HashRef, a plan as ["plan"](#plan) returns it: `release`, the entries
whose release tests passed or did not run, in order, and `skipped`, those of
the plan, then each one whose release tests failed, then each one that
requires such a distribution, each with `skip`.

```perl
my $plan = $app->check_all( $app->plan( '/bogus/Foo-Bar', '/bogus/Foo-Baz' ) );
```

## release\_all

`($plan)`.  Releases each distribution of the plan, in order, through
["release" in App::BatchRelease::Release](https://metacpan.org/pod/App%3A%3ABatchRelease%3A%3ARelease#release) and ["in\_order"](#in_order).  A distribution that
requires one of the batch that was not released, because its release failed
or because it was skipped for that reason, is skipped.

When the credentials came on standard input, each release reads its own
questions from ["answers\_from" in App::BatchRelease::Prompt](https://metacpan.org/pod/App%3A%3ABatchRelease%3A%3APrompt#answers_from), the terminal or,
without one, `/dev/null`.

Returns a HashRef of `released`, `skipped` and `failed`, each a list of
entries.  The skipped ones are those of the plan and then those that this
skipped, each with `skip`, and a failed one has `error`.

```perl
my $outcome = $app->release_all($plan);
print summary($outcome);
```

# FUNCTIONS

## plural

`($count, $noun)`.

Returns a string, the count and the noun, with an `s` unless the count is 1.

```perl
my $words = plural( 2, 'commit' );    # 2 commits
```

## changed

`(@changes)`, what ["changes" in App::BatchRelease::Source::Git](https://metacpan.org/pod/App%3A%3ABatchRelease%3A%3ASource%3A%3AGit#changes) returns.

Returns a string, how many paths of the work tree are changed or untracked,
in words.

```perl
my $words = changed( $source->changes );    # 2 changed or untracked paths in the work tree
```

## due

`($state)`, what ["release\_state" in App::BatchRelease::State](https://metacpan.org/pod/App%3A%3ABatchRelease%3A%3AState#release_state) returns.

Returns a string or undef: undef when the distribution is due for a release
that `dzil release` can make, else the reason that it is not.

```perl
my $reason = due($state);
say "skipped: $reason" if defined $reason;
```

The reasons:

- `never_released` and `not_uploaded` are due.
- `unreleased_commits` is due when the version comes from the tags, as with
`[Git::NextVersion]`, which gives the next release a new version.  With a
`version` in `dist.ini`, that version is on CPAN already, PAUSE refuses it
a second time, and `[Git::Tag]` refuses to write its tag again, so it is not
due until somebody raises the version.
- `released`, `no_tag` and `no_version` are not due.

## conformance\_problem

`($root)`.

Returns a string or undef: undef when the checkout `$root` is in full
conformance, as [Dist::Conformance](https://metacpan.org/pod/Dist%3A%3AConformance) defines it: ["check" in Dist::Conformance](https://metacpan.org/pod/Dist%3A%3AConformance#check)
reports no check as `fail`, which is when `conformance check` exits 0.  Else
the reason, which names each check that failed, or says why the check could
not run, for example when the checkout has no `.conformance.yml`.

```perl
my $problem = conformance_problem('/bogus/Foo-Bar');
```

It reads the
checkout, and changes nothing in it.  It fetches the standards of a git
source into the cache of [Dist::Conformance::Source::Git](https://metacpan.org/pod/Dist%3A%3AConformance%3A%3ASource%3A%3AGit).

## first\_line

`($message)`.

Returns a string, the first line of `$message`, without its newline.

```perl
my $line = first_line($@);
```

## describe

`($entry)`.

Returns a string, the state of an entry to release, in words.

```perl
my $words = describe($entry);    # never released
```

## version\_of

`($entry)`.

Returns a string, the version that the release of an entry will have, as far
as this program can tell: the version of `dist.ini`, or the next after the
version of the last tag when the tags give it.

```perl
my $version = version_of($entry);    # next after 0.004
```

## listing

`($plan, $verb)`, what ["plan"](#plan) returns and the words that start the list.

```
print listing( $plan, 'To release' );
```

Returns a string, the text of the plan: the distributions to release, in order, each with its
version, its state, the distributions of the batch that it requires and its
path, then the ones to skip, each with its reason.  An entry with `pull`, from
a dry run, says what the pull would do first.  An entry with `untested`, from
["check\_all"](#check_all), says why its release tests did not run.

## pull\_note

`($entry)`.

Returns a string, what the pull of a dry run would do for the entry, as words
to append to its line, such as `; would check out main and fast-forward 2
commits first`.  Empty when the entry has no `pull`.

```perl
my $line = label($entry) . pull_note($entry);
```

## label

`($entry)`.

Returns a string, the name of the distribution of an entry and its path, or
only the path when it has no name.

```perl
my $words = label($entry);    # Foo-Bar (/bogus/Foo-Bar)
```

## in\_order

`($plan, $act)`.  Calls the code `$act` with each entry to release of the
plan, in order, and the options for [App::BatchRelease::Release](https://metacpan.org/pod/App%3A%3ABatchRelease%3A%3ARelease).  `$act`
returns what ["release" in App::BatchRelease::Release](https://metacpan.org/pod/App%3A%3ABatchRelease%3A%3ARelease#release) returns.  An entry that
requires one of the batch whose `$act` failed, or that was held for that
reason, is held, and `$act` does not get it.

The tests of a distribution run against the modules that are installed, and a
distribution of the batch that was built a moment ago is not installed, nor
yet indexed by CPAN.  So `$act` gets the option `lib`, the `lib/` of the
build of each distribution of the batch that the entry requires, directly or
not.  The build has the versions that `[PkgVersion]` wrote.

Returns a HashRef of `done`, the entries whose `$act` succeeded, each with
`built`, the directory of its build, `failed`, the entries whose `$act`
failed, each with `error`, and `held`, the entries that it held, each with
`skip`.

```perl
my $walked = in_order( $plan, sub ( $entry, %options ) { App::BatchRelease::Release::test( $entry->{path}, %options ) } );
```

## summary

`($outcome)`, what ["release\_all"](#release_all) returns.

Returns a string, the text of the summary: the distributions that were
released, skipped, each with the reason, and failed, each with the error.

```
print summary( $app->release_all($plan) );
```

# BUGS

Please report any bugs or feature requests on the bugtracker website
[https://github.com/Troglodyne-Internet-Widgets/App-BatchRelease/issues](https://github.com/Troglodyne-Internet-Widgets/App-BatchRelease/issues)

When submitting a bug or request, please include a test-file or a
patch to an existing test-file that illustrates the bug or desired
feature.

# AUTHORS

Current Maintainers:

- George S. Baugh <george@troglodyne.net>

# CONTRIBUTOR

troglodyne-robot <trogbot@troglodyne.net>

# COPYRIGHT AND LICENSE

Copyright (c) 2026 Troglodyne LLC

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:
The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
