# **initial checkout**

esl-test-cds-translate-vs-fetch depends on Bio-Easel, which depends on easel, both of which are also at github. If you already have Bio-Easel installed on your system and in your PERL5LIB path, then you only need to do this:
```bash
   $ git clone https://github.com/nawrockie/esl-test-cds-translate-vs-fetch.git
```
Which will get you the stable master branch of esl-test-cds-translate-vs-fetch. To do development on that, checkout the develop branch:
```bash
   $ cd esl-test-cds-translate-vs-fetch
   $ git checkout develop
```

Else, if you don't already have a copy of Bio-Easel set up on your system, to clone a esl-test-cds-translate-vs-fetch repository for the first time, and get it set up:

```bash
   $ git clone https://github.com/nawrockie/esl-test-cds-translate-vs-fetch.git
   $ git clone https://github.com/nawrockie/Bio-Easel.git
   $ (cd Bio-Easel; mkdir src; cd src; git clone https://github.com/EddyRivasLab/easel.git easel)
```
and then build easel and Bio-Easel, as follows:
```bash
   $ cd Bio-Easel
   $ perl Makefile.PL
   $ make
   $ make test
```
and to set up your environment, if you use bash shell, add the following to your ~/.bashrc file:

and to set up your environment, if you use bash shell, add the following to your ~/.bashrc file:

```bash
export PERL5LIB="!PATH-TO-BIO-EASEL!/blib/lib:!PATH-TO-BIO-EASEL!/blib/arch:$PERL5LIB"
```
or if you use C shell, to your ~/.cshrc file:

```bash
setenv PERL5LIB "!PATH-TO-BIO-EASEL!/blib/lib:!PATH-TO-BIO-EASEL!/blib/arch:$PERL5LIB"
```
With the actual path to Bio-Easel in place of "!PATH-TO-BIO-EASEL!".

Then, source one of those files with
```bash
source ~/.bashrc
```
Or:
```bash
source ~/.cshrc
```

You're set up on the stable master branches for all three packages. To do any development, you need to work on the `develop` branch(es), generally by creating and merging feature branches.

To switch to develop branches:
```bash
   $ cd esl-test-cds-translate-vs-fetch
   $ git checkout develop
   $ cd ../Bio-Easel
   $ git checkout develop
   $ cd src/easel
   $ git checkout develop
```   

# **git flow**

For information about the git workflow that esl-test-cds-translate-vs-fetch uses, see the wiki page for a similar github repo: esl-fetch-cds at: 

https://github.com/nawrockie/esl-fetch-cds/wiki

The instructions on that page also pertain to esl-test-cds-translate-vs-fetch, just replace esl-fetch-cds with esl-test-cds-translate-vs-fetch.

-------------------------
The text above was borrowed and modified with permission from Sean Eddy, from the HMMER github repository.
