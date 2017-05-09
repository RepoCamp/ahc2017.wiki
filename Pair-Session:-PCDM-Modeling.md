### Preliminaries

1. [Hydra Works](https://github.com/projecthydra/hydra-works#hydraworks)
    1. [Model Diagram](https://docs.google.com/drawings/d/1if47TYgEhqDLPh3D0026B_cBLa0BEAOpWPs8AqoQMZE/edit)
    1. [Example Use Case](https://github.com/projecthydra/hydra-works/blob/master/use-cases/conference_event_use_case.md)
1. Fedora Versions
    1. [Currently (4.7.2)](https://wiki.duraspace.org/display/FEDORA471/Versioning)
    1. [Memento (API Spec)](https://fcrepo.github.io/fcrepo-specification/#versioned-resources-ldprv)
1. Ruby RDF
    1. [RDF Concepts: Data Model](https://www.w3.org/TR/rdf11-concepts/#data-model)
    1. [Object Model](https://github.com/ruby-rdf/rdf#rdf-object-model)
    1. [RubyDoc](http://www.rubydoc.info/github/ruby-rdf/rdf)

### Setup

```sh
git checkout day2/pcdm/start
bundle exec rspec
```

### Step 1: Create a New Work Type for Cover

Hint: 

```sh
bundle exec rails generate hyrax:work MusicalWork/Cover
```

What do you need to test?

### Step 2: Add Fields

  * Creator
  * Subject
  * Description

### Step 3: Make a Presenter & Wire it Up

Hint:

  * https://github.com/RepoCamp/ahc/commit/3c1e3db2ab6631de12d94d7b5e1474735bb01bd2
  * https://github.com/RepoCamp/ahc/commit/3c1e3db2ab6631de12d94d7b5e1474735bb01bd2

### Step 4: Start a Server!