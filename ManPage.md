
```
PULLRPMS(8)                                         BSD System Manager's Manual                                         PULLRPMS(8)

NAME
     pullrpms - build an RPM repository from transitively resolved dependencies

SYNOPSIS
     pullrpms [-v] [-a arch] [-d reposdir] [--linkin dir] [--linkout dir] targetdir rpm ...

DESCRIPTION
     pullrpms creates (or adds to) an rpm-md RPM repository using the transitive closure of the RPMs and/or RPM requirements speci-
     fied on the command line.  The repository is created in the directory targetdir.

     The repositories that pullrpms pulls from are those defined by the *.repo files in the first directory found among (in order
     of precedence):

     o   The reposdir specified with the -d flag;

     o   An existing repos subdirectory of targetdir; or

     o   /etc/zypp/repos.d.

     In any case, when pullrpms completes, the repos subdirectory of targetdir will contain the chosen repo files, thus serving as
     the default choices for next time.

     pullrpms caches upstream repository meta-data and resolution state.  pullrpms will not redundantly download RPMs already
     resolved by a previous invocation.  Together these optimizations make regeneration after minor changes proceed relatively
     quickly.

     You use the --linkin and --linkout flags to copy (hard link) RPMs into the repository prior to resolution, or out of the
     repository after resolution (respectively).  In other words, the --linkin flag pre-seeds the repository from a directory pre-
     viously created (or updated) with the --linkout flag.  This allows multiple repositories to be created based on an initial
     shared set of RPMs, or to share a common RPM cache, eliminating redundant downloads.

     pullrpms is relies on the zypper(8) and createrepo(8) utilities.

OPTIONS
     -a      Specify the preferred architecture.  This flag is needed when constructing a repository for a machine whose architec-
             ture differs from that of the local machine.

     -d      Specify a new repository set to pull from.  The reposdir parameter is a directory from which to copy *.repo repository
             files.  Any existing files in the repos subdirectory of targetdir will be removed first.

             The -d flag may be repeated to combine the content of multiple directories.

     --linkin
             Prior to resolution, copy in the RPMs from dir into the repository using hard links.  The directory dir should have
             been populated by a previous invocation, using the --linkout flag.

     --linkout
             After resolution, copy out all of the RPMs in the repository into dir using hard links.  The directory dir will be
             created if needed.  Existing RPMs in dir will remain undisturbed.

     -v      Increase verbosity.

FILES
     targetdir/repos
           Source repository definition files

     targetdir/packages
           Resolved RPMs

     targetdir/raw, targetdir/solv
           Cached upstream repository meta-data and resolution solver state

     targetdir/repodata
           Generated repository meta-data

     targetdir/cache
           Cached meta-data for optimizing repoddata rebuild time

VERSION
     This man page documents pullrpms version 1.0.0.

SEE ALSO
     createrepo(8), zypper(8).

AUTHOR
     Archie L. Cobbs <archie@dellroad.org>

BSD                                                       August 26, 2011                                                       BSD
```