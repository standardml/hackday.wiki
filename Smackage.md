There currently exists no standard way in which to package, discover and install SML libraries.  We think this is worth fixing, as this might help SML libraries gain more traction, and help them to be maintained.

If this is something that you might be interested in working on, talk to gianp, rjsimmon or sully on #sml on Freenode.

## Considerations:

* Which platforms do we support?  SML/NJ and MLton?
* How much do we try to do?  Just provide search over an index of packages and a standard way to fetch and unpack them?  Or something more sophisticated?
* How does this interact with existing platform-specific packaging systems?
* Are there SML-specific artifacts we could usefully expose (e.g. signatures?)
* Naming hierarchy and signatures?
  * Python style?
  * Java style?
  * --- something else?

## What would this look like?

Here's a very basic thought or two that doesn't manage to take advantage of SML in any way. If people have experience with other versioning systems, they should chime in. Assuming people used semantic versioning in the correct way as described by http://semver.org/ , it seems like it would incorporate into the repository for "awesometool" a file `awesometool.smackspec`, with the following contents.

    require cmlib 1.0.2;
    require utf8lib 2.1.5;

If we then ran, as part of a makefile process, perhaps, or just independently, a command like this:

    $ smack awesometool.smackspec

Smackage would then need to know how to seek out `cmlib` and `utf8lib`. If it currently had lying around (on a Mac)

    /Users/Me/Library/Standardml/smackage/cmlib-1.1.3
    /Users/Me/Library/Standardml/smackage/utf8lib-2.1.5

Then it could just symlink `cmlib-1.1.3` to `cmlib-1.0.2`, since the later should be backwards compatible with the former, but would need to download either `utf8lib-2.1.5` (or, maybe, the more recent `utf8lib-2.4.9` and create a symlink).

That's all we do: put code into the right place and handle (transitive, versioned) dependencies, counting on the fact that people are using semantic versioning correctly (mainly, this means requiring that version 2.1.5 is required to be backward-compatible with 2.0.3, but 3.0.1 is not). Let's assume that both of these libraries provide the facility to be run with ML basis files and with CM files.

### MLton/ML Basis

There's a one time configuration where we update the global mlb-path-map file (it lives at `/usr/local/lib/mlton/mlb-path-map` on Rob's MacBook) with the line 

    SMACKAGE /Users/Me/Standardml/smackage

Then, our own `sources.mlb` file could include

    $(SMACKAGE)/cmlib-1.0.2/cmlib.mlb
    $(SMACKAGE)/utf8lib-2.1.5/sources.mlb

### Standard ML of New Jersey/CompilerManager

There's a one time configuration where we add to our local `~/.smlnj-pathconfig` file the single line

    SMACKAGE /Users/Me/Standardml/smackage

Then, our own `sources.cm` file could include

    $SMACKAGE/cmlib-1.0.2/cmlib.cm
    $SMACKAGE/utf8lib-2.1.5/sources.mlb

Three cheers for Sully, who figured out what an smlnj-pathconfig line was.

## Implementation

I (Gian) think it's safe to release something really simple as version 0.0.1.  A basic curl wrapper that supports semantic versioning and very basic dependency resolution is a big improvement over what we currently have.  We could back it off Git initially, and look at issues like mirroring and other delivery methods once we have anybody actually using it.

A first attempt at a package spec format (this syntax will probably change to something like YAML):

    provides <package> <version>;
    description "...";
    maintainer "...";
    keywords: "..."; 
    upstream-version: "..."; (probably a github address)
    upstream-url: "..."; (a project/maintainer homepage if we're lucky)
    git "...";
    svn "...";
    hg "...";
    cvs "...";
    doc-url "..."; (either package relative or a URL).
    bug-url "..."; (a link to a bug reporting interface somewhere)
    license ...;
    require <package> <version>;
    platform <SML environment> <version>; (e.g. MLton 20100608, smlnj 110.46)
    build <package-relative-path-to-command>;
    test <package-relative-path-to-command>;
    install <package-relative-path-to-command>;
    uninstall <package-relative-path-to-command>;
    doc <package-relative-path-to-command>;

Are there other things we should include?  Many of these values will probably be unused initially.  It's just a way of having some good-quality meta-data for packages from day one.  We can figure out better ways to use this data eventually.

Presumably running 'smack' as root should install packages globally, whereas running as a normal user will install somewhere in the user's home directory?

 * *rjsimmon* - This seems plausible. Something I'd point out is that there's a "simplest possible" version of this that doesn't even understand that it's about standard ml - it's just about getting library code and can't be used for getting applications. This would take away "platform" "build" "test" "install" "uninstall" and maybe even "doc", and could be a simpler core ("stuffage," perhaps) upon which smackage could fork but which could be adapted to other uses.
 * *gianp* - I agree in theory. I originally just had pre- and post-install hooks, but the idea to separate them out was to make it more compatible with things like deb packages.  "platform" is there to make it easy to distinguish between a (for example) GTK+ binding that only works with MLton, versus one that works for SML/NJ, or one that works for both.  It's to permit me to search for a library that works with my chosen development platform, so I think that's still needed in either case.  "doc" might be just running 'make doc' to generate a texinfo manual.  Or it might well do nothing in version 0.0.1 :)

## A conversation about "current versions"

    <rjsimmon> Also, there's a problem in that if we don't specify a *specific* version, how will the user's .mlb file know what path to use to look for the correctly-versioned thing?
    <gianp> rjsimmon, Yep, I thought that would be fine.  I just implemented the semantic versioning spec, we don't need to use it all :)
    <rjsimmon> oh, okay :-)
    <gianp> rjsimmon, I was thinking we symlink .../libname/current to .../libname/1.5.1/
    <rjsimmon> then you run into a haskell problem:
    <gianp> Then you either include libname-1.5.1.{mlb,cm} or libname-current
    <rjsimmon> what if I need package A and B, but A needs C version 1.0-1.5 and B needs C version 1.6-1.9
    <rjsimmon> they both hardlink to "C/current"
    <rjsimmon> but that can only be one thing.
    <gianp> Hrm, you're right.
    <rjsimmon> or "C-current", I guess, to follow your example
    <gianp> So what about having smackage generate cm/mlb stanzas against concrete versions instead?
    <rjsimmon> Possible. However, I want to see if we can *not* generate code as a simplicity measure.
    <gianp> So when I build foo, it requires 1.0-1.5, so I just grab any version that satisfies that and return it.  If I just require >= 1.5, then I'll get whatever the latest installed version is right now.
    <gianp> Well, it's not so much generating code as much as it is outputting lists of installed packages.
    <gianp> but I agree in principle.
    <rjsimmon> like, I became very enamored with the semantic versioning principle that you maintain interface compatibility within a major release
    <gianp> Yes, agreed.
    <rjsimmon> that means that the "signature" for 1.2.1 can be satisfied by any "structure" 2.0.0, and so I can just hard-refer to 1.2.1.
    <rjsimmon> packages that depend on a "2.x.x" and a "1.x.x" release of the same package (transitively) will have to make sure that the two versions can never see each other, but CM (Library) and mlb (localinend) provide facilities for this, which is the thing I want to take advantage of
    <gianp> Right
    <rjsimmon> that's a real benefit of using Standard ML - we couldn't get away with that in c or haskell or java or  well, anything
    <rjsimmon> At least I think
    <gianp> So how about just symlinking lib/1.x.x -> 1.6.9 and lib/2.x.x -> 2.9.1
    <gianp> and then you can just depend on some major version instead of "current".
    <gianp> And then resolve any intra-application conflicts in the way you propose.
    <rjsimmon> I like this direction. It's possible you might need a feature that is 1.7.4, so you wouldn't want 1.6.9 to satisfy that dependency
    <gianp> Indeed not, so you would reference 1.7.4 directly, not 1.x.x'
    <rjsimmon> and it always keeps "lib/v1" simlinked to the max "lib/1.X.Y" (for lexicographically maximum values of X and Y), so you can also just reference "v1" and make sure you're updated
    <gianp> Down the road we could imagine that you could get smackage to suggest some most-generic solution to your version constraint set.
    <gianp> But for the moment I don't think it would be too much work to just resolve any weird special cases manually
    <rjsimmon> that, in turn, basically makes the damn thing the same as (or at least compatible with) MLton Library Project's "transparent per-library branching"
    <rjsimmon> http://mlton.org/MLtonLibraryProject

## How do we get stuff from the internet?

Should we try to support git as a first option/cut? Possibly subversion as well? Assuming we know that git://github.com/robsimmons/l10.git provides a package "elton", the following commands could probably be automated (I was using an existing package as a straw man; according to semantic versioning the tag would need to be named `v0.0.1`, not `elton-0.0.1`.)

    $ git ls-remote git://github.com/robsimmons/l10.git
    e3e2db6d1a6ba0c3c1a45fd64bf9aaaa62953897	HEAD
    ebe7a4dffd3a3b6359d9764b2025fed8c503bddc	refs/heads/bug2
    23a7a503d0796d9fc007ef3704a065c25f325bd7	refs/heads/bug2-fix
    18355dbaacad819903abdb70d31eab390576ffce	refs/heads/bug2-workaround
    3e1965bfa24ef2c3e51871bdd8b1cacd6fe1a3d0	refs/heads/bug3
    efda5565d5a762de5ec6024750c914504d065a59	refs/heads/bug4
    e3e2db6d1a6ba0c3c1a45fd64bf9aaaa62953897	refs/heads/master
    6d53d37be90efcf27352e13c11b79d8f7af7cbaf	refs/tags/elton-0.0.1
    $ mkdir elton
    $ mkdir elton/0.0.1
    $ cd elton/0.0.1/
    $ git init
    Initialized empty Git repository in /private/tmp/elton/0.0.1/.git/
    $ git remote add origin git://github.com/robsimmons/l10.git
    $ git pull origin tags/elton-0.0.1
    remote: Counting objects: 1451, done.
    remote: Compressing objects: 100% (1148/1148), done.
    remote: Total 1451 (delta 468), reused 1244 (delta 270)
    Receiving objects: 100% (1451/1451), 549.23 KiB | 998 KiB/s, done.
    Resolving deltas: 100% (468/468), done.
    From git://github.com/robsimmons/l10
     * tag               elton-0.0.1 -> FETCH_HEAD

