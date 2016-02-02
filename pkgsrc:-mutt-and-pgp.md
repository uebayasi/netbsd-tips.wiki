I could not figure out how to make mutt binary package work with PGP.  Here is what I did (yes, build from pkgsrc source):

- Install mutt + gpgme + gnupg2
  - Build mutt with `PKG_OPTIONS.mutt+=gpgme`
- Make sure mutt built with gpgme
  - `mutt -v | grep -i gpgme`
- Configure gnupg2
  - Add `use-agent` into `~/.gnupg/gpg.conf`
  - Add `pinentry-program /usr/pkg/bin/pinentry` into `~/.gnupg/gpg-agent.conf`
- Configure mutt
  - Add `set crypt_use_gpgme=yes` and `set pgp_use_gpg_agent=yes` into `~/.muttrc`
- Test
  - Run `eval $(gpg-agent --daemon); mutt`