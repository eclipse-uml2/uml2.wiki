# M3 (November 26)

#### General

- A [release record](https://projects.eclipse.org/projects/modeling.mdt.uml2/releases/5.5.0) has been created for the 5.5.0 release, which will be included in the 2018-12 simultaneous release with an offset of +1.

- The UML2 project has moved to v2.0 of the Eclipse Public License (see bug [535301](https://bugs.eclipse.org/bugs/show_bug.cgi?id=535301)).

- The [UML2 5.5.0 M3](https://www.eclipse.org/modeling/mdt/downloads/?showAll=1&hlbuild=S201811261312&project=uml2#S201811261312) build has been contributed to the 2018-12 release train.

#### Enhancements

- A few internal implementation changes have been made to make it easier to generate a CDO implementation of UML2 (see bug [540786](https://bugs.eclipse.org/bugs/show_bug.cgi?id=540786)).

- A new extension point has been introduced to make it easier to override the default cache adapter implementation (see bug [540812](https://bugs.eclipse.org/bugs/show_bug.cgi?id=540812)). The UML2 code generator has also been updated to default to the singleton instance of the cache adapter (see bug [541314](https://bugs.eclipse.org/bugs/show_bug.cgi?id=541314)).