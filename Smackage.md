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

If we then ran, as part of a makefile process, perhaps, or just independently.

    $ smack awesometool.smackspec

Smackage would then need to know how to seek out `cmlib` and `utf8lib`. If it currently had lying around (on a Mac)

    /Users/Me/Library/Standardml/smackage/cmlib-1.1.3
    /Users/Me/Library/Standardml/smackage/utf8lib-2.1.5

Then it could just symlink `cmlib-1.1.3` to `cmlib-1.0.2`, since the later should be backwards compatible with the former, but would need to download either `utf8lib-2.1.5` (or, maybe, the more recent `utf8lib-2.4.9` and create a symlink) and then my sources.mlb file could include

    $(SMACKAGE)/cmlib-1.0.2/cmlib.mlb
    $(SMACKAGE)/utf8lib-2.1.5/sources.mlb

(Assuming I'd updated the global mlb-path-map with the line `SMACKAGE /Users/Me/Standardml/smackage`, of course...)

What are other options? How would this work for NJ (where I don't know how to do mlb-path-map types of things). What about having the `smack` command-line utility create `lib/cmlib` and `lib/utf8lib` symlinks in the project directory when run?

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