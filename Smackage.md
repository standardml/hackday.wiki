There currently exists no standard way in which to package, discover and install SML libraries.  We think this is worth fixing, as this might help SML libraries gain more traction, and help them to be maintained.

## Considerations:

* Which platforms do we support?  SML/NJ and MLton?
* How much do we try to do?  Just provide search over an index of packages and a standard way to fetch and unpack them?  Or something more sophisticated?
* How does this interact with existing platform-specific packaging systems?
* Are there SML-specific artifacts we could usefully expose (e.g. signatures?)
* Naming hierarchy and signatures?
  * Python style?
  * Java style?
  * --- something else?